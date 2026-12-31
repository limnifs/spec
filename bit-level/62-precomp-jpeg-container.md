# 62 — precomp-jpeg container (codec `0x37`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x37`)
**Decoded payload:** the drop's plaintext (the original JPEG buffer), byte-exact
**Total width:** `13 + len(body)` — `body` is the raw payload (`mode 0`)
or its XZ stream (`mode 2`) for `PCJ2`/`PCJ3`; an XZ stream for `PCJ1`
**Container versions:** `PCJ1` (legacy zigzag-varint coefficient
planes, decode-only), `PCJ2` (baseline context-modelled arithmetic
stream, current output for baseline-only inputs) and `PCJ3` (additive
progressive SOF2 container, current output whenever any candidate is
progressive). All use codec id `0x37`; the first four bytes select the
version. A reader MUST accept all three.

## Purpose

A JPEG file's bulk is a Huffman-coded entropy stream over quantized DCT
coefficients. The Huffman tables are static (usually tuned for the whole
image, or fixed Annex K tables), so LZMA sees the entropy bytes as
near-noise. `precomp-jpeg` is a **lossless** container-aware
recompressor: it decodes baseline sequential scans (SOF0/SOF1) and
progressive (SOF2) scan scripts down to their quantized DCT
coefficients, codes the coefficients with a context-modelled binary
arithmetic coder (a lepton-class model driving a 32-bit carry-propagating
range coder), and keeps every other byte of the file — SOI, APPn, DQT,
SOF, DHT, SOS headers, EOI, trailing data — verbatim as the **skeleton**
(XZ-compressed inside the payload when that shrinks it). On decode the
original entropy-coded scan(s) are rebuilt **bit-exactly** from the
coefficients: the Huffman tables are re-read from the reconstructed
header prefix, the canonical codes are re-emitted, the DC predictors
re-run per component, byte stuffing (`FF 00`) and restart markers
(`RSTn` every DRI MCUs) reproduced, and the recorded padding bits of
each restart segment re-applied. The output is the exact input buffer,
so drop identity (`BLAKE3(plaintext)`) is unchanged.

Supported: baseline sequential DCT scans (SOF0/SOF1) and progressive DCT
scans (SOF2): 8-bit precision, Huffman coded, restart intervals,
arbitrary DHT HUFFVAL order (progressive). Not supported (rejected →
writer fallback): other SOF types (lossless, arithmetic-coded,
differential, 12-bit), hierarchical/multi-frame files, non-canonical
entropy choices.

## Container `PCJ1` / `PCJ2` / `PCJ3`

| Offset | Width | Field         | Type     | Notes                                                          |
|-------:|------:|---------------|----------|----------------------------------------------------------------|
| 0      | 4     | magic         | ASCII    | `PCJ1` (`0x50 0x43 0x4A 0x31`), `PCJ2` (`…0x32`) or `PCJ3` (`…0x33`) |
| 4      | 1     | mode          | `u8`     | `PCJ1`: `0` only. `PCJ2`/`PCJ3`: `0` = raw payload, `2` = payload XZ-compressed |
| 5      | 4     | plaintext_len | `u32` LE | byte length of the original JPEG buffer                        |
| 9      | 4     | payload_len   | `u32` LE | **uncompressed** byte length of the transformed payload        |
| 13     | …     | body          | bytes    | see mode table                                                 |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'PCJ?' | md | plain_l | pay_l   |  body                            |
 +--------+----+---------+---------+------------------------ ... -----+
