# 53 — pcm-xform container (codec `0x28`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x28`)
**Total width:** variable — `20 + prefix_len + tail_len + len(xz stream)`

## Purpose

`pcm-xform` is a self-describing **intra-file sample-delta transform**
for PCM audio containers (WAV/AIFF). Smooth, periodic waveforms defeat
LZ match finders: the repeated period is thousands of bytes long —
longer than LZMA's maximum match (273 bytes) — so every period costs a
long-distance match. A fixed-order per-channel sample delta removes the
waveform's smooth component so the residual stream compresses to its
true structure (440 Hz sine, 16-bit LE mono: raw xz 0.033% → 2nd-order
delta + xz 0.022%).

The container carries the WAV/AIFF **prefix** (header and any leading
chunks) and any **tail** bytes after the PCM payload verbatim, so
decompression reproduces the exact input file (drop identity is BLAKE3
of the whole file). The container is the **entire body of a drop**;
the drop record's `plaintext_len` is the length of the reconstructed
file.

## Byte-offset table — container

| Offset | Width | Field        | Type    | Notes                                                     |
|-------:|------:|--------------|---------|-----------------------------------------------------------|
| 0      | 4     | magic        | ASCII   | `0x50 0x58 0x46 0x31` (`PXF1`)                            |
| 4      | 1     | sample_bytes | `u8`    | sample width in bytes, `1..=4`                            |
| 5      | 1     | channels     | `u8`    | channels per frame, `1..=8`                               |
| 6      | 1     | endian       | `u8`    | `0x00` = little-endian samples, `0x01` = big-endian       |
| 7      | 1     | delta_order  | `u8`    | `1` or `2` (first- or second-order sample delta)          |
| 8      | 4     | prefix_len   | `u32` LE | byte length of `prefix`                                   |
| 12     | 4     | tail_len     | `u32` LE | byte length of `tail`                                     |
| 16     | 4     | pcm_len      | `u32` LE | byte length of the **reconstructed** PCM payload          |
| 20     | prefix_len | prefix  | bytes   | verbatim container bytes before the PCM payload           |
| 20+pr  | tail_len | tail      | bytes   | verbatim container bytes after the PCM payload            |
| 20+pr+t| …     | pcm_xz       | bytes   | XZ stream decoding to exactly `pcm_len` delta bytes       |

```text
 0        4    5    6      7      8          12         16
 +--------+----+----+------+------+----------+----------+----------+
 | 'PXF1' | sb | ch | end  | ord  | prefix_l | tail_len | pcm_len  |
 +--------+----+----+------+------+----------+----------+----------+
  20           20+pr        20+pr+t
  +------------+-----------+------------------------ ... -----+
  |  prefix    |   tail    |  xz stream (delta-coded PCM)     |
  +------------+-----------+------------------------ ... -----+
```

`prefix` and `tail` are opaque to the decoder and MUST be reproduced
verbatim. The writer derives them from the container structure (for WAV:
the `RIFF` header and all chunks before `data`; for AIFF: `FORM`/`COMM`
and the `SSND` offset before the samples); a conformant decoder needs no
knowledge of the file type. The XZ stream is a standard XZ container
(a writer MAY emit multiple blocks); a decoder MUST reject a result
whose length is not `pcm_len`.

## Delta transform

Samples are interleaved frames of `channels` samples, each
`sample_bytes` bytes in the container's `endian`, and `pcm_len` MUST be
a whole number of frames (`pcm_len % (sample_bytes × channels) == 0`).

For channel `c`, let `s[i]` be the sample of the `i`-th frame
(interpreted as an unsigned integer of `8 × sample_bytes` bits) and
`d[i]` its stored delta. All arithmetic is wrapping modulo
`2^(8 × sample_bytes)`; the history is zero-seeded (`s[-1] = s[-2] = 0`).

- `delta_order = 1`: `d[i] = s[i] − s[i−1]`
  (decode: `s[i] = d[i] + s[i−1]`)
