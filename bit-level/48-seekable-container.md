# 48 — Seekable drop container (bit-level)

- **Source:** [§3.4 Solid windows](../wire-format/21-drop-store.md);
  referenced by the `flags` byte of
  [31-drop-record.md](31-drop-record.md).
- **Total width:** variable — the container occupies exactly the
  drop's `len_in_window` bytes within the solid window.
- **Design prior art:** the zstd Seekable Format (independent frames
  + trailing index) and Fuchsia BlobFS seek-table reads.

## Purpose

A drop's plaintext is the unit of decode cost behind every random
access. A single monolithic codec stream forces a reader that wants
8 KiB at offset 14 MiB to decode all 19.5 MiB (measured ≈ 48 GiB of
wasted decode for one mounted file; limnifs#192). The container
bounds that cost by construction: frames are independently
decodable, and a footer indexes them so a reader decompresses only
the frames covering the requested window.

The container is codec-agnostic: any codec whose encoder can emit a
standalone stream for an arbitrary sub-range can frame its output
(this is the "general codecs" set: lz4, zstd, xz, brotli, deflate,
snappy, bzip2, ppmd, ...). Whole-stream codecs (flac, ricepp) and
trained-dictionary drops do not use the container.

## Layout

```text
container := frame* footer
frame      := one independently-decodable codec stream covering one
              contiguous plaintext sub-range
footer     := per frame, in order: u32 uncomp_len (LE), u32 comp_len (LE)
              then a fixed 10-byte tail:
                bytes -10..-6  magic      "LMSK" = 4C 4D 53 4B
                bytes -6..-4   version    u16 LE, currently 1
                bytes -4..     frame_count u32 LE
```

- Frames cover consecutive, contiguous sub-ranges of the drop's
  plaintext; the concatenation of all frames' plaintexts equals the
  drop's `plaintext_len` bytes exactly.
- The target uncompressed frame size is 256 KiB (262 144 bytes);
  the final frame MAY be shorter. Writers MUST NOT emit
  zero-length frames in a multi-frame container.
- `frame_count` lives in the fixed tail so the footer parses
  back-to-front: read the last 10 bytes, learn the count, then read
  `8 × frame_count` table bytes immediately before the tail. The
  frames occupy everything before the table.
- The footer's compressed lengths MUST sum to the container length
  minus the footer length; otherwise the container is `Corrupt`.

## Reader contract

- **Full decode** (extract path): parse the footer, decompress each
  frame, concatenate. Equivalent to the monolithic path; the drop's
  `DropId = BLAKE3(plaintext)` still commits to the full plaintext,
  so identity, dedup, and Merkle verification are unchanged.
- **Ranged decode**: locate the frames covering `[off, off+len)` by
  cumulative uncomp offsets (binary search), decompress only those,
  and slice edge frames. An 8 KiB window anywhere in a 19.5 MiB
  container costs at most one 256 KiB frame decode.
- A container whose trailing magic is not `LMSK`, whose version is
  unknown, or whose frame table is inconsistent with the container
  length is `Corrupt` (fail closed).

## Writer contract

- Writers SHOULD emit the container for drops whose plaintext
  exceeds 1 MiB (1 048 576 bytes) and whose codec is in the general
  set. The knob is advisory: readers handle both container and
  monolithic windows for any drop.
- `dict_id` MUST be 0xFF on a SEEKABLE drop (not combinable with
  trained dictionaries).

## Design decision (alpha)

LimniFS is alpha software: there is exactly one slab format and one
drop-record layout (50 bytes, `flags` included) — no version
history is carried for the pre-container layout. The container is
part of the format from its introduction; images written before it
are not readable by conformant readers.
