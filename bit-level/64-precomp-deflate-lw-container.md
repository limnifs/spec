# 64 — precomp-deflate-lw container (codec `0x3A`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x3A`)
**Decoded payload:** the drop's plaintext, byte-exact
**Total width:** variable — `9 + len(brotli-lw stream)` (mode 0) or
`33 + head_comp_len + raw_comp_len + meta_comp_len` (mode 1)
**Container versions:** `PDL1` (first four bytes select the container).

## Purpose

`precomp-deflate-lw` is an archive-frame codec: a `precomp-deflate`
(`0x36`, [61](61-precomp-deflate-container.md)) stream transform over a
Brotli large-window stream (`brotli-lw`, `0x38`), with a raw
`brotli-lw` fallback for frames that carry no transformable DEFLATE
stream.

`max-ratio`'s group winner on source trees that embed ZIP/whl, GZIP or
PNG payloads is `precomp-deflate` (`0x36`): the containers hold RFC 1951
DEFLATE streams that are opaque to the ratio codecs, and decoding them
to their raw payload exposes compressible bytes. `0x36`'s inner XZ
stream is both slow to decode and (on the transformed payload) slightly
larger than `brotli-lw`. This codec keeps the transform and the
byte-exact rebuild but compresses the transform's three payload regions
as separate `brotli-lw` (`0x38`) streams. A frame with no accepted
DEFLATE stream — or whose transformed encoding does not beat plain
`brotli-lw` — is stored as a raw `brotli-lw` stream (mode 0).