- `delta_order = 2`: `d[i] = s[i] − 2·s[i−1] + s[i−2]`
  (decode: `s[i] = d[i] + 2·s[i−1] − s[i−2]`)

The delta stream keeps the original byte order and length: `d[i]` is
written in the same `sample_bytes`/`endian` as the sample, and the
stream of all frames (channel-interleaved, in file order) is what the
XZ stream encodes. The current writer always emits `delta_order = 2`.

## Reconstruction

1. Read the 20-byte header; validate it (below).
2. Take `prefix = bytes[20 .. 20+prefix_len]`, `tail = bytes[20+prefix_len
   .. 20+prefix_len+tail_len]`, and the rest as the XZ stream.
3. XZ-decompress the stream to exactly `pcm_len` delta bytes.
4. Inverse-transform per channel (order 1 or 2) to get the PCM payload.
5. Output `prefix ‖ pcm ‖ tail`. The result MUST have length
   `plaintext_len` (`prefix_len + pcm_len + tail_len`).

## Validation rules

A writer MUST NOT emit a container, and a reader MUST reject a payload, when:

- the magic is not `PXF1`, or the container is shorter than 20 bytes;
- `sample_bytes` is outside `1..=4`, or `channels` is outside `1..=8`;
- `endian` is not `0x00` or `0x01`;
- `delta_order` is not `1` or `2`;
- `prefix_len + pcm_len + tail_len` differs from the drop's
  `plaintext_len` (overflow-checked);
- `pcm_len` is not a multiple of `sample_bytes × channels`;
- the container is shorter than `20 + prefix_len + tail_len`;
- the XZ stream decodes to a length other than `pcm_len`;
- bytes remain after the XZ stream.

## Use in a drop

Codec `0x28` drops are **whole-file drops** (one container per file) in
v1; they are not wrapped in the seekable container
([`48-seekable-container.md`](48-seekable-container.md), drop `flags`
bit0) — `0x28` is not a seekable codec.

## Determinism

The container is a pure function of the input bytes and the XZ level:
same plaintext ⇒ same container bytes for a chosen level. The level is
not stored and decoders do not need it. No timestamps, no dictionaries,
no cross-drop state.

## Worked example — 16-bit LE mono

Input: prefix `HDR` (3 bytes), 4 mono 16-bit little-endian samples
`[1000, 1100, 1200, 1300]` (`0x03E8 0x044C 0x04B0 0x0514`), tail `ZZ`
(2 bytes). `sample_bytes = 2`, `channels = 1`, `endian = 0`,
`delta_order = 2`, `prefix_len = 3`, `tail_len = 2`, `pcm_len = 8`,
`plaintext_len = 13`.

Second-order deltas (mod 2¹⁶):

| `i` | `s[i]` | `d[i] = s[i] − 2·s[i−1] + s[i−2]` | LE bytes |
|---:|---:|---:|---|
| 0 | 1000 (`0x03E8`) | 1000 = `0x03E8` | `E8 03` |
| 1 | 1100 (`0x044C`) | −900 mod 65536 = `0xFC7C` | `7C FC` |
| 2 | 1200 (`0x04B0`) | 0 | `00 00` |
| 3 | 1300 (`0x0514`) | 0 | `00 00` |

Delta stream: `E8 03 7C FC 00 00 00 00`.
`pcm_xz` = an XZ stream of those 8 bytes (its exact bytes are
encoder-dependent; any conformant XZ stream of the 8 bytes is valid).

Header bytes: `50 58 46 31 | 02 01 00 02 | 03 00 00 00 | 02 00 00 00 |
08 00 00 00`, then `48 44 52` (`HDR`), `5A 5A` (`ZZ`), then `pcm_xz`.

Reconstruction check: `s[0] = 0x03E8`; `s[1] = 0xFC7C + 2·0x03E8 =
0x044C` ✓; `s[2] = 0 + 2·0x044C − 0x03E8 = 0x04B0` ✓;
`s[3] = 0 + 2·0x04B0 − 0x044C = 0x0514` ✓.
