# 52 — num-xform container (codec `0x27`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x27`)
**Total width:** variable — `18 + header_zstd_len + tail_len + 2 + Σ(4 + zstd_len)`

## Purpose

`num-xform` is a self-describing, typed **intra-file transform** for
numeric sample arrays stored in byte-addressable files (canonical use:
FITS images — big-endian 16-bit or 8-bit pixel arrays). It splits the
sample array into **byte/nibble planes** so the smooth component and the
noise bits of each sample compress against themselves instead of against
each other, and compresses each plane with ZSTD. One container format;
the `format` byte selects the sample layout. The container is the
**entire body of a drop**; the drop record's `plaintext_len` is the
length of the reconstructed file.

## Byte-offset table — container

| Offset | Width | Field           | Type    | Notes                                              |
|-------:|------:|-----------------|---------|----------------------------------------------------|
| 0      | 4     | magic           | ASCII   | `0x4E 0x58 0x46 0x31` (`NXF1`)                     |
| 4      | 1     | format          | `u8`    | `0x00` = U8 (8-bit samples), `0x01` = BE16 (big-endian 16-bit samples) |
| 5      | 4     | header_len      | `u32` LE | raw header byte length (`header_bytes`)          |
| 9      | 4     | header_zstd_len | `u32` LE | byte length of `header_zstd`                     |
| 13     | header_zstd_len | header_zstd | bytes | ZSTD frame decoding to exactly `header_len` bytes — the original header, verbatim |
| 13+hz  | 4     | sample_count    | `u32` LE | number of complete samples                       |
| 17+hz  | 1     | tail_len        | `u8`    | length of `tail` (`0` or `1` for BE16; `0` for U8) |
| 18+hz  | tail_len | tail         | bytes   | verbatim bytes that follow the samples (padding) |
| 18+hz+t| 2     | plane_count     | `u16` LE | `1` for U8, `3` for BE16                         |

Then `plane_count` plane records, in order:

| Field     | Width | Type    | Notes                                             |
|-----------|------:|---------|---------------------------------------------------|
| zstd_len  | 4     | `u32` LE | byte length of the plane's ZSTD stream           |
| plane     | zstd_len | bytes | ZSTD frame decoding to the plane's raw length (see below) |

The whole container is the drop payload. `plaintext_len` MUST equal
`header_len + sample_count × bytes_per_sample + tail_len` (bytes per
sample: 1 for U8, 2 for BE16).

## Sample layout and planes

All planes carry **forward wrapping byte deltas**:
`p[0] = raw[0]`, `p[j] = raw[j] − raw[j−1] (mod 256)`. Decoding
prefix-sums the plane: `raw[j] = raw[j−1] + p[j] (mod 256)`, seed
`raw[−1] = 0`.

### `format = 0x00` (U8) — 1 plane

The `sample_count` samples are single bytes. Plane 0 has raw length
`sample_count` and is the delta stream of the samples.

### `format = 0x01` (BE16) — 3 planes

Each sample is a big-endian 16-bit value: high byte `H[i]`, low byte
`L[i]`; the file's sample array starts at `header_len` and is
`2 × sample_count` bytes long. The low byte is split into two nibbles
`N_hi[i] = L[i] >> 4` and `N_lo[i] = L[i] & 0x0F`. The three raw
streams are:

- **Plane 0 — high bytes** (`sample_count` bytes): `H[0..sample_count]`.
- **Plane 1 — packed high nibbles** (`ceil(sample_count/2)` bytes): two
  samples per byte, pair index `k = i / 2`:
  - even sample (`i = 2k`) in the LOW nibble (bits 0–3),
  - odd sample (`i = 2k+1`) in the HIGH nibble (bits 4–7):
    `pair[k] = N_hi[2k] | (N_hi[2k+1] << 4)`.
  - When `sample_count` is odd, the top nibble of the last pair is 0.
- **Plane 2 — packed low nibbles**: the same packing over `N_lo`.

Each of the three raw streams is then delta-coded **as packed bytes**
(plane 1 and 2 deltas are taken on the packed byte sequence, not on
per-sample nibbles). Decoding prefix-sums the packed stream.

## Reconstruction

