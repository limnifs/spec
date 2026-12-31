# 61 — precomp-deflate container (codec `0x36`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x36`)
**Decoded payload:** the drop's plaintext, byte-exact
**Total width:** `13 + len(xz stream)`
**Container versions:** `PCD1` (legacy, decode-only) and `PCD2` (current
writer output — see below). Both use codec id `0x36`; the first four
bytes select the version. A reader MUST accept both.

## Purpose

A generic LZ encoder cannot see through DEFLATE: a ZIP/JAR, GZIP file or
PNG carries an RFC 1951 stream whose compressed bytes look like noise to
XZ/LZMA, so the writer either stores them raw or pays LZMA a pass that
finds nothing. `precomp-deflate` is a **lossless** container-aware
recompressor: it finds DEFLATE streams inside the containers the writer
recognizes, decodes them to raw bytes recompressed by the profile's XZ
stream, and stores the per-stream metadata needed to rebuild each
original stream byte-for-byte. Decode rebuilds each DEFLATE stream
bit-exactly from its raw bytes and metadata and re-inserts it into the
skeleton (the original bytes minus the DEFLATE spans). The output is the
exact input block, so drop identity (`BLAKE3(plaintext)`) is unchanged.

Three metadata layouts exist, selected per stream:

- **exact** (`PCD1`, and `PCD2` `meta_mode = 0`): the columnar token
  streams — every literal run length, match length code and distance of
  every Huffman block;
- **predictor** (`PCD2` `meta_mode = 1`): a deterministic zlib parse
  predictor replays over the stream's decoded bytes and only the
  **deviations** from its token stream are stored. A stream produced by
  a predictor configuration typically matches it with zero deviations,
  so its metadata collapses to the verbatim block headers;
