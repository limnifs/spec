# 59 — Cross-group prefix dictionaries (dictionary section v3)

**Status:** experimental (limnifs/limnifs#557)
**Owning layer-2 section:** [§5.13 dictionary section](../wire-format/23-manifest.md) (trailer, version 3 — [55-dictionary-section.md](55-dictionary-section.md))
**Consumer drop:** `dict_id` = the entry's `class_id`, `representation.codec` = the entry's `codec_id`, `flags` without SEEKABLE

## Purpose

A writer that packs solid groups (large windows of the live tree
compressed as one drop each) can warm-start each group after the first
with the previous group's content: the group's **inner XZ stream** is
compressed with an LZMA **preset dictionary** derived from the
previous group's plaintext. Matches can then reach across the group
boundary (up to the stream's LZMA dictionary size), which is what the
"cross-group context" ratio tier buys.

The preset dictionary is not stored: it is **re-derived** on decode
from a *source drop* named by a version-3 dictionary-section entry
([55-dictionary-section.md](55-dictionary-section.md)). The source
drop is an ordinary drop of the image (typically the previous group
drop), verified by the normal `BLAKE3(plaintext) == DropId` rule.

## Dictionary section v3 entry

A version-3 dictionary section carries the same 34-byte entry layout as
version 2 — `[codec_id: u8][class_id: u8][drop_id: 32]` — with the
entry kind selected by `codec_id`:

| `codec_id` | Meaning |
|---|---|
| `0x02` (ZSTD) | trained dictionary drop (version-2 semantics): the drop's plaintext **is** the dictionary bytes |
| `0x03` (xz), `0x32` (text-xform), `0x33` (shuffle+xz), `0x34` (xml-xform) | warm-start prefix source: `drop_id` names the **source** drop; the consumer's preset dictionary is the canonical prefix view of the source drop's plaintext |

Any other `codec_id` in a version-3 entry is `UnsupportedFeature`.

## The canonical prefix view

The preset dictionary is not the source drop's plaintext itself: for a
codec whose inner XZ stream does not read the plaintext (the
transforms, the shuffle), it is the bytes that codec's XZ layer would
read. The **canonical prefix view** is a pure, deterministic function
of the source drop's plaintext and the entry's `codec_id`, so writer
and reader derive identical bytes without storing them:

| `codec_id` | Canonical prefix view of the source plaintext `P` |
|---|---|
| `0x03` (xz) | `P` |
| `0x32` (text-xform) | the mode-0 word payload view: if `len(P) >= 512` and the word dictionary is non-empty, the word-replaced payload `[u32 word_count][u16 len, bytes]*[token stream]` built by the `text-xform` selection ([57](57-text-xform-container.md)); else `P` |
| `0x34` (xml-xform) | the mode-2 word-only payload view: if `len(P) >= 512` and the word dictionary is non-empty, the `TXF1` word payload (`u32 word_count`, word entries, token stream with `0x7F hi` (`hi <= 0x3F`) invalid) built by the `xml-xform` selection ([58](58-xml-xform-container.md)); else `P` |
| `0x33` (shuffle+xz) | the byte-shuffle filtered stream `ByteShuffle` produces with the item size selected by the rule below: its self-describing `[tag = 0x00][item_size]` header (`item_size` = 4 or 8) followed by `item_size` byte lanes of the `item_size`-aligned body (lane `k` collects byte `k` of every item) and the trailing partial-item bytes |

### `shuffle+xz` canonical item-size selection

The `0x33` prefix view depends on the item size `s` the codec uses for
the source plaintext `P`; reader and writer must derive the same `s`
from `P` alone. `s` is 8 or 4 (2 is never selected) and is decided by
this exact integer procedure:

1. Let `N = len(P) - (len(P) mod 8)`. If `N < 65536`, select 4.
2. Let `w = min(N / 4, 65536)`; let `W = w - (w mod 8)`. If `W == 0`,
   select 4. Let `span = N - W`, `step = span / 3`. For
   `i = 0, 1, 2, 3` the sampled window starts at
   `off_i = (span if i == 3 else step * i)`, rounded down to a
   multiple of 8, and covers `W` bytes.
3. Over every 8-byte item in the four windows, count byte-value
   frequencies per lane: `c4[l][b]` for the 4-lane view (lane `l`,
   0..4, collects positions `(l, l+4)` of each item — each occurrence
   is counted separately, so each lane receives `M / 4` of the `M = 4W`
   sampled bytes) and `c8[l][b]` for the 8-lane view (lane `l`, 0..8,
   is position `l`). Let `A4 = Σ c4² − M` and `A8 = Σ c8² − M` (sums
   over all lanes and byte values, exact integers).
4. If `A4 == 0` or `A8 == 0`, select 4. Otherwise select 8 iff
   `A8 * 8 * (M − 4) * 100 >= A4 * 4 * (M − 8) * 102`; else 4.

The view is then the `ByteShuffle` stream with item size `s`:
`[0x00][s]` followed by lane `k` = byte `k` of every aligned item in
order (lane-major), then the trailing `len(P) mod s` bytes.

The word-dictionary selection (which words enter the dictionary and
their id order) is exactly the one the transform codec applies to a
block of the same bytes, so the view is reproducible from the
plaintext alone. A source drop whose codec is not prefix-capable can
still be named — the view depends only on the source's plaintext and
the entry's `codec_id`.

## Preset-dictionary stream semantics

The consumer drop's compressed bytes are exactly what the codec
encoder produces with the preset dictionary set (liblzma
`lzma_options_lzma.preset_dict` semantics):

- Only the last `min(dict_size, view_len)` bytes of the prefix view are
  used, where `dict_size` is the LZMA dictionary size declared by the
  stream's block header.
- The stream's **first LZMA2 chunk is a reset-level-2 chunk**: the
  literal properties and the LZMA state are reset, the dictionary
  (the prefix history) is carried. A cold decoder — one supplied with
  no prefix — rejects that first chunk, and a decoder supplied with a
  different prefix fails (a wrong history cannot reproduce the
  compressed symbols).
- The `.xz` container has no field to signal a preset dictionary: a
  warmed stream is only decodable with the same prefix. Cold streams
  (no prefix) are unchanged and remain plain `xz -d`-compatible.

For `text-xform` / `xml-xform` the preset dictionary applies to the
codec's inner XZ stream (the transformed payload stream); for
`shuffle+xz` to the XZ stream over the shuffled bytes; for `xz` to the
plaintext stream directly.

## Reader resolution

To decode a drop whose `dict_id` names a version-3 prefix entry (and
whose `representation.codec` equals the entry's `codec_id`):

1. Decode the source drop `drop_id` (by the normal drop decode path)
   and verify `BLAKE3(plaintext) == drop_id`; fail closed (`Corrupt`)
   on a missing drop, decode failure or hash mismatch.
2. Derive the canonical prefix view from the source plaintext with the
   entry's `codec_id`.
3. Decode the consumer's codec stream with that prefix as preset
   dictionary (the codec's inner XZ stream is a prefixed stream).

A source drop may itself be a prefix consumer (chained groups): the
resolution recurses along the chain. Readers MUST bound the recursion
depth and fail closed when it is exceeded; the reference
implementation bounds it at 64 and caches derived views in a bounded
working set. The preset dictionary costs one source decode (and one
view derivation) per consumer group on first use: sequential extraction
decodes the chain, random access needs the chain materialized.

A consumer drop whose `representation.codec` differs from the entry's
`codec_id` is `Corrupt`. A SEEKABLE drop (`flags` bit 0) MUST NOT carry
a `dict_id` (existing rule: frame independence and context seeding are
not combinable — seekable profiles emit no warm-started drops).

## Worked example

A two-group image: group 0 (drop `g0`) is cold; group 1 (drop `g1`)
was seeded from `g0` with `xml-xform` (`codec_id = 0x34`).

```
dictionary section (version 3), 36 bytes:
03                              section_version = 3
01                              dict_count = 1
34                              codec_id = 0x34 (xml-xform prefix)
02                              class_id = 2 (dict_id)
g0 (32 bytes)                   source drop id (group 0)
```

The group 0 drop record has `dict_id = 0xFF` (no dictionary); the
group 1 drop record has `dict_id = 0x02` and `codec = 0x34`. To decode
group 1, the reader decodes `g0`, verifies `BLAKE3(g0 plaintext) == g0`,
derives the mode-2 word-only payload view of that plaintext, and
decodes the `XMF1` container's inner XZ stream with that view.

## Validation rules

1. A version-3 entry's `codec_id` MUST be `0x02` or one of the four
   prefix-capable codecs; any other value is `UnsupportedFeature`.
2. Prefix entries follow the version-2 commitment rules: the source
   `drop_id` MUST resolve to a drop whose decoded plaintext hashes to
   `drop_id`; a missing drop, decode failure or hash mismatch is
   `Corrupt` (checked when the source is resolved).
3. A consumer drop whose `representation.codec` differs from the
   entry's `codec_id` is `Corrupt`.
4. A prefix view derivation MUST be a pure function of the source
   plaintext and `codec_id` as defined above; the reader derives it,
   never accepting it from the manifest.
5. Chained resolution MUST be depth-bounded and fail closed when
   exceeded.

## Cross-references

- [55-dictionary-section.md](55-dictionary-section.md) — section
  layout, versions 1/2/3, commitment.
- [31-drop-record.md](31-drop-record.md) — `dict_id` (byte 48) and
  `flags` (byte 49).
- [57-text-xform-container.md](57-text-xform-container.md),
  [58-xml-xform-container.md](58-xml-xform-container.md) — the
  transform payloads the prefix views mirror.
- [registries/11-codec.md](../registries/11-codec.md) — codec ids
  `0x03`, `0x32`, `0x33`, `0x34`.
- [§5.13 Dictionary section](../wire-format/23-manifest.md) — semantic
  description and trailer position.
