# 58 — xml-xform container (codec `0x34`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x34`)
**Decoded payload:** the drop's plaintext, byte-exact
**Total width:** `13 + len(xz stream)`

## Purpose

`xml-xform` is the word + XML markup-token transform, a companion to
`text-xform` (`0x32`). The block's frequent **words** become the same
two-byte codes `text-xform` defines, and frequent **XML markup
tokens** (`<name ...>` — a `<` through its closing `>`) become
three-byte codes in a separate dictionary, both ahead of the profile's
XZ stream. Decompression reconstructs the **exact** plaintext bytes, so
drop identity (`BLAKE3(plaintext)`) is unchanged.

The word dictionary and the word token codes are identical to
`text-xform`'s, and the word-only payload (`mode 2`) is `text-xform`'s
`mode 0` payload byte for byte: a block with no markup tokens encodes
to the same word stream `text-xform` produces. Whether the tag
dictionary pays is content-dependent, so the encoder compresses three
candidates (`mode 1` raw, `mode 2` word-only, `mode 0` word + tag)
with the profile's XZ tunables and keeps the smallest stream.

## Container

| Offset | Width | Field          | Type     | Notes                                                          |
|-------:|------:|----------------|----------|----------------------------------------------------------------|
| 0      | 4     | magic          | ASCII    | `0x58 0x4D 0x46 0x31` (`XMF1`)                                 |
| 4      | 1     | mode           | `u8`     | `0` = word + tag payload, `1` = raw payload, `2` = word-only payload |
| 5      | 4     | plaintext_len  | `u32` LE | byte length of the reconstructed plaintext                     |
| 9      | 4     | payload_len    | `u32` LE | byte length of the transformed payload                         |
| 13     | …     | payload_xz     | bytes    | XZ stream decoding to exactly `payload_len` bytes              |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'XMF1' | md | plain_l | pay_l   |  xz stream (payload)             |
 +--------+----+---------+---------+------------------------ ... -----+