The transform is lossless: decode reconstructs each DEFLATE stream
bit-exactly and re-inserts it into the skeleton, so the output is the
exact input block and `BLAKE3(plaintext)` is unchanged. The codec is
emitted only by the opt-in `archive` / `max-ratio-blocks` profile's
text-class frames (as per-frame `brotli-lw`-style frames inside the
group's LMSK container, [48](48-seekable-container.md)); readers that do
not know `0x3A` reject such drops as an unsupported codec.

## Container `PDL1`

| Offset | Width | Field            | Type     | Notes                                                        |
|-------:|------:|------------------|----------|--------------------------------------------------------------|
| 0      | 4     | magic            | ASCII    | `0x50 0x44 0x4c 0x31` (`PDL1`)                                |
| 4      | 1     | mode             | `u8`     | `0` = raw `brotli-lw`; `1` = DEFLATE-stream transform         |
| 5      | 4     | plaintext_len    | `u32` LE | byte length of the reconstructed plaintext                    |
| 9      | …     | mode 0: `brotli-lw` stream; mode 1: transformed header + three `brotli-lw` streams (below) | | |

```text
mode 0:
 0        4    5         9
 +--------+----+---------+--------------------------------------- ... ---+
 | 'PDL1' | 00 | plain_l |  brotli-lw stream (plaintext)               |
 +--------+----+---------+--------------------------------------- ... ---+

mode 1:
 0        4    5         9         13        17        21        25        29        33
 +--------+----+---------+---------+---------+---------+---------+---------+---------+--- ...
 | 'PDL1' | 01 | plain_l | head_l  | raw_l   | meta_l  | head_c  | raw_c   | meta_c  | streams
 +--------+----+---------+---------+---------+---------+---------+---------+---------+--- ...
```

`plaintext_len` MUST equal the drop record's `plaintext_len` (or, in an
LMSK container, the frame's declared uncompressed length). `mode` MUST
be `0` or `1`; any other value is invalid. There is no version byte and
no checksum beyond the per-stream `brotli-lw` integrity and the drop /
frame commitment.

### Mode 0 — raw `brotli-lw`

Bytes `9..end` are one `brotli-lw` (`0x38`) stream that MUST decode to
exactly `plaintext_len` bytes. The stream length is implied by the
container length (no length field).

### Mode 1 — DEFLATE-stream transform

| Offset | Width | Field         | Type     | Notes                                              |
|-------:|------:|---------------|----------|----------------------------------------------------|
| 9      | 4     | head_len      | `u32` LE | uncompressed bytes of the `head` region            |
| 13     | 4     | raw_len       | `u32` LE | uncompressed bytes of the `raw` pool               |
| 17     | 4     | meta_len      | `u32` LE | uncompressed bytes of the `meta` pool              |
| 21     | 4     | head_comp_len | `u32` LE | compressed bytes of the `head` stream              |
| 25     | 4     | raw_comp_len  | `u32` LE | compressed bytes of the `raw` stream               |
| 29     | 4     | meta_comp_len | `u32` LE | compressed bytes of the `meta` stream              |
| 33     | …     | head stream   | bytes    | `brotli-lw` stream decoding to `head_len` bytes    |
| …      | …     | raw stream    | bytes    | `brotli-lw` stream decoding to `raw_len` bytes     |
| …      | …     | meta stream   | bytes    | `brotli-lw` stream decoding to `meta_len` bytes    |

The three streams follow the 33-byte header consecutively in the order
`head`, `raw`, `meta`; their lengths are `head_comp_len`,
`raw_comp_len`, `meta_comp_len`. They MUST exactly fill the rest of the
container: `33 + head_comp_len + raw_comp_len + meta_comp_len` MUST
equal the container length (no trailing bytes).

- An empty region (`*_len == 0`) has **no** stream bytes: its
  `*_comp_len` MUST be `0`. A non-empty region (`*_len > 0`) MUST have
  `*_comp_len > 0`.
- Each `*_len > 0` stream is a `brotli-lw` (`0x38`) stream that MUST
  decode to exactly `*_len` bytes.
- `payload_len = head_len + raw_len + meta_len` (checked for overflow)
  MUST be at most
  `min(8 × plaintext_len + 1,048,576, 268,435,456)` (8× the plaintext
  + 1 MiB, capped at 256 MiB). A reader MUST reject a larger declared
  payload before decompressing any region.

### Reassembling the `PCD2` payload

The three decoded regions are the `PCD2` transformed payload of
[`0x36`](61-precomp-deflate-container.md) split at its region
boundaries:

```text
head || raw || meta  =  [ stream table ][ skeleton ][ raw pool ][ meta pool ]
```

- `head` = stream table (`PCD2` layout, every stream carries its
  `meta_mode` byte) followed by the skeleton bytes;
- `raw` = the raw pool (decoded DEFLATE payload bytes);
- `meta` = the meta pool (per-stream metadata blobs).

The reader MUST parse the stream table from the start of `head` and
validate it with the `PCD2` rules of
[61](61-precomp-deflate-container.md): `n_slices` in `1..=head_len`,
each `slice_len > 0`, `slice_offset + slice_len <= plaintext_len`,
slices ascending and non-overlapping, `meta_mode` in `{0, 1, 2}`, and
the remaining bytes of `head` after the table MUST equal
`skeleton_len = plaintext_len − Σ slice_len` (checked subtraction).
`raw.len()` MUST equal `Σ raw_len` and `meta.len()` MUST equal
`Σ meta_len` of the table. Slices across streams MUST be ordered and
MUST NOT interleave; reconstruction of each DEFLATE stream and the
skeleton copy follow
[61](61-precomp-deflate-container.md) (`meta_mode` 0 exact token
metadata, 1 zlib parse-predictor deviations, 2 byte-exact zlib
re-encoder configuration). The reconstructed output MUST equal
`plaintext_len` bytes.

## Encoder rules (determinism)

For the same input bytes and codec tunables (`quality`, clamped
`0..=11`, selects the `brotli-lw` quality; the `brotli-lw` window is its
default WBITS 26) the encoder MUST produce the same container bytes.

1. Scan the plaintext with the `0x36` scanner (ZIP local file entries
   with method 8, GZIP members including their CRC-32/ISIZE check, and
   PNG `IDAT` zlib streams). The scanner's anti-bomb budget allows at
   most `8 × plaintext_len + 1,048,576` decoded raw bytes across
   accepted streams.
2. If at least one stream is accepted and the transformed payload
   (`table + skeleton + raw pool + meta pool`) is within the mode-1
   payload bound, build the mode-1 container: append the stream table
   and skeleton as `head`, the raw pool as `raw`, the meta pool as
   `meta`, compress each non-empty region with `brotli-lw`, and encode
   the six `u32` LE lengths in the header order above.
3. Also build the mode-0 container (`brotli-lw` of the plaintext).
   Emit mode 1 only when the mode-1 container is strictly shorter than
   the mode-0 container; on a tie (or whenever step 2 does not apply)
   emit mode 0.

Mode 1's transformed payload layout is byte-for-byte the same `PCD2`
payload `0x36` builds (`PCD2` magic/mode/header are *not* included; the
`PDL1` header replaces them), except that the payload bound is wider
(`8× + 1 MiB`, capped at 256 MiB) than `0x36`'s `4× + 1 MiB`: a 4 MiB
frame can carry a high-expansion DEFLATE stream (e.g. a 332 KB PNG
decoding to a 21 MB raster produces a 24.8 MiB payload, 5.9× the
frame). The encoder's scanner budget (`8× + 1 MiB`) bounds the decoded
raw pool independently.

`0x3A` has no prefix-dictionary path (dictionary section version 3
applies only to the XZ-layer codecs listed in
[`registries/11-codec.md`](../registries/11-codec.md)).

## Validation summary

A reader MUST reject as corrupt:

- container shorter than 9 bytes, or magic not `PDL1`;
- `mode` not `0` or `1`;
- `plaintext_len` different from the expected drop/frame plaintext
  length;
- mode 0: a `brotli-lw` stream that fails or decodes to the wrong
  length;
- mode 1: container shorter than 33 bytes; declared `payload_len`
  overflow or above
  `min(8 × plaintext_len + 1,048,576, 268,435,456)`; an empty region
  with non-zero compressed length or a non-empty region with zero
  compressed length; the three streams not exactly filling the
  container; a stream failing to decode or decoding to the wrong
  region length; any `PCD2` table / skeleton / pool / rebuild violation
  from [61](61-precomp-deflate-container.md).

## Worked examples

### Mode 0 — plaintext `hello world\n` (12 bytes)

`compress(0x3A, "hello world\n")` with default tunables:

```text
50 44 4c 31 00 0c 00 00 00 11 1a 16 00 02 68 65 6c 6c 6f 20 77 6f 72 6c 64 0a 03
```

| Bytes | Field |
|---|---|
| `50 44 4c 31` | magic `PDL1` |
| `00` | mode 0 (raw `brotli-lw`) |
| `0c 00 00 00` | `plaintext_len` = 12 |
| `11 1a 16 00 02 68 65 6c 6c 6f 20 77 6f 72 6c 64 0a 03` | `brotli-lw` stream (18 bytes), decoding to `hello world\n` |

### Mode 1 — 40 KiB repeated text with an embedded GZIP member

`compress(0x3A, frame)` with default tunables, where `frame` is 125,213
bytes: 40 KiB of source-like text, a GZIP member whose decoded payload
is 163,840 bytes (a 40 KiB block repeated four times), then the same
40 KiB text. The encoder accepts the GZIP stream and picks mode 1
(container 27,890 bytes < raw mode):

```text
50 44 4c 31 01 1d e9 01 00 23 40 01 00 00 80 02 00 67 61 00 00 02 2d 00 00 61 2d 00 00 6e 12 00 00
```

| Bytes | Field | Value |
|---|---|---|
| `50 44 4c 31` | magic `PDL1` | |
| `01` | mode 1 (transformed) | |
| `1d e9 01 00` | `plaintext_len` | 125,213 |
| `23 40 01 00` | `head_len` | 81,955 (stream table + skeleton) |
| `00 80 02 00` | `raw_len` | 163,840 (decoded GZIP payload pool) |
| `67 61 00 00` | `meta_len` | 24,935 |
| `02 2d 00 00` | `head_comp_len` | 11,522 |
| `61 2d 00 00` | `raw_comp_len` | 11,617 |
| `6e 12 00 00` | `meta_comp_len` | 4,718 |

The remaining `11,522 + 11,617 + 4,718 = 27,857` bytes are the three
`brotli-lw` streams (`head`, `raw`, `meta`); `33 + 27,857 = 27,890`
equals the container length.
