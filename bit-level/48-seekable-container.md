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

footer (v1) := per frame, in order:
                 u32 uncomp_len (LE), u32 comp_len (LE)   (8 bytes/frame)
               then fixed 10-byte tail:
                 bytes -10..-6  magic       "LMSK" = 4C 4D 53 4B
                 bytes -6..-4   version     u16 LE (= 1)
                 bytes -4..     frame_count u32 LE

footer (v2) := per frame, in order:
                 u32 uncomp_len (LE), u32 comp_len (LE),
                 [u8; 32] frame_blake3                    (40 bytes/frame)
               then fixed 10-byte tail:
                 bytes -10..-6  magic       "LMSK" = 4C 4D 53 4B
                 bytes -6..-4   version     u16 LE (= 2)
                 bytes -4..     frame_count u32 LE
```

- Frames cover consecutive, contiguous sub-ranges of the drop's
  plaintext; the concatenation of all frames' plaintexts equals the
  drop's `plaintext_len` bytes exactly.
- Writers default to 256 KiB (262 144 bytes) uncompressed frames; the
  final frame MAY be shorter. A writer MAY choose another frame size:
  every frame's uncompressed and compressed length is in the footer,
  so the wire does not fix the size. Readers MUST derive frame
  boundaries solely from the footer lengths and MUST NOT assume
  256 KiB. Writers MUST NOT emit zero-length frames in a multi-frame
  container.
- `frame_count` and `version` live in the fixed 10-byte tail so the
  footer parses back-to-front: read the last 10 bytes, learn
  `(version, frame_count)`, then read `entry_width × frame_count`
  table bytes immediately before the tail (`entry_width = 8` for v1,
  `40` for v2). The frames occupy everything before the table.
- In **v2**, `frame_blake3` is `BLAKE3(frame_plaintext)` — the
  cryptographic commitment to that individual frame. Readers
  decoding a v2 frame (full decode, ranged decode, or sub-drop
  PoR-lite spot-check audit) MUST verify `BLAKE3(decoded_frame) ==
  frame_blake3` and return `Corrupt` on mismatch, enabling sub-drop
  integrity verification on a single ranged GET without downloading
  the rest of the drop.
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
  container costs at most one frame decode (256 KiB at the writer
  default frame size).
- A container whose trailing magic is not `LMSK`, whose version is
  unknown, or whose frame table is inconsistent with the container
  length is `Corrupt` (fail closed).

## Writer contract

- Writers SHOULD emit the container for drops whose plaintext
  exceeds 1 MiB (1 048 576 bytes) and whose codec is in the general
  set. The knob is advisory: readers handle both container and
  monolithic windows for any drop.
- Writers SHOULD emit **LMSK v1** by default — v1 is readable by every
  reader. **LMSK v2** (per-frame BLAKE3 commitments) is opt-in for
  callers that need frame-auditable drops (e.g. vault snapshots);
  readers that do not know v2 fail such a drop read
  (limnifs/limnifs#457).
- `dict_id` MUST be 0xFF on a SEEKABLE drop (not combinable with
  trained dictionaries).

## Design decision (alpha)

LimniFS is alpha software: there is exactly one slab format and one
drop-record layout (50 bytes, `flags` included) — no version
history is carried for the pre-container layout. The container is
part of the format from its introduction; images written before it
are not readable by conformant readers.