```

`plaintext_len` MUST equal the drop record's `plaintext_len`.
`payload_len` is bounded: a reader MUST reject `payload_len` above
`2 × plaintext_len + 16384 × 66 + 16384 × 258 + 4096` before decoding
the XZ stream.

### mode 1 — raw payload

The XZ plaintext is the original plaintext, byte for byte.
`payload_len` MUST equal `plaintext_len`.

### mode 2 — word-only payload

The XZ plaintext is the word dictionary followed by the token stream
(the `TXF1` word payload):

| Width | Field | Notes |
|---:|---|---|
| `u32` LE | `word_count` | MUST be `<= 16384` |
| repeated `word_count` times | `u16` LE `len`, `len` bytes | `len` in `2..=64`; bytes are ASCII word bytes `[A-Za-z0-9_]`; id = position (0-based) |

The token stream uses the word/literal rules below; a `0x7F` tag code
is invalid in mode 2 (there is no tag dictionary).

### mode 0 — word + tag payload

The XZ plaintext is the word dictionary, the tag dictionary, then the
token stream:

| Width | Field | Notes |
|---:|---|---|
| `u32` LE | `word_count` | MUST be `<= 16384` |
| repeated `word_count` times | `u16` LE `len`, `len` bytes | `len` in `2..=64`; bytes are ASCII word bytes `[A-Za-z0-9_]`; id = position (0-based) |
| `u32` LE | `tag_count` | MUST be `<= 16384` |
| repeated `tag_count` times | `u16` LE `len`, `len` bytes | `len` in `3..=256`; bytes are a markup-shaped tag token (below); id = position (0-based) |

A **tag token** is a markup-shaped span:

```text
'<' [ '/' ] name_start name_byte* ( '>' | '/>' | ws attr_text '>' )
name_start := [A-Za-z_]
name_byte  := [A-Za-z0-9_:.-]
ws         := 0x20 | 0x09 | 0x0A | 0x0D
```

`attr_text` is the bytes up to the closing `>`: a `<` or a control byte
other than whitespace rejects the span. The whole token is `3..=256`
bytes. Non-markup text (`a < b`, `<?php`, C `< b && c >`) is not a tag
token.

#### Token stream

The stream is a sequence of tokens decoded in order until the payload
ends:

| First byte | Width | Meaning |
|---|---:|---|
| `0x00..=0x7E` | 1 | literal byte |
| `0x7F` `0x7F` | 2 | literal byte `0x7F` |
| `0x7F` `b`, `b >= 0x80` | 2 | literal byte `b` |
| `0x7F` `hi` `lo`, `hi <= 0x3F` | 3 | tag id `hi × 256 + lo` (mode 0 only) |
| `0x80..=0xBF` `lo` | 2 | word id `(b - 0x80) × 256 + lo` |
| `0xC0..=0xFF` `lo` | 2 | `0x20` (`" "`) followed by word id `(b - 0xC0) × 256 + lo` |

A `0x7F` followed by a byte in `0x40..=0x7E` is invalid. A tag code in
mode 2, or any id that does not name a dictionary entry, is invalid.
The decoded output MUST be exactly `plaintext_len` bytes; a reader MUST
stop with an error as soon as the output would exceed it.

The encoder emits the space-swallowing form (`0xC0..=0xFF`) only when
the byte it just emitted was a literal `0x20`, and retracts that space
before the two code bytes.

## Writer rules (informative)

- A word is a maximal run of `[A-Za-z0-9_]` bytes, length `2..=64`,
  counted over the whole input (inside tag spans too). Word candidates
  are kept when `count >= 2` and `count × (len − 2) > len + 2`; at most
  16,384 words are kept (most frequent first, ties broken
  lexicographically), then emitted in lexicographic id order.
- A tag token is a markup-shaped span as defined above. Tag candidates
  are kept when `count >= 2` and `count × (len − 3) > len + 2`; at most
  16,384 tags are kept (most frequent first, ties broken
  lexicographically), then emitted in lexicographic id order.
- At a position where a selected tag token starts, the tag code takes
  the whole span; otherwise word and literal tokens apply as in
  `text-xform`.
- The writer compresses the plaintext (`mode 1`), the word-only payload
  (`mode 2`, when the word dictionary is non-empty) and — when the tag
  dictionary is non-empty — the word + tag payload (`mode 0`) with the
  profile's XZ tunables and keeps the smallest stream; a tie keeps the
  earlier candidate in that order.
- Choosing token mode is optional for a writer: a `xml-xform` drop in
  `mode 1` is valid for any input.

## Validation rules

1. `magic` MUST be `XMF1` and the payload at least 13 bytes long.
2. `mode` MUST be 0, 1 or 2.
3. `plaintext_len` MUST equal the drop record's `plaintext_len`.
4. The XZ stream MUST decode to exactly `payload_len` bytes.
5. Mode 0: `word_count <= 16384`, words per the table above,
   `tag_count <= 16384`, every tag entry markup-shaped and length
   `3..=256`, tokens per the table above, decoded length exactly
   `plaintext_len`.
6. Mode 2: as mode 0 without the tag dictionary; tag codes invalid.
7. Mode 1: `payload_len == plaintext_len`; the XZ plaintext is the
   result.

## Determinism

Given the same plaintext and the same XZ tunables, the container bytes
are a pure function of the input: word and tag selection rank by count
with lexicographic tie-breaks, each dictionary is emitted in
lexicographic order, and the mode decision compares the candidate XZ
streams' lengths (ties keep the earlier candidate: raw, word-only,
word + tag).

## Cross-references

- [`registries/11-codec.md`](../registries/11-codec.md) — codec id `0x34`
- [`57-text-xform-container.md`](57-text-xform-container.md) — the word
  transform this extends (identical word dictionary and word codes)
- limnifs/limnifs#568 — implementation and measurements