```

- **PCJ1** — `mode` MUST be `0`; `body` is an XZ stream decoding to
  exactly `payload_len` bytes (the `PCJ1` payload below).
- **PCJ2 / PCJ3** — `mode = 0` (`MODE_PCJ2_RAW`): `body` is the payload
  bytes verbatim and its length MUST equal `payload_len`. `mode = 2`
  (`MODE_PCJ2_XZ`): `body` is an XZ stream decoding to exactly
  `payload_len` bytes. Any other mode (including `1`) is invalid.

`plaintext_len` MUST equal the drop record's `plaintext_len`.
`payload_len` is bounded: a reader MUST reject `payload_len` above
`min(4 × plaintext_len + 1,048,576, u32::MAX)` before decoding the
payload. There is no raw/passthrough container mode: when the writer
cannot transform the input, the codec returns an error and the writer
falls back to its normal codecs.

### Shared payload field encodings

- **Unsigned LEB128 varint** as in
  [`61-precomp-deflate-container.md`](61-precomp-deflate-container.md):
  little-endian 7-bit groups, at most 10 bytes, 10th byte contributes
  only 0 or 1; non-minimal encodings are accepted on read.
- **Zigzag varint** (`PCJ1` coefficients only): the signed 32-bit value
  `v` maps to `zz = ((v as u32) << 1) ^ ((v >> 31) as u32)` (as `u32`),
  encoded as an unsigned LEB128 varint; the decoder rejects a varint
  above `u32::MAX` and recovers `v = (zz >> 1) as i32 ^ -((zz & 1) as
  i32)`.
- JPEG markers inside the rebuilt streams use big-endian `u16` segment
  lengths (standard JPEG framing); all container lengths are
  little-endian `u32`.
- Entropy bits are MSB-first. Byte stuffing: any emitted entropy data
  byte `0xFF` is followed by `0x00`; markers are written as raw
  `FF code` at a byte boundary and are not stuffed.
- Pad records are two bytes `(pad_bits, pad_value)`: `pad_bits` in
  `0..=7` is the number of unused low bits of the segment's final
  partial byte and `pad_value` holds their MSB-first value. The rebuild
  requires `pad_bits` to equal the free-bit count at that point and
  `pad_value < 2^pad_bits` (when `pad_bits > 0`); a `(0, nonzero)` record
  is accepted and re-encodes identically.

### Skeleton and candidate table

Every payload starts with a candidate table; the **skeleton** is the
input buffer with every entropy-coded scan slice
`[slice_offset, slice_offset + slice_len)` removed (bytes before,
between and after the slices), with length

` skeleton_len = plaintext_len − Σ slice_len ` (checked).

Slice constraints (checked identically for all versions):

- every `slice_len > 0`; `slice_offset + slice_len <= plaintext_len`;
- `soi_offset < slice_offset` (the SOI precedes the scan slice);
- slices are non-overlapping and ordered: `slice_offset >= previous
  slice end` across all candidates in table order.

**PCJ1 / PCJ2 candidate table:**

```text
varint n_candidates                     // <= 4096 and <= payload.len() + 1
repeat n_candidates:
  varint soi_offset                     // offset of the JPEG's FF D8 in the plaintext
  varint slice_offset                   // start of the entropy-coded scan
  varint slice_len
```

The skeleton bytes follow the table directly (PCJ1) — there is no
explicit skeleton length (it is `skeleton_len` above) and no codec byte.
`n_candidates == 0` is accepted by the PCJ1/PCJ2 decoders and yields the
skeleton as the whole output.

**PCJ3 candidate table:**

```text
varint n_candidates                     // 1..=4096 and <= payload.len() + 1
repeat n_candidates:
  u8     kind                           // 0 = baseline single-scan, 1 = progressive
  varint soi_offset
  varint n_slices                       // 1..=4096; kind 0 MUST be 1
  repeat n_slices:
    varint slice_offset
    varint slice_len
```

Candidates are in table order; `soi_offset` is non-decreasing and no
candidate's `soi_offset` precedes the previous candidate's last slice
end; `kind <= 1`; `n_candidates == 0` is invalid in `PCJ3`. Slice
offsets are globally non-decreasing across all candidates.

**PCJ2 / PCJ3 skeleton encoding** (immediately after the candidate
table):

```text
u8     skeleton_codec                   // 0 = raw, 1 = xz
varint skeleton_stored_len
bytes  skeleton_stored                  // 0: raw skeleton (len == skeleton_len)
                                        // 1: XZ stream decoding to skeleton_len bytes
```

`skeleton_codec` must be 0 or 1; any other value is invalid. The
skeleton length after decoding MUST equal `skeleton_len`. The encoder
stores the XZ form iff its length is strictly smaller than the raw
skeleton (a tie keeps raw).

### Replaying the skeleton

The decoder builds the output buffer from byte 0. For each candidate in
table order:

1. Copy `slice_offset − out.len()` skeleton bytes up to the first slice
   offset; the output length must land exactly on the slice offset.
2. The output prefix now contains the JPEG header markers from the
   candidate's SOI up to the scan header (SOF/DHT/DQT/DRI/SOS). Re-parse
   the scan header from the SOI at `soi_offset` in the output prefix;
   the parsed entropy start (`SOS` end) MUST equal `slice_offset`.
3. Rebuild the slice bytes from the payload's per-candidate data and
   append them. The rebuilt slice length MUST equal the recorded
   `slice_len`.
4. For progressive candidates, the same is repeated for each slice in
   order (skeleton gaps between slices are copied the same way).
5. After the last candidate, append the remaining skeleton bytes; the
   skeleton, the per-candidate data and the payload MUST all be fully
   consumed and the output length MUST equal `plaintext_len`.

## `PCJ1` payload (zigzag-varint coefficient planes)

`PCJ1` is a legacy container: the encoder no longer emits it, but the
decoder accepts it byte-exactly. Its payload is the candidate table, the
raw skeleton, then per candidate:

```text
varint n_segments                       // MUST equal the geometry's n_segments
n_segments × (u8 pad_bits, u8 pad_value)

per scan component si (in SOS scan-component order):
  per zigzag band k = 0..63:
    varint n_nz                         // <= blocks (the component's block count)
    if n_nz == 0:        (no bytes)
    elif n_nz == blocks: blocks × zigzag-varint values, in scan block order
    else:                n_nz × ( varint zero_run, zigzag-varint value )