1. Decompress each plane to its raw length: U8 → one plane of
   `sample_count`; BE16 → `sample_count`, `ceil(sample_count/2)`,
   `ceil(sample_count/2)`.
2. Prefix-sum each plane (wrapping `u8`).
3. U8: `out = header_bytes ‖ plane0`.
4. BE16: for `i` in `0..sample_count`:
   - let `pair_hi = plane1[i / 2]`, `pair_lo = plane2[i / 2]`;
   - even `i`: `low = ((pair_hi & 0x0F) << 4) | (pair_lo & 0x0F)`;
   - odd `i`: `low = ((pair_hi >> 4) << 4) | (pair_lo >> 4)`;
   - emit `H[i]` (from plane 0) then `low`.
5. Append `tail`. The result MUST have length `plaintext_len`.

## Validation rules

A writer MUST NOT emit a container, and a reader MUST reject a payload, when:

- the magic is not `NXF1`, or the header is truncated;
- `format` is not `0x00` or `0x01`;
- `header_len + sample_count × bytes_per_sample + tail_len` differs from
  `plaintext_len`;
- a ZSTD stream decodes to a length other than its declared raw length
  (`header_len` for the header; the plane's raw length from the table
  above);
- the plane layout does not match the format: U8 needs exactly one plane
  of `sample_count`; BE16 needs exactly three planes of
  `sample_count`, `ceil(sample_count/2)`, `ceil(sample_count/2)`;
- bytes remain after the last plane;
- (writers only) `sample_count == 0`, or `tail_len` exceeds 1.

## Header boundary

`header_len` is derived by the writer from the file's own structure (for
FITS: `BITPIX` 8/16 and `NAXIS1 × NAXIS2` give the pixel count;
`header_len = file_len − pixels × bytes_per_sample`). The container
stores `header_len`, so a conformant decoder needs no knowledge of the
file type; the header bytes are opaque and reproduced verbatim.

## Use in a drop

Codec `0x27` drops are **whole-file drops** (one container per file) in
v1; they are not wrapped in the seekable container
([`48-seekable-container.md`](48-seekable-container.md), drop `flags`
bit0) — `0x27` is not a seekable codec.

## Determinism

The container is a pure function of the input bytes: same plaintext,
same container bytes for a chosen ZSTD level. The ZSTD level is not
stored and decoders do not need it. No timestamps, no dictionaries, no
cross-drop state.

## Worked example — U8

Input: header `HDR` (3 bytes) + 5 samples `[10, 12, 15, 15, 20]`, no
tail. `format = 0`, `header_len = 3`, `sample_count = 5`, `tail_len = 0`,
`plane_count = 1`.

- Sample deltas (wrapping `u8`): `[10, 2, 3, 0, 5]` →
  `0A 02 03 00 05`.
- `header_zstd` = a ZSTD frame of `48 44 52` (`HDR`); its exact bytes are
  encoder-dependent (any conformant ZSTD frame of the 3 bytes is valid).
- Plane 0 = a ZSTD frame of `0A 02 03 00 05`.
- `plaintext_len = 3 + 5 = 8`.

## Worked example — BE16

4 samples: `H = [0x12, 0x12, 0x14, 0x15]`, `L = [0x34, 0x37, 0x36, 0x39]`
(i.e. the sample values `0x1234, 0x1237, 0x1436, 0x1539`), `header_len = 0`,
`tail_len = 0`.

| Plane | Raw stream | Delta-coded (stored after ZSTD) |
|---|---|---|
| 0 — high bytes | `12 12 14 15` | `12 00 02 01` |
| 1 — packed `N_hi` | `N_hi = [3,3,3,3]` → pairs `33 33` | `33 00` |
| 2 — packed `N_lo` | `N_lo = [4,7,6,9]` → pairs `74 96` | `74 22` |

Reconstruction check — sample 1 (odd): `pair_hi = 0x33`, `pair_lo = 0x74`;
`low = ((0x33 >> 4) << 4) | (0x74 >> 4) = 0x30 | 0x07 = 0x37` ✓, high byte
`0x12` ✓. Sample 0 (even): `low = ((0x33 & 0x0F) << 4) | (0x74 & 0x0F) =
0x30 | 0x04 = 0x34` ✓.
