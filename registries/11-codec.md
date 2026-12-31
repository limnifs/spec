### 11. Codec registry

Initial contents:

| ID | Codec | Status | Reference |
|---|---|---|---|
| `0x00` | store | standard (mandatory) | identity; no transform |
| `0x01` | lz4 | standard (mandatory) | LZ4 spec |
| `0x02` | zstd | standard | RFC 8478 |
| `0x03` | lzma | experimental | LZMA spec |
| `0x04` | brotli | experimental | RFC 7932 |
| `0x05` | deflate | standard | RFC 1951 |
| `0x06` | snappy | standard | Snappy framing |
| `0x07` | flac | experimental | FLAC lossless audio |
| `0x08` | ricepp | experimental | Golomb-Rice lossless |
| `0x09` | fsst-brotli | experimental | FSST symbol table + Brotli |
| `0x0A` | blosc2-shuffle-lz4 | experimental | byte-shuffle + LZ4 |
| `0x0B`–`0x14` | zpaq / ppmd / glza / shuffle-zstd / bitshuffle-lz4 / bzip2 / deflate64 / ppmd8 / lz4-hc / libdeflate | experimental | extended tournament codecs |
| `0x20`–`0x24` | bcj-x86 / bcj-arm64 (+ lz4/zstd) | experimental | executable branch-call-jump filters |
| `0x2A`–`0x31` | bcj-arm / bcj-arm-thumb / bcj-powerpc / bcj-sparc (+ lz4/zstd) | experimental | executable branch-call-jump filters — same `[filtered_len: u32 LE][inner]` composite layout as `0x20`–`0x24` (limnifs/limnifs#558) |
| `0x25` | csv-xform | experimental | self-describing CSV columnar transform graph — containers `CXF1` (integer delta + byte-transpose + ZSTD) and `CXF2` (compact column kinds; raw/LZ4/ZSTD payload codec) — bit-level layout: [`bit-level/51-csv-xform-container.md`](../bit-level/51-csv-xform-container.md) |
| `0x27` | num-xform | experimental | self-describing numeric-array byte/nibble-plane transform (FITS) — bit-level layout: [`bit-level/52-num-xform-container.md`](../bit-level/52-num-xform-container.md) |
| `0x28` | pcm-xform | experimental | self-describing PCM-audio sample-delta transform (WAV/AIFF) — bit-level layout: [`bit-level/53-pcm-xform-container.md`](../bit-level/53-pcm-xform-container.md) |
| `0x29` | metadata-xform | experimental | self-describing metadata-blob columnar transform (metadata reference payload) — bit-level layout: [`bit-level/54-metadata-xform-container.md`](../bit-level/54-metadata-xform-container.md) |
| `0x32` | text-xform | experimental | self-describing word-replacing text transform over an XZ stream (`TXF1`: frequent words as two-byte codes ahead of xz, raw-stream fallback) — bit-level layout: [`bit-level/57-text-xform-container.md`](../bit-level/57-text-xform-container.md) (limnifs/limnifs#568) |
| `0x33` | shuffle+xz | experimental | byte-shuffle ahead of the profile's tuned XZ stream (weight class) — same `[filtered_len: u32 LE][inner]` composite layout and self-describing `[tag][item_size]` shuffle prefix as `0x0E` (`shuffle+zstd`), with XZ as the inner codec running over the byte-shuffle filtered stream; the canonical `item_size` is selected per plaintext via the procedure in [`bit-level/59-cross-group-prefix.md`](../bit-level/59-cross-group-prefix.md) (`shuffle_xz::choose_item_size`, limnifs/limnifs#634): 4, or 8 for 8-byte element data; 2 is never emitted |
| `0x34` | xml-xform | experimental | self-describing word + XML markup-token transform over an XZ stream (`XMF1`: frequent words as two-byte codes (`text-xform`'s word dictionary and codes) and frequent `<...>` tag tokens as three-byte codes in a separate dictionary; word-only and raw-stream fallbacks) — bit-level layout: [`bit-level/58-xml-xform-container.md`](../bit-level/58-xml-xform-container.md) (limnifs/limnifs#568) |
| `0x36` | precomp-deflate | experimental | container-aware DEFLATE stream recompressor (`PCD1` exact metadata; `PCD2` `meta_mode` 0 = exact tokens, 1 = zlib parse-predictor deviations, 2 = byte-exact zlib re-encoder config byte, limnifs/limnifs#657) — bit-level layout: [`bit-level/61-precomp-deflate-container.md`](../bit-level/61-precomp-deflate-container.md) |
| `0x35` | ml-xform | experimental | self-describing ML model-container canonicalization transform (`MLF1`: canonical tensor stream sorted by `(name, shape, dtype)` plus a literal/tensor segment reconstruction section; raw-stream fallback) — bit-level layout: [`bit-level/60-ml-xform-container.md`](../bit-level/60-ml-xform-container.md) (limnifs/limnifs#560) |
| `0x36` | precomp-deflate | experimental | container-aware DEFLATE-stream recompressor (`PCD1`/`PCD2`: stream table, skeleton, raw pool and meta pool over an XZ stream; per-stream exact token metadata (`meta_mode` 0) or zlib parse-predictor deviations with `predictor_id` 1–15 (`meta_mode` 1); byte-exact stream rebuild) — bit-level layout: [`bit-level/61-precomp-deflate-container.md`](../bit-level/61-precomp-deflate-container.md) (limnifs/limnifs#562, #614, #635) |
| `0x37` | precomp-jpeg | experimental | lossless JPEG recompression (`PCJ1` legacy zigzag-varint coefficient planes, `PCJ2` baseline context-modelled arithmetic stream, `PCJ3` additive progressive SOF2 container; skeleton + per-candidate slices; byte-exact entropy-scan rebuild) — bit-level layout: [`bit-level/62-precomp-jpeg-container.md`](../bit-level/62-precomp-jpeg-container.md) (limnifs/limnifs#562, #615, #636) |
| `0x38` | brotli-lw | experimental | single standard Brotli stream using the RFC 7932 large-window extension (`WBITS` 25–30: 14-bit frame header and large-window distance alphabet; default encoder WBITS 26 = 64 MiB, quality 11; no container). Decodable by large-window-aware Brotli decoders (`brotli -d --large_window=26`); old readers report an unsupported codec (limnifs/limnifs#640) |
| `0x39` | ml-tensor-delta | experimental | base-referenced tensor delta (`MTD1`: mode 0 per-tensor XOR / float-convert / quantization-aware residual against a base drop named by its 32-byte `DropId`; mode 1 byte-XOR; byte-exact rebuild; base resolved through the reader's store and overlay/base chain with a `BLAKE3(base) == base_drop_id` check) — bit-level layout: [`bit-level/63-ml-tensor-delta-container.md`](../bit-level/63-ml-tensor-delta-container.md) (limnifs/limnifs#656) |
| `0x3A` | precomp-deflate-lw | experimental | precomp deflate-stream transform over a Brotli large-window stream (`PDL1`: mode 0 raw `brotli-lw` stream; mode 1 the `0x36` `PCD2` payload split into head (stream table + skeleton), raw decoded pool and metadata pool, each compressed as a separate `brotli-lw` (0x38) stream; best-of raw mode; byte-exact DEFLATE rebuild; payload bound 8× plaintext + 1 MiB, capped 256 MiB; archive frame codec) — bit-level layout: [`bit-level/64-precomp-deflate-lw-container.md`](../bit-level/64-precomp-deflate-lw-container.md) (limnifs/limnifs#658) |

`0x00` (store) and `0x01` (lz4) are mandatory for v0.1 conformance. The
writer pipeline may use any registered codec; readers MUST support all
mandatory codecs and MAY support experimental ones.

Codec determinism requirement: same input bytes + same codec id + same
level parameter ⇒ same output bytes. The conformance harness verifies
this for every registered codec. Codecs that fail this test are
rejected from the registry.

## Prefix dictionaries

Codecs with an inner XZ stream — `0x03` (lzma), `0x32` (text-xform),
`0x33` (shuffle+xz) and `0x34` (xml-xform) — accept a warm-start preset
dictionary through dictionary section version 3
([`bit-level/59-cross-group-prefix.md`](../bit-level/59-cross-group-prefix.md)). A
drop with such a `dict_id` decodes only with the prefix derived from the
named source drop; all other codecs have no prefix path.