```

- **Sparse band coding:** when `0 < n_nz < blocks`, the decoder starts at
  block position `pos = 0`; for each of the `n_nz` entries it reads
  `zero_run`, advances `pos += zero_run` (invalid if `pos >= blocks`),
  stores the zigzag-varint value at `pos`, and advances `pos += 1`.
- **Plane layout:** for a scan component with `blocks` blocks, the
  coefficient stream describes 64 planes of `blocks` elements:
  `plane[k × blocks + s]` is coefficient `k` (zigzag index 0..63) of
  scan-order block `s`. Scan-order block `s` is the MCU-interleaved
  block order for an interleaved scan (see Geometry below) and raster
  order for a single-component scan.
- The rebuilt slice is produced by the baseline entropy re-encoder
  below, with the pad records and the coefficient planes transposed back
  to per-block order.

## `PCJ2` payload (baseline, context-modelled arithmetic stream)

After the candidate table and skeleton (with its codec byte):

```text
repeat n_candidates:
  varint n_segments                     // MUST equal the geometry's n_segments
  n_segments × (u8 pad_bits, u8 pad_value)
  varint arith_len
  arith_len bytes                       // arithmetic-coded coefficient stream
```

### Baseline scan geometry

The decoder derives geometry from the re-parsed scan header (SOF0/SOF1
must precede SOS, precision 8, `1 <= nf <= 4` components, sampling
factors `h, v` in `1..=4`, nonzero dimensions, unique component IDs;
SOS `Ss = 0`, `Se = 63`, `Ah = Al = 0`, `ns != 0`, table ids `<= 3`,
every scan component ID present in the SOF, DHT tables canonically
ordered for each length, DRI segment length 4; up to 100,000 markers):

- `max_h`, `max_v` = maximum horizontal / vertical sampling factor
  over the frame components.
- **Interleaved scan** (`ns > 1`):
  `mcu_cols = ceil(W / (8 × max_h))`, `mcu_rows = ceil(H / (8 × max_v))`,
  `total_mcus = mcu_cols × mcu_rows`; for each scan component,
  `blocks_per_mcu = h × v` and `block_counts = total_mcus × h × v`.
- **Single-component scan** (`ns == 1`):
  `comp_w = ceil(W × h / max_h)`, `comp_h = ceil(H × v / max_v)`,
  `block_counts = ceil(comp_w / 8) × ceil(comp_h / 8)`,
  `blocks_per_mcu = 1`, `total_mcus = block_counts`.
- `restart_interval` comes from the DRI marker (0 when absent);
  `n_segments = 1` when `restart_interval == 0` or `total_mcus == 0`,
  otherwise `ceil(total_mcus / restart_interval)`.

### Component block grids (arithmetic traversal order)

The arithmetic stream codes one coefficient grid per scan component, in
SOS scan-component order. Each grid is `blocks × 64` `i32` values in
zigzag index order, visited block-by-block in **spatial raster order**
(`bi = 0..w×h`, `row = bi / w`, `col = bi % w`):

- interleaved scan: `w = mcu_cols × h`, `h_grid = mcu_rows × v`. The
  scan-order block index to grid index map is
  `per = h×v; mcu = s / per; rem = s % per; by = rem / h; bx = rem % h;
  r = mcu / mcu_cols; c = mcu % mcu_cols;
  grid = (r × v + by) × w + c × h + bx`.
- single-component scan: the grid is the raster block grid and the
  mapping is the identity.

The map MUST be a bijection over the component's blocks. The
arithmetic stream is decoded into the grids; the coefficients are then
mapped back to scan order (`grid → scan`, the inverse map) before the
entropy re-encoder.

### Arithmetic stream format

The stream is a context-modelled binary arithmetic coder, integer-only
and byte-reproducible. Probabilities are 12-bit fixed-point values
(`PROB_BITS = 12`, `PROB_TOTAL = 4096`, initial `PROB_HALF = 2048`).

**Range encoder** (LZMA-family 32-bit carry-propagating binary coder):

- state: `low: u64 = 0`, `range: u32 = 0xFFFF_FFFF`, `cache: u8 = 0`,
  `cache_size: u64 = 1`, output vector.
- `encode_bit(prob0, bit)`:
  `bound = (range >> 12) × prob0`; if `bit == 0` then `range = bound`,
  else `low += bound; range -= bound`. Then while
  `range < 2^24`: `range <<= 8; shift_low()`.
- `shift_low()`: let `low32 = low & 0xFFFF_FFFF`, `carry = low >> 32`.
  If `low32 < 0xFF00_0000` or `carry != 0`: let `temp = cache`; for
  `cache_size` bytes: push `temp + carry` (mod 256), `temp = 0xFF`;
  then `cache = low32 >> 24`. In both cases `cache_size += 1` and
  `low = (low32 << 8) mod 2^32` (the shift is a 32-bit truncating
  shift on `low32`, so `low` is back in `0..2^32` after every call).
- `finish()`: call `shift_low()` five times; the output vector is the
  stream. (Because the initial cache is 0 and `cache_size = 1`, the
  stream begins with a `0x00` lead byte.)

**Range decoder:**

- state: `range: u32 = 0xFFFF_FFFF`, `code: u32 = 0`, `pos = 0`,
  `overread = 0`. `code` is a 32-bit unsigned value: every shift or
  update below wraps modulo `2^32` (the initial five-byte load keeps
  only the last four bytes). Initialise with five bytes: for 5
  iterations `code = ((code << 8) | next_byte()) mod 2^32`. `next_byte()`
  returns the next byte, or 0 past the end while incrementing
  `overread`.
- `decode_bit(prob0)`: `bound = (range >> 12) × prob0`; if
  `code < bound` then `bit = 0; range = bound`, else `bit = 1;
  code -= bound; range -= bound`. Then while `range < 2^24`:
  `range <<= 8` (mod `2^32`);
  `code = ((code << 8) | next_byte()) mod 2^32`. Return `bit`.
- The decoder MUST fault when a bit is decoded after an overread (the
  zero-filled lookahead ran past the stream), when the decision count
  exceeds `arith_len × 8 × 64 + 1,048,576`, or on any model fault below.
  A stream shorter than 5 bytes overreads during initialisation but only
  faults when a bit is actually decoded. Trailing bytes after the final
  model decision are not consumed and are accepted.

**Adaptive probability.** Each context is `{p: u16, n: u16}` initialised
to `p = 2048`, `n = 0`; `p` is the probability of a **zero** bit
(scaled to 4096). Adaptation rate from `n`: `0..=1 → shift 2`,
`2..=5 → shift 3`, `6..=21 → shift 4`, `>= 22 → shift 5`. On bit 0:
`p += (4096 − p) >> rate`; on bit 1: `p -= p >> rate`; `p` is clamped to
`1..=4095`, and `n = min(n + 1, 64)`.

**Context helpers** (per block coordinates `row`, `col`, coefficient
zigzag index `k`; `left`, `above`, `above_left` are the neighbour blocks
in the grid, absent at the grid edges):

- `band_of(k) = min(k / 8, 7)` (8 bands for `k = 1..=63`);
- magnitude class `class_of(v)`: `|v| = 0 → 0`, `1 → 1`, `2..=3 → 2`,
  `4..=7 → 3`, `>= 8 → 4` (5 classes);
- `rem_bucket(rem)`: `1→0, 2→1, 3→2, 4→3, 5..=6→4, 7..=8→5,
  9..=12→6, _→7` (8 buckets of the remaining nonzero budget);
- `count_bucket(n)`: `0→0, 1..=2→1, 3..=5→2, 6..=10→3, _→4`;
- `sign_code(v)`: `0 → 0` (zero or absent), `v > 0 → 1`, `v < 0 → 2`;
- `log_bucket(a)` (DC activity): `0` if `a == 0`, else
  `min(bit_length(a), 7)`;
- `dc_activity(left_res, above_res) = log_bucket(|left_res|) × 8 +
  log_bucket(|above_res|)` (0..=63), where residuals are the previous
  blocks' signed DC residuals;
- **DC predictor** `predict_dc(left, above, above_left)` (median edge
  predictor over the already-decoded neighbour DC values): with both
  `left` and `above` present and `above_left` present:
  if `al >= max(l, a)` then `min(l, a)`, else if `al <= min(l, a)`
  then `max(l, a)`, else `l + a − al`; with both `left` and `above`
  present and no `above_left` (unreachable in raster order):
  `(l + a) / 2` truncating; only `left` → `left`; only `above` →
  `above`; neither (first block) → `0`. The predictor arithmetic is
  `i64`; a result outside `i32` faults.

**Per-component model tables** (fresh, all `Prob` zeroed to
initial `p = 2048, n = 0`, one set per component in stream order):

| model | size | index |
|---|---:|---|
| `nz` | `8 × 8 × 25 × 2 = 3200` | `(((band × 8 + rem_bucket(remaining)) × 25 + nctx) × 2) + prev_nonzero` |
| `exp` | `8 × 25 × 8 = 1600` | `(band × 25 + nctx) × 8 + min(e, 7)` |
| `mant` | `64` | `min(e, 7) × 8 + min(pos, 7)` |
| `sign` | `8 × 9 = 72` | `band × 9 + sign_code(left_val) × 3 + sign_code(above_val)` |
| `n_tree` | `25 × 64 = 1600` | `count_ctx × 64 + node` |
| `dc_nz` | `64` | `dc_activity` |
| `dc_sign` | `9` | `sign_code(left_res) × 3 + sign_code(above_res)` |
| `dc_exp` | `64 × 8 = 512` | `act × 8 + min(e, 7)` |
| `dc_mant` | `64` | `min(e, 7) × 8 + min(pos, 7)` |

**Magnitude coding** `code_magnitude(exp, mant, exp_ctx, mag)` for a
positive magnitude `mag >= 1`:

1. Let `e = floor(log2(mag))`. Code the unary exponent: for
   `e = 0, 1, …` write bit `(e_actual > e)` with the probability
   `exp[exp_ctx × 8 + min(e, 7)]`, stopping when the bit is 0; if the
   decoded `e` reaches 31, fault. (So an exponent `< 8` is coded in
   `e+1` bits; deeper exponents share level 7.)
2. Mantissa: the low `e` bits of `mag` (`mag − 2^e`), MSB-first: for
   `pos = 0..e`, read bit `pos` with probability
   `mant[min(e, 7) × 8 + min(pos, 7)]`.
3. `mag = (1 << e) | decoded_mantissa`; if `mag > 1,048,576` (`1 << 20`)
   fault.

**Component traversal** — for each block in raster order (`bi = 0..w×h`),
with `left = bi − 1` when `col > 0`, `above = bi − w` when `row > 0`,
`above_left = bi − w − 1` when `col > 0 && row > 0`:

1. **DC** (`cur[0]`): `pred = predict_dc(left_dc, above_dc,
   above_left_dc)`. `act = dc_activity(left_res, above_res)`.
   Code bit `cur[0] != pred` with `dc_nz[act]`. If the bit is 0,
   `cur[0] = pred`, `residual = 0`. Otherwise:
   - sign bit `(cur[0] < pred)` (1 = negative) with
     `dc_sign[sign_code(left_res) × 3 + sign_code(above_res)]`;
   - magnitude `|cur[0] − pred|` with `code_magnitude(dc_exp,
     dc_mant, act, …)`;
   - `cur[0] = pred ± mag` (checked `i32`; overflow faults), and store
     the signed residual for the neighbour activity contexts.
2. **AC nonzero count** `n` (`0..=63`): the number of nonzero
   coefficients in `cur[1..64]`. Code `n` as a 6-bit binary tree:
   `count_ctx = count_bucket(left_nz) × 5 + count_bucket(above_nz)`,
   `node = 1`; for `bit_pos = 5..=0` (MSB-first): bit =
   `n_tree[count_ctx × 64 + node]`, `node = node × 2 + bit`,
   `n = (n << 1) | bit`.
3. **AC coefficients** (`k = 1..=63`): `remaining = n`,
   `prev_nonzero = false`. While `remaining > 0` and `k < 64`:
   - `slots_left = 64 − k`; if `remaining > slots_left`, fault.
   - `band = band_of(k)`; `left_val = left[k]`, `above_val = above[k]`
     (0 when the neighbour is absent); `nctx = class_of(left_val) × 5 +
     class_of(above_val)` (0..=24).
   - **Zero/nonzero flag**: if `remaining == slots_left` it is forced
     to 1 (not coded, no probability update); otherwise code bit
     `cur[k] != 0` with `nz[(((band × 8 + rem_bucket(remaining)) × 25 +
     nctx) × 2) + prev_nonzero]`.
   - If zero: `prev_nonzero = false`; continue.
   - **Sign**: bit `(cur[k] < 0)` (1 = negative) with
     `sign[band × 9 + sign_code(left_val) × 3 + sign_code(above_val)]`.
   - **Magnitude**: `|cur[k]|` with `code_magnitude(exp, mant,
     band × 25 + nctx, …)`; `cur[k] = ±mag`.
   - `prev_nonzero = true`; `remaining -= 1`.
4. Store `cur[0..64]` into the component grid; `nz_counts[bi] = n`.
   After a component, if any fault occurred the whole stream is
   rejected (`Corrupt`).

Components are coded one after another with fresh model tables and
fresh neighbour state (residuals and nonzero counts start at zero);
`nz_counts` and `residuals` are per-component scratch indexed by grid
block.

### `PCJ2` rebuild

Decode the arithmetic stream into the per-component grids, invert the
grid → scan-order map to per-component scan-order coefficient arrays,
then run the baseline entropy re-encoder (below) with the candidate's
pad records. The re-encoded slice length MUST equal `slice_len`.

## `PCJ3` payload (additive progressive SOF2 container)

`PCJ3` is emitted whenever at least one candidate is progressive; it
carries baseline candidates (`kind 0`) and progressive candidates
(`kind 1`) in one payload. After the `PCJ3` candidate table and skeleton
(with its codec byte):

```text
repeat n_candidates (in table order):
  varint arith_len
  arith_len bytes                       // arithmetic-coded coefficient stream
  if kind == 0 (baseline):
    varint n_segments                   // decoded via read_pad_records: 1..=n_segments(geo)
    n_segments × (u8 pad_bits, u8 pad_value)
  if kind == 1 (progressive):
    repeat n_slices (the candidate's slices, in order):
      varint n_segments                 // 1..=blocks_total + 1
      n_segments × (u8 pad_bits, u8 pad_value)
```

Every pad count MUST be `>= 1` (zero is invalid) and each `pad_bits
<= 7`. For progressive candidates the pad records of **all** slices are
read before any slice is rebuilt.

### `kind 0` — baseline candidate

Identical to `PCJ2`: the baseline header is parsed from the rebuilt
skeleton prefix, the grid geometry and arithmetic stream are the same,
and the slice is rebuilt with the baseline entropy re-encoder. The
decoder's block-count budget is
`min(16 × plaintext_len + 65,536, 2,000,000)` blocks.

### `kind 1` — progressive (SOF2) candidate

**Frame and scan script.** Progressive metadata lives in the rebuilt
header prefix, not in the payload. Re-parsing the output prefix from
`soi_offset` yields the SOF2 frame and the SOS of each scan:

- SOF2: precision 8, `1 <= nf <= 4` components, `h, v` in `1..=4`,
  unique component IDs, nonzero `width`/`height`, segment length
  `6 + 3 × nf`.
- DHT tables: class 0/1, id `<= 3`, `1..=256` symbols per table; any
  HUFFVAL order is accepted (a table's symbol list order is preserved
  as a synthetic symbol space), duplicate symbols are rejected.
- SOS rules for a progressive scan: `1 <= ns <= nf`; scan components
  unique and present in the SOF; DC/AC table ids `<= 3`;
  - `Ss == 0` requires `Se == 0` (DC scan; `ns > 1` allowed, interleaved);
  - `Ss > 0` requires `ns == 1` and `Ss <= Se <= 63` (AC band scan);
  - `Al <= 13`; `Ah == 0` or `Ah == Al + 1`;
  - DC scans with `Ah == 0` require the DC table; AC scans require the
    AC table.
- Up to 1024 scans per candidate; each scan's header is parsed from the
  output prefix at the same `soi_offset`; the parsed frame MUST be
  identical for every scan (`frame did not change`).

**Progressive geometry.** For each frame component (in SOF order):

- `mcu_cols = ceil(W / (8 × max_h))`, `mcu_rows = ceil(H / (8 × max_v))`;
- `real_w = ceil(W × h / (8 × max_h))`,
  `real_h = ceil(H × v / (8 × max_v))` (the non-interleaved scan extent);
- `pad_w = mcu_cols × h`, `pad_h = mcu_rows × v` (the padded block grid,
  matching libjpeg's virtual coefficient array).

The arithmetic stream codes the **padded** grids in **frame-component
order** (not scan order): per component, `pad_w × pad_h` blocks in
raster order, 64 zigzag coefficients per block. Padded edge blocks
have zero coefficients where scans never visit them; they MUST
arithmetically decode to zero. Block count budget:
`min(16 × plaintext_len + 65,536, 2,000,000)`.

**Scan geometry.** A multi-component scan is DC-only and interleaved:
`total_mcus = mcu_cols × mcu_rows`, each MCU visits the scan
components in SOS order and `h × v` blocks per component in
`(by, bx)` order; the block `(mcu row r, column c, by, bx)` of a
component maps to padded-grid index
`(r × v + by) × pad_w + c × h + bx`. A single-component scan is
non-interleaved: `total_mcus = real_w × real_h`, one block per MCU in
raster order over the component's `real_w × real_h` blocks; block `m`
maps to padded-grid index `(m / real_w) × pad_w + (m % real_w)`.
`n_segments = 1` when `restart_interval == 0` or `total_mcus == 0`,
else `ceil(total_mcus / restart_interval)`.

**Canonical scan re-encoding.** Each scan is re-encoded from the
arithmetic-decoded coefficient grids and its pad records exactly as
IJG/libjpeg-turbo does, so the original entropy bytes are reproduced
bit-for-bit. Rules:

- **DC first scan (`Ah == 0`)**: per block, `dc_shifted = dc >> Al`
  (arithmetic shift); `diff = dc_shifted − previous_dc` (per scan
  component predictor, reset to 0 at scans and restarts); emit the
  Huffman symbol `category(diff)` and, when the category `size > 0`,
  the `size` magnitude bits (JPEG EXTEND encoding). Category > 15 is
  an error.
- **DC refinement scan (`Ah == Al + 1`)**: per block emit one raw bit
  `(dc >> Al) & 1`.
- **AC first scan**: for each block, form the list of nonzero values
  `|c| >> Al` (with sign) in `Ss..=Se`; if the list is non-empty and an
  EOB run is pending, flush it. Walk the list: emit `0xF0` (ZRL) for
  every 16 zeros before the coefficient; emit symbol
  `(run << 4) | size` where `size = category(signed |c| >> Al)`
  (`1..=15`) followed by the `size` magnitude bits; reset `run`.
  Trailing zeros after the last nonzero account for `trailing =
  (Se − Ss + 1) − (last_offset + 1)` (the whole band length when the
  block has no nonzeros); if `trailing > 0`, increment the EOB run;
  emit the EOB-run symbol when the run reaches `0x7FFF`.
- **AC refinement scan**: per block, collect the band entries with
  `|c| >> Al != 0`; let `eob` be the offset of the last entry with
  `|c| >> Al == 1` (last newly-nonzero coefficient; `0` when there is
  none). Walk the entries:
  - while `run > 15` and `offset <= eob`: flush the EOB run, emit
    `0xF0`, then emit the buffered correction bits, `run −= 16`;
  - previously-nonzero entry (`|c| >> Al > 1`): buffer one correction
    bit `(|c| >> Al) & 1`;
  - newly-nonzero entry (`|c| >> Al == 1`): flush the EOB run, emit
    symbol `(run << 4) | 1`, emit the sign bit (`1` = positive), emit
    the buffered correction bits, reset `run = 0`.
  After the block, `run += trailing`; if `run > 0` or correction bits
  remain buffered, increment the EOB run, append the block's
  correction bits to the pending-bits buffer, and flush the EOB run
  when the run reaches `0x7FFF` or the pending buffer exceeds
  `MAX_CORR_BITS − 64 + 1 = 937` bits (`MAX_CORR_BITS = 1000`; a buffer
  over 1000 bits is an error).
- **EOB-run emission**: if `eobrun > 0`, let `nbits = floor(log2(eobrun))`
  (`nbits <= 14`); emit Huffman symbol `nbits << 4` followed by the
  low `nbits` bits of `eobrun`; clear `eobrun` and emit the pending
  correction bits.
- **Restart markers**: when `restart_interval > 0` and the MCU index
  `mcu > 0` is divisible by `restart_interval`: flush the pending EOB
  run (AC scans), flush the partial byte using the segment's pad
  record (`pad_bits`, `pad_value`), emit raw marker
  `FF (D0 + (seg_idx mod 8))`, increment `seg_idx`; DC scans reset the
  DC predictors, AC scans reset the EOB run and both correction-bit
  buffers.
- **End of scan**: flush the pending EOB run (AC scans), finish with
  the pad record of the last segment; `seg_idx + 1` MUST equal the
  number of pad records for the slice.
- The resulting slice length MUST equal the recorded `slice_len`.

## Baseline entropy re-encoder (shared by `PCJ1`, `PCJ2`, `PCJ3` kind 0)

Re-emits the Huffman-coded scan from per-component scan-order
coefficients (`blocks × 64` zigzag-ordered values per component) and the
pad records, using the MSB-first bit writer:

- Build canonical Huffman encoders for each scan component's DC and AC
  tables from the re-parsed DHT lengths (RFC 1951 canonical code
  assignment; codes written MSB-first, maximum 16 bits).
- Per MCU `mcu = 0..total_mcus`: if `restart_interval > 0` and
  `mcu > 0` and `mcu % restart_interval == 0`: flush the partial byte
  with the next pad record `(pad_bits, pad_value)`, emit raw marker
  `FF (D0 + (seg_idx mod 8))`, increment `seg_idx`, and reset all DC
  predictors. Then for each scan component, for each of its
  `blocks_per_mcu` blocks in order: emit the block's DC difference
  (symbol = category, then magnitude bits; category > 15 is an error)
  and its AC coefficients (run/size symbols, `0xF0` ZRL for each 16
  zeros, magnitude bits, trailing `0x00` EOB when the block ends in
  zeros; category > 15 is an error).
- After the last MCU, flush the partial byte with the pad record of
  the final segment; `pads.len()` MUST equal `geo.n_segments`.
- Byte stuffing: after every emitted `0xFF` data byte the writer emits
  `0x00`.

## Writer rules (informative)

- **Candidate scanning.** The writer scans for `FF D8 FF` (SOI), tries
  baseline first and then progressive, skips SOIs inside an already
  accepted candidate's covered range, and accepts at most 4096
  candidates. Baseline acceptance requires the entropy segment to end at
  `0xFF` or the buffer end and the canonical re-encode to equal the
  original scan bytes; progressive acceptance requires every scan slice
  rebuild to equal the original bytes. A file failing these gates falls
  back to the writer's other codecs.
- **Version selection.** `PCJ3` is emitted iff at least one progressive
  candidate exists (baseline candidates in the same buffer are carried
  as `PCJ3` kind 0); otherwise `PCJ2` is emitted. `PCJ1` is never
  emitted.
- **Mode selection.** For each candidate container the writer builds
  the payload, then compares the 13-byte header + raw payload (`mode 0`)
  against the header + XZ-compressed payload (`mode 2`, same
  `payload_len`) and keeps the strictly smaller container; a tie keeps
  the raw payload. The skeleton inside the payload is XZ-compressed iff
  its compressed length is strictly smaller than the raw skeleton; a
  tie keeps raw.
- **Thresholds.** Inputs shorter than 128 bytes (`MIN_TRANSFORM_LEN`) or
  with no accepted candidate fail the codec (`Corrupt`), and the writer
  falls back. The codec has no knobs of its own; the profile's XZ
  tunables apply only to the skeleton and whole-payload XZ streams.
- **Writer integration.** The `raw-image` categorizer claims whole JPEG
  files of at least 1 KiB whose first three bytes are `FF D8 FF`;
  `max-ratio` profiles try `precomp-jpeg` in the chunk tournament; a
  candidate is accepted only if strictly smaller than the competing
  encoding.

## Validation rules

1. `magic` MUST be `PCJ1`, `PCJ2` or `PCJ3`; the container MUST be at
   least 13 bytes long; `mode` MUST be `0` for `PCJ1` and `0` or `2`
   for `PCJ2`/`PCJ3`.
2. `plaintext_len` MUST equal the drop record's `plaintext_len`;
   `payload_len` MUST NOT exceed `min(4 × plaintext_len + 1,048,576,
   u32::MAX)`; the payload (raw in mode 0, XZ-decompressed in mode 2 or
   `PCJ1`) MUST have length exactly `payload_len`.
3. Candidate table: PCJ1/PCJ2 `n_candidates <= 4096` and
   `<= payload.len() + 1`; PCJ3 `n_candidates` in `1..=4096` and
   `<= payload.len() + 1`, `kind` in `{0, 1}`, `n_slices` in
   `1..=4096`, kind 0 `n_slices == 1`, non-decreasing `soi_offset`,
   non-overlapping ordered slices. In all versions: every `slice_len > 0`,
   `soi_offset < slice_offset`, `slice_offset + slice_len <=
   plaintext_len`, slices non-overlapping and ordered; Σ slice lengths
   `<= plaintext_len`.
4. Skeleton: `skeleton_codec` in `{0, 1}`; raw skeleton length equals
   `skeleton_len`; XZ skeleton decodes to exactly `skeleton_len`; the
   skeleton MUST be fully consumed and each slice MUST start exactly at
   its recorded offset.
5. Rebuilt slices MUST equal their recorded `slice_len`; the output
   MUST equal `plaintext_len`; no payload bytes may remain after the
   last candidate (`trailing payload bytes` is `Corrupt`).
6. JPEG header parse (re-parsed from the rebuilt prefix): SOI required;
   SOF before SOS; baseline SOF0/SOF1 and `Ss=0, Se=63, Ah=Al=0` with
   `ns != 0`, components resolvable, table ids `<= 3`,
   `seg_len == 1 + 2×ns + 3`; progressive SOF2 with the scan script
   rules above (unique scan components, `Ss/Se/Ah/Al` constraints,
   `Al <= 13`, `Ah == 0 || Ah == Al + 1`, required Huffman tables);
   DHT class `<= 1`, id `<= 3`, `1..=256` symbols, baseline symbols
   strictly increasing within each code length (canonical), progressive
   any HUFFVAL order with no duplicates; DRI segment length 4; marker
   loop bounded at 100,000.
7. Pad records: `pad_bits <= 7`; PCJ1/PCJ2 `n_segments` equals the
   geometry-derived `n_segments`; PCJ3 pad counts `>= 1` and, for
   progressive slices, `<= blocks_total + 1`; the number of segments
   produced by re-encoding MUST equal the pad record count.
8. Arithmetic stream: component count and `blocks × 64` coefficient
   sizes MUST match the grids; faults (decision limit, overread, exponent
   `>= 31`, magnitude `> 1,048,576`, `remaining > slots_left`, DC
   predictor/residual overflow) reject the stream; grids MUST be
   `BlockGrid`-sized without overflow; block counts MUST fit the
   per-container budgets (PCJ1 `remaining × 8 + 65,536`, PCJ2
   `slice_len × 4 + 64`, PCJ3 `min(16 × plaintext_len + 65,536,
   2,000,000)`).
9. PCJ1 coefficient planes: `n_nz <= blocks`; dense form has exactly
   `blocks` values; sparse `pos` MUST stay `< blocks`; zigzag varints
   MUST fit `u32`.
10. PCJ3 progressive: every scan's re-parsed frame MUST equal the first
    scan's frame; every scan MUST consume slice bytes; scan count
    bounded (encoder 1024, decoder `n_slices <= 4096`).

## Determinism

Given the same plaintext and the same XZ tunables, the container bytes
are a pure function of the input: candidate scanning and ordering are
deterministic, the coefficient traversal and arithmetic coder are
integer-only with fixed order and per-component fresh models, the
canonical entropy re-encoders reproduce the exact decisions described
above, version and mode selection are fixed, and the XZ streams are
deterministic.

## Cross-references

- [`registries/11-codec.md`](../registries/11-codec.md) — codec id `0x37`
- [`57-text-xform-container.md`](57-text-xform-container.md) — the
  `magic | mode | plaintext_len | payload_len | body` container shape
- [`C-codec-container-vectors.md`](../appendices/C-codec-container-vectors.md)
  — pinned `PCJ1`, `PCJ2` and `PCJ3` vectors
- limnifs/limnifs#562, #615, #636 — implementation and measurements