- **re-encoder** (`PCD2` `meta_mode = 2`, limnifs/limnifs#657): for a
  stream the predictor reproduced with zero deviations, a byte-exact
  zlib encoder (the same parse plus zlib's block/Huffman coding) is
  re-run at decode time from the decoded bytes, so the per-stream
  metadata collapses to a single zlib configuration id byte.

## Container `PCD1` / `PCD2`

| Offset | Width | Field         | Type     | Notes                                                       |
|-------:|------:|---------------|----------|-------------------------------------------------------------|
| 0      | 4     | magic         | ASCII    | `0x50 0x43 0x44 0x31` (`PCD1`) or `0x50 0x43 0x44 0x32` (`PCD2`) |
| 4      | 1     | mode          | `u8`     | MUST be `0` (transformed payload)                           |
| 5      | 4     | plaintext_len | `u32` LE | byte length of the reconstructed plaintext                  |
| 9      | 4     | payload_len   | `u32` LE | **uncompressed** byte length of the transformed payload     |
| 13     | …     | payload_xz    | bytes    | XZ stream decoding to exactly `payload_len` bytes           |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'PCD?' | 00 | plain_l | pay_l   |  xz stream (payload)             |
 +--------+----+---------+---------+------------------------ ... -----+
```

`plaintext_len` MUST equal the drop record's `plaintext_len`. The XZ
stream occupies the rest of the codec payload (`bytes 13..end`) and MUST
decode to exactly `payload_len` bytes. `payload_len` is bounded: a
reader MUST reject `payload_len` above
`min(4 × plaintext_len + 1,048,576, u32::MAX)` before decoding the XZ
stream.

There is no raw/passthrough container mode for `0x36`: `mode` MUST be
`0`. When the writer cannot transform the block, the codec returns an
error and the writer falls back to its normal codecs (the drop is stored
opaque).

`PCD1` and `PCD2` differ only in the payload's stream table: `PCD2`
carries a per-stream `meta_mode` byte (below); `PCD1` omits it and every
stream is exact metadata. Everything else is identical. `PCD1` is
decode-only legacy (written by v0.4.7); the current encoder always
emits `PCD2`.

### Shared field encodings

- **Unsigned LEB128 varint** — little-endian 7-bit groups; each byte's
  bit 7 is the continuation bit. A varint is at most 10 bytes; the 10th
  byte may contribute only 0 or 1 (higher bits overflow) and a 10th
  byte with the continuation bit set is invalid. Non-minimal encodings
  are accepted on read; the encoder writes minimal forms. Values are
  `u64`; offsets/lengths are then range-checked against `usize`.
- No zigzag encoding, no fixed-width integers in the payload, and no
  checksum: the only fixed-width fields are the container header
  (`u32` LE) and single bytes (`mode`, `meta_mode`, `predictor_id`,
  kind byte, length-code byte, `tail_pad`, packed header bytes).
- Inside rebuilt DEFLATE streams, stored-block `LEN`/`NLEN` are `u16`
  LE (recomputed from `stored_len`, not stored separately) and bit
  packing is LSB-first per RFC 1951.

## Transformed payload

After the XZ layer, the payload is the concatenation of four regions:

```text
[ stream table ][ skeleton ][ raw pool ][ meta pool ]
```

The stream table is parsed first; the three following region lengths are
computed from it and from `plaintext_len` (none is stored explicitly):

- `skeleton_len = plaintext_len − Σ slice_len` over every stream and
  slice (checked subtraction);
- the payload body after the table MUST have length exactly
  `skeleton_len + Σ raw_len + Σ meta_len`;
- `skeleton = body[0 .. skeleton_len]`, `raw_pool = body[skeleton_len ..
  skeleton_len + Σ raw_len]`, `meta_pool = body[skeleton_len + Σ raw_len
  ..]`;
- stream `i`'s decoded bytes are `raw_pool[raw_off .. raw_off + raw_len]`
  and its metadata blob is `meta_pool[meta_off .. meta_off + meta_len]`.

### Stream table

```text
varint n_streams
repeat n_streams times:
  varint n_slices
  repeat n_slices times:
    varint slice_offset          // absolute offset in the plaintext
    varint slice_len             // > 0
  varint raw_off                 // offset into the raw pool
  varint raw_len                 // bytes
  varint meta_off                // offset into the meta pool
  varint meta_len                // bytes
  u8     meta_mode               // PCD2 ONLY; omitted in PCD1
```

- `n_slices` is `1..=payload_len`; every `slice_len > 0`;
  `slice_offset + slice_len <= plaintext_len`; a stream's slices are
  ascending and non-overlapping (`slice_offset >= previous end`).
- The concatenation of a stream's slices, in order, is the original
  DEFLATE stream's bytes. Multiple slices express a stream split across
  non-contiguous spans of the input (PNG `IDAT` chunks: the zlib/DEFLATE
  bytes are interrupted by chunk framing); a plain ZIP or GZIP stream is
  one slice.
- The **skeleton** is the plaintext with every slice (across all
  streams, in order) removed, byte for byte. On decode, slices across
  streams MUST be ordered and MUST NOT interleave (`slice_offset >=
  previous slice end`); the skeleton bytes fill the gaps.
- `raw_off`/`raw_len` and `meta_off`/`meta_len` are explicit offsets into
  the two pools; any in-bounds range is valid (the encoder writes
  sequential, disjoint ranges). `raw_len`/`meta_len` may be 0.
- `meta_mode` (PCD2 only) is `0` = exact token metadata, `1` = predictor
  deviations, `2` = re-encoder configuration. Any other value is
  invalid. In `PCD1` every stream has exact metadata.

### Reconstructing the plaintext

For each stream in table order:

1. Compute `stream_len = Σ slice_len` for the stream.
2. Rebuild the DEFLATE stream (`stream_len` bytes) from the stream's
   `raw` bytes, `meta` blob and `meta_mode` (below).
3. For each slice `(off, len)` in order: copy the skeleton gap up to
   `off`, append `stream[0..len]`; advance the stream cursor by `len`.
4. After all streams, append the remaining skeleton. The rebuilt stream
   bytes MUST be fully consumed by the slices (`Σ slice_len ==
   stream_len`), the skeleton MUST be fully consumed, and the output
   MUST equal `plaintext_len` bytes.

## Exact metadata (`PCD1`; `PCD2` `meta_mode = 0`)

The metadata blob is a **block table** followed by three columnar token
regions and a final pad byte:

```text
Block table (repeated until the block whose BFINAL bit is 1):
  varint nbits
  ceil(nbits / 8) bytes  packed       // verbatim LSB-first header bits
  if BTYPE == 0 (stored):
    varint stored_len                  // <= 65535
  else (BTYPE 1 fixed / 2 dynamic):
    varint n_matches                   // match tokens in this block

varint runs_len                        // byte length of the runs region
runs_len bytes   runs region           // varints (see below)
Σ n_matches bytes lens region          // one byte per match, block/token order
(rest before tail_pad) dists region    // one varint per match, block/token order
u8 tail_pad                            // last byte of the metadata blob
```

### Block headers

- `nbits` is in `3..=16384` (`MAX_HEADER_BITS`). It covers the block's
  header bits starting at BFINAL:
  - fixed-Huffman block (BTYPE 1): 3 bits;
  - dynamic-Huffman block (BTYPE 2): 3 bits plus the complete RFC 1951
    dynamic header (`HLIT`, `HDIST`, `HCLEN`, the code-length code
    lengths in the RFC 1951 order `[16,17,18,0,8,7,9,6,10,5,11,4,12,3,
    13,2,14,1,15]`, and the run-length-coded literal/distance code
    lengths, including symbols 16/17/18);
  - stored block (BTYPE 0): 3 bits plus the zero-to-byte-alignment
    padding bits that follow (so `nbits` is `3..=10` and the stored
    block's `LEN` begins on the next byte boundary).
- `packed` is the verbatim bit copy of the stream from the block's
  first header bit: bit `i` of `packed` is bit `hdr_start + i` of the
  stream, packed LSB-first (`packed[i >> 3] >> (i & 7)`). Byte 0 bit 0
  is BFINAL and bits 1–2 are BTYPE (LSB-first). The unused high bits of
  the last `packed` byte are zero on the wire and are not separately
  validated.
- Dynamic Huffman tables are **not** stored separately. The decoder
  re-parses the dynamic header from `packed` to recover the canonical
  literal/length and distance code-length vectors; BTYPE 1 uses the
  RFC 1951 fixed lengths. BTYPE 3 is invalid.
- The block table terminates at the first block with BFINAL = 1. Each
  Huffman block's rebuilt token sequence is followed by the
  end-of-block symbol 256.

### Token regions

- **runs region**: for every Huffman block, in block order, `n_matches
  + 1` unsigned varints giving the lengths of its literal runs
  (interleaved with the matches); the trailing run may be 0. Literal
  *bytes* are not stored in metadata — they are read from the raw pool
  at the current output position.
- **lens region**: exactly one byte per match (`Σ n_matches` bytes), in
  block/token order: the stored value is `length − 3` (`0..=255`),
  i.e. match lengths `3..=258`. A length code `c` encodes length
  `c + 3`; length 258 uses the canonical symbol 285 (index 28, no extra
  bits). Every byte value `0..=255` is valid; the alternate 258 encoding
  (symbol 284 plus extra bits 31) is never produced and is rejected at
  parse time.
- **dists region**: one unsigned varint per match, in block/token order:
  the distance value directly, in `1..=32768`. The distance symbol and
  extra bits are derived from the RFC 1951 distance table.

### Exact-mode rebuild

1. Parse the block table, `runs_len`, and split the body before the
   final `tail_pad` byte into the runs (first `runs_len` bytes), lens
   (next `total_matches` bytes), and dists (the rest) regions.
2. Emit the stream with an LSB-first bit writer, output cursor `p = 0`
   over the raw pool:
   - write `packed` verbatim (`nbits` bits);
   - stored block: the header bits MUST end byte-aligned; write
     `stored_len` as `u16` LE, then `!stored_len` as `u16` LE, then
     `stored_len` bytes from the raw pool; advance `p`;
   - Huffman block: rebuild canonical literal/length and distance
     encoders from the header bits; for `i in 0..=n_matches`: read a
     varint literal run and emit that many literal symbols using
     raw-pool bytes `raw[p..]`, then (if `i < n_matches`) read one
     length-code byte, emit its length symbol plus extra bits, read a
     distance varint, emit its distance symbol plus extra bits, and
     advance `p` by the match length; finally emit end-of-block symbol
     256.
3. The runs, lens and dists regions MUST be fully consumed, `p` MUST
   equal the raw-pool length, and the bit writer is finished with
   `tail_pad`: if the stream ends on a partial byte, `tail_pad` holds the
   unused high bits of that byte (`stream_last & !((1 << used_bits) −
   1)`); on a byte-aligned stream `tail_pad` MUST be 0. `tail_pad` is
   OR-ed into the last byte, so even non-zero padding bits from the
   original encoder are reproduced.
4. The rebuilt stream length MUST equal `stream_len` (the sum of the
   stream's slice lengths).

## Predictor metadata (`PCD2` `meta_mode = 1`)

```text
u8 predictor_id                        // 1..=15 (table below)
Block table (repeated until the block whose BFINAL bit is 1):
  varint nbits
  ceil(nbits / 8) bytes  packed        // same rules as exact mode
  if BTYPE == 0 (stored):
    varint stored_len                  // <= 65535
  else (BTYPE 1 fixed / 2 dynamic):
    varint n_tokens                    // total tokens in this block
    varint n_mismatches                // <= n_tokens

varint gaps_len
varint kinds_len
varint lens_len
gaps_len bytes    gaps region          // varints: matched tokens before each mismatch
kinds_len bytes   kinds region         // one byte per mismatch: 0 literal, 1 match
lens_len bytes    lens region          // one byte per match mismatch: length − 3
(rest before tail_pad) dists region    // varints: one distance per match mismatch
u8 tail_pad                            // last byte of the metadata blob
```

The `predictor_id` byte is the **first byte of the stream's metadata
blob** (at `meta_pool[meta_off]`), not a field of the payload header or
the container. It is present only when `meta_mode = 1`; exact metadata
starts directly with the first block's `varint nbits`.

### Predictor configurations

`predictor_id` selects a deterministic LZ77 parse predictor over the
stream's decoded bytes (the stream's raw-pool bytes). Both encoder and
decoder hold those bytes, so the predictor needs nothing else. Ids are
append-only wire format; 0 and 16–255 are unregistered and invalid.

| id | constant | parser | zlib level / strategy | good_len, max_lazy, nice_len, max_chain |
|---:|---|---|---|---|
| 1 | `PREDICTOR_ZLIB6` | slow | L6, `Z_DEFAULT_STRATEGY` (legacy id) | 8, 16, 128, 128 |
| 2 | `PREDICTOR_ZLIB4` | slow | L4, default | 4, 4, 16, 16 |
| 3 | `PREDICTOR_ZLIB5` | slow | L5, default | 8, 16, 32, 32 |
| 4 | `PREDICTOR_ZLIB7` | slow | L7, default | 8, 32, 128, 256 |
| 5 | `PREDICTOR_ZLIB8` | slow | L8, default | 32, 128, 258, 1024 |
| 6 | `PREDICTOR_ZLIB9` | slow | L9, default | 32, 258, 258, 4096 |
| 7 | `PREDICTOR_ZLIB1_FAST` | fast | L1 | 4, 4, 8, 4 |
| 8 | `PREDICTOR_ZLIB2_FAST` | fast | L2 | 4, 5, 16, 8 |
| 9 | `PREDICTOR_ZLIB3_FAST` | fast | L3 | 4, 6, 32, 32 |
| 10 | `PREDICTOR_ZLIB4_FILTERED` | slow, filtered | L4, `Z_FILTERED` | 4, 4, 16, 16 |
| 11 | `PREDICTOR_ZLIB5_FILTERED` | slow, filtered | L5, `Z_FILTERED` | 8, 16, 32, 32 |
| 12 | `PREDICTOR_ZLIB6_FILTERED` | slow, filtered | L6, `Z_FILTERED` | 8, 16, 128, 128 |
| 13 | `PREDICTOR_ZLIB7_FILTERED` | slow, filtered | L7, `Z_FILTERED` | 8, 32, 128, 256 |
| 14 | `PREDICTOR_ZLIB8_FILTERED` | slow, filtered | L8, `Z_FILTERED` | 32, 128, 258, 1024 |
| 15 | `PREDICTOR_ZLIB9_FILTERED` | slow, filtered | L9, `Z_FILTERED` | 32, 258, 258, 4096 |

The predictor is zlib's `deflate_slow` (ids 1–6, 10–15) and
`deflate_fast` (ids 7–9) with `windowBits = 15`, `memLevel = 8`
(32 KiB window), `Z_DEFAULT_STRATEGY` or `Z_FILTERED` (`filtered`).
Shared constants: `MIN_MATCH = 3`, `MAX_MATCH = 258`, `MAX_DIST = 32506`
(32768 − 262), `TOO_FAR = 4096`, 15-bit three-byte hash
`((d[p] << 10) ^ (d[p+1] << 5) ^ d[p+2]) & 0x7FFF`, hash chains indexed
modulo the window (`0x7FFF`). The predictor produces tokens
`Literal` or `Match { length, distance }`.

The details an independent implementation must reproduce:

- A position at absolute offset 0 is never a match source: hash-chain
  head entries are absolute positions or the sentinel `NIL = -1` (no
  entry; the chain is followed only for head positions `> 0`), and
  chains are limited to positions `> 0` and `>= p − MAX_DIST`.
- Match search returns the longest match (`3..=258`), stopping early at
  `nice_len`; chain depth is bounded by `max_chain` and chains shorter
  than `good_len` are searched further (zlib `configuration_table`
  semantics).
- A length-3 match at distance `> TOO_FAR` (4096) is discarded. Under
  `filtered` (`Z_FILTERED`), matches of length `<= 5` are discarded.
- `deflate_slow` (slow) is lazy: after a match at `p`, the parser tests
  whether a match at `p+1` is longer, emitting a literal and shifting
  the match in that case. `deflate_fast` (fast) is greedy and inserts
  strings inside a match into the hash table up to `max_lazy` bytes.
- The canonical 258 length symbol is used (symbol 285, no extra bits).
- The predictor is a pure function of `(raw bytes, predictor_id)`
  started from an empty hash table at position 0.
- **Resynchronisation.** After a mismatch the decoder and encoder both
  resynchronise the predictor at the next output position `p`:
  hash insertions at positions `>= p` are rolled back, the lazy-match
  state is cleared, and the hash chains covering positions before `p`
  are retained. A stored block carries no tokens: after its bytes are
  copied/emitted the predictor is fast-forwarded to `p` (`skip_to`),
  inserting the stored bytes into the hash chains. **Huffman blocks do
  not reset the predictor**: its state carries across block boundaries
  (only a mismatch resynchronises, only a stored block fast-forwards).

### Deviation stream

Per Huffman block, the encoder walks the block's actual tokens (from
the parsed DEFLATE stream) with an output cursor `p` starting at 0
across the whole stream:

1. `predicted = predictor.next_token()`.
2. If `predicted == tok` (exact equality: same literal, or same
   `{length, distance}`): increment `gap`; nothing is written.
3. On mismatch: write `varint(gap)` to the **gaps** region and reset
   `gap = 0`; then:
   - literal: push `0` to the **kinds** region;
   - match: push `1` to the **kinds** region, push `length − 3` (one
     byte) to the **lens** region, and write `varint(distance)` to the
     **dists** region;
   advance `p` by the actual token's output length and resynchronise
   the predictor at the new `p`.
4. After the block's tokens, append `varint(n_tokens)` and
   `varint(n_mismatches)` to the block table and emit end-of-block
   symbol 256 on the rebuild side.

There is no trailing gap after the last token and no per-block
terminator in the deviation regions: `n_mismatches` is the sole count
driving consumption. The regions are concatenated across blocks in
block order. A fully predicted block emits zero deviation bytes.

**Decoding:** after parsing the block table and slicing the regions,
for each block resolve its mismatch token positions from the gap
stream: with `cursor = 0`, for each of `n_mismatches`: `gap =
read_varint(gaps); pos = cursor + gap; require pos < n_tokens;
cursor = pos + 1`. Mismatch positions are therefore strictly increasing
and `< n_tokens`. Then for `token_index in 0..n_tokens`, ask the
predictor for its next token; if `token_index` is the next mismatch
position, consume one kind byte (`0` → literal, `1` → match: consume
one lens byte for the length and one distance varint) and use that
actual token; otherwise use the predicted token. Emit the token into
the LSB-first bit writer (literal symbol; match length symbol + extra
bits, distance symbol + extra bits) and advance `p`; after emitting a
mismatch resynchronise the predictor at `p`. A stored block copies its
`stored_len` bytes from the raw pool and calls `skip_to`. After all
blocks: `p` MUST equal the raw-pool length, all deviation regions MUST
be fully consumed, and the stream is finished with `tail_pad` exactly
as in exact mode.

## Re-encoder metadata (`PCD2` `meta_mode = 2`)

```text
u8 config_id                           // 1..=15 (same id space as predictor_id)
```

The metadata blob MUST be exactly one byte. `config_id` names a zlib
configuration from the [Predictor configurations](#predictor-configurations)
table (the same wire ids as `predictor_id`: the parse parameters and the
zlib level/strategy pair).

**Rebuild.** The decoder runs the byte-exact zlib re-encoder for
`config_id` over the stream's raw-pool bytes and takes its output as
the stream bytes. The re-encoder is the complete zlib encoder for that
configuration with `windowBits = 15`, `memLevel = 8`:

1. **LZ77 parse** — the same predictor token stream as `meta_mode = 1`
   (zlib `deflate_slow` for levels 4–9, `deflate_fast` for levels 1–3,
   `Z_DEFAULT_STRATEGY` or `Z_FILTERED` per the table).
2. **Block buffering** — symbols are tallied until `lit_bufsize − 1`
   = 16 383 tokens (`lit_bufsize = 1 << (memLevel + 6)`); the block is
   flushed at that symbol count and a final block is flushed with
   BFINAL = 1 (possibly an empty final block when the last tally full
   coincided with the end of input).
3. **Huffman trees** — canonical literal/length and distance trees
   built from symbol frequencies the way zlib's `trees.c` does: a
   binary heap ordered by `(frequency, depth)` (`build_tree`),
   length assignment with the `MAX_BITS = 15` overflow repair
   (`gen_bitlen`), and bit-reversed canonical codes (`gen_codes`). An
   empty tree forces two singleton symbols; the end-of-block symbol
   256 always has frequency 1.
4. **Block header** — the code-length tree built by `scan_tree` /
   `send_tree` run-length coding (symbols 16 = repeat previous 3–6,
   17 = zeros 3–10, 18 = zeros 11–138), with `build_bl_tree`'s
   bit-length order `[16,17,18,0,8,7,9,6,10,5,11,4,12,3,13,2,14,1,15]`.
5. **Block type choice** (`_tr_flush_block`) — stored when
   `stored_len + 4 <= min(opt_lenb, static_lenb)` (4 = LEN/NLEN and
   byte alignment), else static Huffman when `static_lenb == opt_lenb`,
   else dynamic Huffman. `opt_lenb = (opt_len + 3 + 7) >> 3`,
   `static_lenb = (static_len + 3 + 7) >> 3`.
6. **Bit output** — zlib's 16-bit LSB-first `bi_buf` writer; stored
   blocks byte-align, write `LEN`/`NLEN` (`u16` LE) and the raw bytes;
   the final block is byte-aligned (`bi_windup`) with zero padding bits.

The re-encoded stream length MUST equal `stream_len` (the sum of the
stream's slice lengths). The encoder enforces the byte-exact gate
before writing: it runs the re-encoder for the zero-deviation
configuration and selects `meta_mode = 2` only when the output equals
the original DEFLATE stream bytes; otherwise the predictor metadata
(`meta_mode = 1`) or exact metadata (`meta_mode = 0`) is used.

## Byte-exact rebuild rule

Modes 0 and 1 rebuild the DEFLATE stream by re-emitting it from its
description with the LSB-first bit writer; mode 2 rebuilds it by
re-running the zlib re-encoder above from the raw-pool bytes:

- block header bits (`packed`, `nbits`) are copied verbatim;
- stored blocks write `LEN = stored_len` (`u16` LE) and `NLEN = !LEN`
  (`u16` LE) followed by `stored_len` raw-pool bytes;
- Huffman blocks re-encode every token with the canonical Huffman
  codes reconstructed from the block header bits (RFC 1951 canonical
  code assignment, codes written LSB-first) plus the RFC 1951 extra
  bits for lengths and distances, and close the block with symbol 256;
- the final partial byte carries `tail_pad` in its unused high bits.

The rebuilt output length MUST equal the original stream length (the
sum of its slice lengths). The writer enforces this **at encode time**
as an acceptance gate: before accepting a stream it re-encodes its own
description in the chosen mode and requires the result to equal the
original stream bytes. Any mismatch (non-canonical encoder choices,
reserved codes, truncation, a false-positive signature) rejects that
stream; a block with no accepted stream yields a codec error and the
writer falls back to its normal codecs.

## Wrappers, candidates, and fallback (informative writer rules)

- **Recognized DEFLATE sources** (scanned in order ZIP → GZIP → PNG;
  overlapping candidates are dropped):
  - **ZIP local file entries** — signature `PK\x03\x04`, method 8
    only, name length `1..=1024`; data starts at `header + 30 +
    name_len + extra_len`. With flag bit 3 set and compressed size 0
    (data descriptor), the stream is parsed to its end; otherwise the
    compressed-size field is used. The CRC field is not validated. The
    slice is the DEFLATE bytes.
  - **GZIP members** — signature `1F 8B 08`; reserved FLG bits zero;
    header end accounts for FEXTRA, FNAME, FCOMMENT and FHCRC; the
    stream is followed by the 8-byte trailer whose CRC32 (LE) and
    ISIZE (LE) are validated. Slice = the DEFLATE bytes.
  - **PNG `IDAT` zlib streams** — signature `\x89PNG\r\n\x1a\n`;
    consecutive `IDAT` chunks are concatenated. The zlib header is
    validated (`CM = 8`, `CINFO <= 7`, `(CMF<<8 | FLG) mod 31 == 0`,
    `FDICT` clear) and the Adler-32 (BE) trailer validated. Slices are
    the portions of the concatenated `IDAT` payload covering the
    DEFLATE stream (`[2, 2 + consumed)`), so the 2-byte zlib header and
    4-byte Adler-32 stay in the skeleton; multiple `IDAT` chunks produce
    multiple slices. PNG chunk CRCs are not validated.
  - Not recognized (no candidate): bare raw DEFLATE, standalone zlib
    streams outside PNG, deflate64, non-consecutive `IDAT`, ZIP methods
    other than 8, ZIP64.
- **Thresholds.** The codec refuses inputs shorter than 64 bytes
  (`MIN_TRANSFORM_LEN`), inputs with no accepted stream, and payloads
  over the container bound. Candidate parsing is bounded: header bits
  `<= 16384`; decoded stream length `<= stream_len × 1032 + 4096`
  (RFC 1951 expansion bound plus slack); stored block length
  `<= 65535`; metadata runaway guards.
- **Mode selection per stream** (deterministic): the encoder builds
  the exact metadata first, then tries the predictor configurations in
  the cost order `[1, 12, 7, 8, 9, 2, 10, 3, 11, 4, 13, 5, 14, 6, 15]`,
  keeping the smallest predictor metadata that is strictly smaller
  than the exact metadata and the incumbent. A candidate that
  reproduces the whole token stream with zero deviations short-circuits
  the search. When such a zero-deviation configuration exists, the
  encoder runs the re-encoder with it; if its output equals the
  original stream bytes, the stream gets `meta_mode = 2` with the
  one-byte `config_id` (always smaller than any other metadata).
  Otherwise **only if the predictor metadata is strictly smaller than
  the exact metadata (raw bytes, before XZ)** is the stream's
  `meta_mode` set to 1; a tie keeps exact (`meta_mode = 0`).
- **Container choice.** The current encoder always emits `PCD2`; `PCD1`
  is written by older releases and is decoded by the same path.
- **Writer integration.** `max-ratio` profiles try `precomp-deflate` in
  the chunk tournament and the `raw-image` categorizer claims whole PNG
  files; a precomp candidate is accepted only if its container is
  strictly smaller than the competing encoding.

## Validation rules

1. `magic` MUST be `PCD1` or `PCD2`; the container MUST be at least 13
   bytes long; `mode` MUST be `0`.
2. `plaintext_len` MUST equal the drop record's `plaintext_len`.
3. `payload_len` MUST be at most
   `min(4 × plaintext_len + 1,048,576, u32::MAX)`; the XZ stream MUST
   decode to exactly `payload_len` bytes.
4. Stream table: `n_streams <= payload_len + 1`; per stream
   `1 <= n_slices <= payload_len`; every `slice_len > 0`;
   `slice_offset + slice_len <= plaintext_len`; a stream's slices
   ascending and non-overlapping. `PCD2`: `meta_mode` in `{0, 1, 2}`.
5. Σ slice lengths `<= plaintext_len`; the body after the stream table
   MUST have length exactly
   `skeleton_len + Σ raw_len + Σ meta_len`.
6. Raw and metadata ranges MUST lie within their pools; slice ranges
   across streams MUST be ordered and non-interleaving; the skeleton
   and the rebuilt stream bytes MUST be fully consumed; the output
   length MUST equal `plaintext_len`.
7. Exact metadata: `nbits` in `3..=16384`; BTYPE != 3; `stored_len
   <= 65535`; block count bounded (`<= meta_len + 1`); `runs_len`
   and `runs_len + total_matches` fit the body before `tail_pad`; every
   length-code byte is valid (`0..=255`, mapping to `3..=258`, 258 →
   symbol 285); every distance varint is in `1..=32768`; the runs,
   lens and dists regions are fully consumed; the raw pool is fully
   consumed; `tail_pad` is legal; the rebuilt length equals the sum of
   slice lengths.
8. Predictor metadata: `predictor_id` in `1..=15`; `nbits`,
   `stored_len`, BTYPE rules as in exact metadata;
   `n_mismatches <= n_tokens`; `Σ n_tokens <= raw_len`; region length
   arithmetic checked and `gaps_len + kinds_len + lens_len <= body
   length`; mismatch positions strictly increasing and `< n_tokens`;
   kind byte in `{0, 1}`; length-code and distance rules as in exact
   metadata; the predictor MUST supply a token for every recorded
   token; all deviation regions, the raw pool and the rebuild are fully
   consumed; the rebuilt length equals the sum of slice lengths.
9. Re-encoder metadata: `meta_len` MUST be 1; `config_id` in
   `1..=15`; the re-encoded stream length MUST equal the sum of slice
   lengths.
10. Any truncated read, overflow, out-of-range varint, or unknown
   metadata mode is `Corrupt`.

## Determinism

Given the same plaintext and the same XZ tunables, the container bytes
are a pure function of the input: stream scanning and candidate order
are deterministic, each stream's metadata layout and predictor/re-encoder
configuration are chosen by the fixed rules above (strictly-smaller
comparison, fixed search order, ties keep exact), and the outer XZ
stream is deterministic. The codec has no knobs of its own; the
profile's XZ tunables apply only to the outer XZ stream.

## Cross-references

- [`registries/11-codec.md`](../registries/11-codec.md) — codec id `0x36`
- [`57-text-xform-container.md`](57-text-xform-container.md) — the same
  `13 + xz stream` container shape
- [`C-codec-container-vectors.md`](../appendices/C-codec-container-vectors.md)
  — pinned `PCD1`, `PCD2` mode-0, mode-1 and mode-2 vectors
- limnifs/limnifs#562, #614, #635, #657 — implementation and measurements
