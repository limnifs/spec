# 51 — csv-xform container (codec `0x25`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x25`)
**Total width:** variable — `8 + len(zstd stream)` (CXF1) or `9 + len(payload stream)` (CXF2)
**Container versions:** `CXF1` (original) and `CXF2` (current writer output —
see [CXF2 container](#cxf2-container-version-2) below). Both use codec id
`0x25`; the first four bytes select the version. A reader MUST accept both.

## Purpose

`csv-xform` is a self-describing, typed **intra-file transform graph** for
delimited text with integer columns (CSV/TSV telemetry, logs, tables). It
splits the text into columns, rewrites every canonical-integer column as a
**delta + 8-lane byte-transpose** stream, keeps every other column as a
length-prefixed string stream, and compresses the assembled payload with
ZSTD. One decoder runs the container; nothing about the originating file
(name, extension, profile) is needed to decode it.

The container is the **entire body of a drop**. The drop record's
`plaintext_len` is the length of the reconstructed text.

## CXF1 container layout

| Offset | Width | Field      | Type   | Notes                                          |
|-------:|------:|------------|--------|------------------------------------------------|
| 0      | 4     | magic      | ASCII  | `0x43 0x58 0x46 0x31` (`CXF1`)                 |
| 4      | 4     | payload_len| `u32` LE | **uncompressed** payload length in bytes       |
| 8      | …     | payload_zstd| bytes  | ZSTD frame sequence decoding to `payload_len` bytes |

```text
 0                   4                   8
 +-------+-------+-------+---------------------------- ... ------+
 |  'C'  |  'X'  |  'F'  |  '1'  |  payload_len (u32le)  |  zstd(payload) |
 +-------+-------+-------+-------+-----------------------+------------+
                           4       8                                8 + n
```

The ZSTD stream is a standard frame sequence (a writer MAY emit multiple
frames for large payloads). A conformant decoder passes bytes `8..` to a
ZSTD decoder and MUST reject a result whose length is not `payload_len`.

## CXF1 payload layout (after ZSTD decompression)

| Offset | Width  | Field      | Type   | Notes                                            |
|-------:|-------:|------------|--------|--------------------------------------------------|
| 0      | 1      | flags      | `u8`   | bit0 `0x01` = CRLF line endings; bit1 `0x02` = trailing EOL present |
| 1      | 1      | delimiter  | `u8`   | `0x2C` (`,`) or `0x09` (tab)                     |
| 2      | 4      | header_len | `u32` LE | header byte length (no EOL)                    |
| 6      | header_len | header | UTF-8  | first line, without its EOL                      |
| 6+h    | 2      | col_count  | `u16` LE | `1..=256`                                      |
| 8+h    | 4      | row_count  | `u32` LE | `>= 8`                                         |
| 12+h   | col_count | col_kinds | `u8[]` | per column, in column order: `0x00` string, `0x01` integer |
| …      | …      | columns    | —      | one stream per column, in column order (below)   |

```text
 payload: +-------+-----+--------+---------+-------+--------+-----------+ ... columns ... +
          | flags | delim| hlen  | header  | ncols | nrows  | kinds[nc] |                   |
          +-------+-----+--------+---------+-------+--------+-----------+                   +
            1       1      4      hlen       2       4        nc
```

Writers MUST zero the flag bits outside bits 0–1. Readers MUST ignore
bits outside bits 0–1.

### Column stream — `col_kinds[c] = 0x01` (integer: delta + byte-transpose)

The column's `row_count` cells are canonical integers `v[0..row_count]`
(see "Canonical integer"). The stream holds the **wrapping** deltas
`d[0] = v[0]` and `d[r] = v[r] − v[r−1]` (mod 2⁶⁴), each as an `i64`
little-endian 8-byte value, stored **lane-major**:

```text
 for lane in 0..8:            // byte lane of the little-endian i64
     for r in 0..row_count:
         emit (d[r] as i64).to_le_bytes()[lane]
```

Width: `8 × row_count` bytes. Decoding reverses the transpose, then
prefix-sums the deltas with wrapping `i64` addition.

### Column stream — `col_kinds[c] = 0x00` (string)

```text
 for r in 0..row_count:
     len  u32 LE      // cell byte length (must be < 2^32)
     bytes[len]      // the cell, verbatim UTF-8
```

## Reconstruction

```text
 eol   = "\r\n" if (flags & 0x01) else "\n"
 out   = header
 for r in 0..row_count:
     out += eol
     out += join(cells[r][0..col_count], delimiter)   // integers rendered canonically
 if (flags & 0x02): out += eol
```

The reconstructed length MUST equal the drop's `plaintext_len`.

### Canonical integer

A cell is a *canonical integer* iff it parses as `i64` **and**
`parsed.to_string() == cell`. This rejects `+1`, `-0`, `007`, and
thousands separators, so rendering with plain decimal formatting is
byte-exact. A column is typed `0x01` only if **every** cell is canonical.

## Validation rules (CXF1)

A writer MUST NOT emit a container, and a reader MUST reject a payload, when:

- magic is not `CXF1`, or the container is shorter than 8 bytes;
- the ZSTD output length differs from `payload_len`;
- `col_count` is `0` or `> 256`, or `row_count` is `< 8`;
- a `col_kinds` byte is neither `0x00` nor `0x01`;
- a column stream is truncated, or bytes remain after the last column;
- (writers only) the text is not UTF-8, mixes `\n` with `\r\n`, has fewer
  than one integer column, or has a row whose cell count differs from the
  header's. **Quoted fields are not modelled**: a quoted field containing
  the delimiter changes the cell count, so such files fall back to a
  general-purpose codec.

## CXF2 container (version 2)

The current writer emits `CXF2`. It keeps the CXF1 payload header, the
reconstruction rules, the canonical-integer rule and the segmentation
rules of this document, and extends the container with a payload-codec
byte and the column kinds with compact column streams.

### Container

| Offset | Width | Field         | Type    | Notes                                                   |
|-------:|------:|---------------|---------|---------------------------------------------------------|
| 0      | 4     | magic         | ASCII   | `0x43 0x58 0x46 0x32` (`CXF2`)                          |
| 4      | 4     | payload_len   | `u32` LE| **uncompressed** payload length in bytes                |
| 8      | 1     | payload_codec | `u8`    | `0x00` raw, `0x01` LZ4 block, `0x02` ZSTD frame sequence |
| 9      | …     | payload stream| bytes   | encoded payload; decodes to `payload_len` bytes         |

`payload_codec`:

- `0x00` **raw** — the stream IS the payload; its length MUST equal `payload_len`.
- `0x01` **LZ4** — a single LZ4 block (the payload an `0x04` drop would carry)
  decoding to `payload_len` bytes.
- `0x02` **ZSTD** — a ZSTD frame sequence (as CXF1) decoding to
  `payload_len` bytes.

Any other `payload_codec` value MUST be rejected.

### Payload

Byte-identical to the CXF1 payload header: `flags`, `delimiter`,
`header_len`, `header`, `col_count`, `row_count`, `col_kinds[col_count]`,
then one column stream per column in column order.

`col_kinds[c]` is one of `0x00`–`0x08`:

| Kind | Name | Column stream layout |
|-----:|------|----------------------|
| `0x00` | string | as CXF1: `row_count × (u32 len | bytes[len])` |
| `0x01` | integer | as CXF1: wrapping `i64` deltas lane-major (8 lanes), then wrapping prefix sum |
| `0x02` | const | `u32 len | bytes[len]` — one cell repeated for every row |
| `0x03` | dict u8 | `u32 n (1..=256) | n×u32 len | dictionary bytes | row_count×u8 index` |
| `0x04` | dict u16 | `u32 n (1..=65536) | n×u32 len | dictionary bytes | row_count×u16 LE index` |
| `0x05` | fixed | `u16 width (>= 1) | row_count×width bytes` |
| `0x06` | len8 | `row_count×u8 len | concatenated bytes (Σ len)` |
| `0x07` | dict packed | `u32 n (1..=65536) | n×u32 len | dictionary bytes | u8 bits (1..=16) | ceil(row_count×bits/8) packed index bytes | 8 padding bytes` |
| `0x08` | datetime | `u32 n_days (1..=65536) | n_days×10 date bytes | u8 bits (17..=33) | ceil(row_count×bits/8) packed value bytes | 8 padding bytes` |

Dictionary entry data is the concatenation of the `n` entries in index
order (`len[i]` bytes for entry `i`); every index MUST be `< n`.

`dict packed` and `datetime` pack values **LSB-first**: bit `b` of the
stream is bit `b & 7` of byte `b >> 3`; value `r` occupies bits
`[r × bits, (r+1) × bits)`. The 8 trailing bytes are padding (writers
write zero) so a decoder may load an 8-byte word at the last bit
position.

`datetime` values are `(day_index << 17) | seconds_of_day`:
`seconds_of_day` is the low 17 bits (`0..86400`); `day_index` is the high
`bits − 17` bits (`< n_days`). Each of the `n_days` date entries is
exactly 10 ASCII bytes `YYYY-MM-DD`. The cell is rendered as 19 bytes:
`YYYY-MM-DD HH:MM:SS`, with `HH`, `MM`, `SS` zero-padded decimal from
`seconds_of_day`.

`fixed` renders row `r`'s cell as bytes `[r × width, (r+1) × width)` of
the column stream. `len8` renders row `r`'s cell from the concatenated
byte area following the `row_count` length bytes, in row order.

### Validation (CXF2)

A reader MUST reject a CXF2 payload when:

- the container is shorter than 9 bytes, or the magic is neither `CXF1`
  nor `CXF2`;
- `payload_codec` is not `0x00`, `0x01`, or `0x02`;
- `payload_codec = 0x00` and the stream length is not `payload_len`, or
  the decoded stream length is not `payload_len`;
- `col_count` is `0` or `> 256`, `row_count` is `< 8`, or any
  `col_kinds` byte is not in `0x00..=0x08`;
- a per-kind invariant is violated: `fixed` width zero; dictionary `n`
  outside `1..=256` (`0x03`) or `1..=65536` (`0x04`, `0x07`); packed
  `bits` zero or `> 16` or `n > 1 << bits`; datetime `n_days` zero or
  `> 65536`, `bits` outside `17..=33`, `n_days > 1 << (bits − 17)`,
  malformed date bytes (not `YYYY-MM-DD` digits), a decoded `day_index
  >= n_days` or `seconds_of_day >= 86400`;
- a column stream is truncated, or bytes remain after the last column.

## Use in a drop: whole-file or row-aligned segments

A file may be stored as:

- **one CXF drop** (the whole file; CXF1 or CXF2), or
- **a sequence of CXF segment drops** for large files. The writer cuts the
  text into segments targeting about 4 MiB, each ending **after a line
  terminator** (a segment never splits a row); a tail holding fewer than 8
  rows is merged into the preceding segment. Every segment repeats the
  header and is an independent container. The inode's slice map covers the
  segments' consecutive byte ranges, so the concatenation of decoded
  segments is byte-identical to the original file, and a ranged read decodes
  only the segments it intersects (bounded decode unit: one segment).

Codec `0x25` drops are never wrapped in the seekable container
([`48-seekable-container.md`](48-seekable-container.md), drop `flags` bit0):
the codec provides its own segmentation.

## Determinism

The payload is a pure function of the input text. In CXF1 the compressed
bytes are a pure function of the payload and the ZSTD level the writer
selected; the level is not stored, and decoders do not need it. In CXF2
the compressed bytes are a pure function of the payload and the
`payload_codec` the writer selected; that byte is stored in the container
and a decoder needs no other parameter.

## Worked example

Input (LF, trailing newline, 8 rows):

```text
a,b
0,5
1,7
2,11
3,6
4,6
5,20
6,21
7,19
```

Both columns are canonical integers. Deltas: `a = [0,1,1,1,1,1,1,1]`,
`b = [5,2,4,−5,0,14,1,−2]` (wrapping `i64`).

Payload (before ZSTD), 145 bytes:

| Offset | Width | Bytes                                   | Meaning                                   |
|-------:|------:|-----------------------------------------|-------------------------------------------|
| 0      | 1     | `02`                                    | flags: bit1 set (trailing EOL), LF        |
| 1      | 1     | `2C`                                    | delimiter `,`                             |
| 2      | 4     | `03 00 00 00`                           | header_len = 3                            |
| 6      | 3     | `61 2C 62`                              | header `a,b`                              |
| 9      | 2     | `02 00`                                 | col_count = 2                             |
| 11     | 4     | `08 00 00 00`                           | row_count = 8                             |
| 15     | 2     | `01 01`                                 | both columns integer                      |
| 17     | 8     | `00 01 01 01 01 01 01 01`               | column `a`, lane 0                        |
| 25     | 56    | `00 × 56`                               | column `a`, lanes 1–7 (all deltas < 2⁸)   |
| 81     | 8     | `05 02 04 FB 00 0E 01 FE`               | column `b`, lane 0                        |
| 89     | 8     | `00 00 00 FF 00 00 00 FF`               | column `b`, lane 1 (FF at deltas 3 and 7) |
| 97     | 48    | lanes 2–7, same `FF` pattern            | column `b`, lanes 2–7                     |

End of payload: offset 145 (verified byte-for-byte against the reference
encoder). Reconstruction: `a,b` + `\n` + `0,5` + `\n` + `1,7` + `\n` + …
+ `7,19` + `\n`.
