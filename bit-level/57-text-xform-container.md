# 57 — text-xform container (codec `0x32`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x32`)
**Decoded payload:** the drop's plaintext, byte-exact
**Total width:** `13 + len(xz stream)`

## Purpose

A generic LZ encoder spends its matches on bytes: a common word
(`function`, `return`, ` the `) is matched, or its characters are coded
one literal at a time. `text-xform` is a self-describing, **lossless**
word-replacing transform (the XWRT idea) that runs ahead of the
profile's XZ stream: the block's frequent words become two-byte codes,
the dictionary is emitted at the head of the payload, and XZ compresses
the result. Decompression reconstructs the **exact** plaintext bytes, so
drop identity (`BLAKE3(plaintext)`) is unchanged.

Whether the word form pays is content-dependent — source code and
Wikipedia-style XML gain, prose word lists and binary payloads lose —
so a writer MUST be able to fall back to the raw stream (`mode 1`): the
container carries whichever of the word payload or the plaintext
compresses smaller.

## Container

| Offset | Width | Field          | Type     | Notes                                             |
|-------:|------:|----------------|----------|----------------------------------------------------|
| 0      | 4     | magic          | ASCII    | `0x54 0x58 0x46 0x31` (`TXF1`)                     |
| 4      | 1     | mode           | `u8`     | `0` = word-replaced payload, `1` = raw payload     |
| 5      | 4     | plaintext_len  | `u32` LE | byte length of the reconstructed plaintext         |
| 9      | 4     | payload_len    | `u32` LE | byte length of the transformed payload             |
| 13     | …     | payload_xz     | bytes    | XZ stream decoding to exactly `payload_len` bytes  |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'TXF1' | md | plain_l | pay_l   |  xz stream (payload)             |
 +--------+----+---------+---------+------------------------ ... -----+
```

`plaintext_len` MUST equal the drop record's `plaintext_len`.
`payload_len` is bounded: a reader MUST reject `payload_len` above
`2 × plaintext_len + 16384 × 66 + 4096` before decoding the XZ stream.

### mode 1 — raw payload

The XZ plaintext is the original plaintext, byte for byte.
`payload_len` MUST equal `plaintext_len`.

### mode 0 — word-replaced payload

The XZ plaintext is the dictionary followed by the token stream.

#### Dictionary

| Width | Field | Notes |
|---:|---|---|
| `u32` LE | `word_count` | MUST be `<= 16384` |
| repeated `word_count` times | `u16` LE `len`, `len` bytes | `len` in `2..=64`; bytes are ASCII word bytes `[A-Za-z0-9_]`; id = position (0-based) |

#### Token stream

The stream is a sequence of tokens decoded in order until the payload
ends:

| First byte | Width | Meaning |
|---|---:|---|
| `0x00..=0x7E` | 1 | literal byte |
| `0x7F` `0x7F` | 2 | literal byte `0x7F` |
| `0x7F` `b`, `b >= 0x80` | 2 | literal byte `b` |
| `0x80..=0xBF` `lo` | 2 | word id `(b - 0x80) × 256 + lo` |
| `0xC0..=0xFF` `lo` | 2 | `0x20` (`" "`) followed by word id `(b - 0xC0) × 256 + lo` |

Any `0x7F` followed by a byte below `0x7F` is invalid. A word id that
does not name a dictionary entry is invalid. The decoded output MUST be
exactly `plaintext_len` bytes; a reader MUST stop with an error as soon
as the output would exceed it.

The encoder emits the space-swallowing form (`0xC0..=0xFF`) only when
the byte it just emitted was a literal `0x20`, and retracts that space
before the two code bytes.

## Writer rules (informative)

- A word is a maximal run of `[A-Za-z0-9_]` bytes, length `2..=64`.
- Candidates are words seen at least twice whose estimated saving
  `count × (len − 2)` exceeds their dictionary entry (`len + 2` bytes);
  at most 16,384 are kept (most frequent first, ties broken
  lexicographically), then emitted in lexicographic id order.
- The writer compresses both the word payload and the plaintext with
  the profile's XZ tunables and keeps the smaller stream; ties take
  `mode 1`.
- Choosing word mode is optional for a writer: a `text-xform` drop in
  `mode 1` is valid for any input.

## Validation rules

1. `magic` MUST be `TXF1` and the payload at least 13 bytes long.
2. `mode` MUST be 0 or 1.
3. `plaintext_len` MUST equal the drop record's `plaintext_len`.
4. The XZ stream MUST decode to exactly `payload_len` bytes.
5. Mode 0: `word_count <= 16384`; each word length in `2..=64`; word
   bytes all in `[A-Za-z0-9_]`; tokens per the table above; decoded
   length exactly `plaintext_len`.
6. Mode 1: `payload_len == plaintext_len`; the XZ plaintext is the
   result.

## Determinism

Given the same plaintext and the same XZ tunables, the container bytes
are a pure function of the input: word selection ranks by count with
lexicographic tie-breaks, the dictionary is emitted in lexicographic
order, and the mode decision compares the two XZ streams'
lengths (ties take mode 1).

## Cross-references

- [`registries/11-codec.md`](../registries/11-codec.md) — codec id `0x32`
- [`54-metadata-xform-container.md`](54-metadata-xform-container.md) — the
  same `13 + xz stream` container shape
- limnifs/limnifs#568 — implementation and measurements
