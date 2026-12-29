# 55 — Dictionary section (bit-level)

- **Source:** [§5.13 Dictionary section](../wire-format/23-manifest.md)
- **Total width:** variable (v1: `2 + Σ (6 + dict_len)`; v2: `2 + 34 × dict_count`)
- **Alignment:** optional trailer section of the manifest, emitted
  after the profile descriptor and before slab hints / vault reference
  / delta linkage (spec §5.11 trailer order). Delta linkage MUST stay
  the final section when present.
- **Section versions:** `1` (inline bytes), `2` (content-addressed
  drop ids) and `3` (version-2 entries plus warm-start prefix sources,
  [59-cross-group-prefix.md](59-cross-group-prefix.md)).

The dictionary section carries trained compression dictionaries
(currently ZSTD) that drop records reference through `dict_id` (byte
48 of the 50-byte drop record,
[31-drop-record.md](31-drop-record.md)). An entry's `class_id` is the
dictionary id a drop's `dict_id` resolves to (0 = text, 1 = binary
today), and `codec_id` is the codec the dictionary targets (ZSTD).

- **Version 1** (inline): the dictionary bytes live in the manifest.
- **Version 2** (content-addressed): each entry names a normal drop;
  the dictionary bytes live in a slab, `DropId = BLAKE3(bytes)`.

Readers switch on the version byte. Unknown versions fail closed with
`UnsupportedFeature`.

## Section layout (version 2 — current writers)

```
+----------------------------------------------------+
| section_version : u8   (= 2)                       |  offset 0
+----------------------------------------------------+
| dict_count      : u8                               |  offset 1
+----------------------------------------------------+
| entries[]       : dict_count × DictionaryEntryV2   |  offset 2
+----------------------------------------------------+
```

Total width: `2 + 34 × dict_count` bytes.

## DictionaryEntryV2 layout

```
+----------------------------------------------------+
| codec_id        : u8                               |  offset 0
+----------------------------------------------------+
| class_id        : u8                               |  offset 1
+----------------------------------------------------+
| drop_id         : 32 bytes                         |  offset 2
+----------------------------------------------------+
```

Entry width: `1 + 1 + 32 = 34` bytes. No inline bytes.

## Byte-offset table (version 2)

| Offset | Width | Field | Type | Endianness | Notes |
|---|---|---|---|---|---|
| 0 | 1 | section_version | u8 | — | `2` |
| 1 | 1 | dict_count | u8 | — | 0..255 entries |
| 2 | 34 | entries[0] | DictionaryEntryV2 | — | packed contiguously |
| 2 + 34·i | 34 | entries[i] | DictionaryEntryV2 | — | |

### Field semantics (version 2)

#### section_version (offset 0, u8)

`2`. Other values: see version 1 below and the fail-closed rule.

#### dict_count (offset 1, u8)

Number of dictionary entries that follow. MAY be `0` (an empty section
is valid but pointless).

#### codec_id (per entry, 1 byte)

Codec id the dictionary targets — the drop's `representation.codec`
byte must equal this for the entry to apply (currently `0x02`, ZSTD).

#### class_id (per entry, 1 byte)

The dictionary id (`0..254`): a drop whose `dict_id` equals this value
and whose codec matches `codec_id` is decompressed with this entry's
dictionary bytes. `0xFF` MUST NOT appear (it is the `NO_DICT`
sentinel).

#### drop_id (per entry, 32 bytes)

The `DropId` of the dictionary drop. The dictionary bytes are stored
in a slab as a normal drop:

- plaintext = the dictionary bytes,
- `DropId = BLAKE3(dictionary bytes)`,
- representation = STORE (`codec = 0x00`, `aead = 0x00`, `ec = 0x00`),
- `dict_id = 0xFF` (`NO_DICT`) — it decodes standalone.

The drop dedups by `DropId` like any content and sorts into the slab
stream like any other drop. A layer's dictionary drop may live in a
base image and resolve through the overlay chain, like any other
drop a layer references.

## Section layout (version 3 — warm-start prefix entries)

```
+----------------------------------------------------+
| section_version : u8   (= 3)                       |  offset 0
+----------------------------------------------------+
| dict_count      : u8                               |  offset 1
+----------------------------------------------------+
| entries[]       : dict_count × DictionaryEntryV3   |  offset 2
+----------------------------------------------------+
```

Total width: `2 + 34 × dict_count` bytes. The entry layout is identical
to version 2 (`codec_id`, `class_id`, `drop_id`); the version byte
selects the entry semantics:

| `codec_id` | Entry kind | `drop_id` names |
|---|---|---|
| `0x02` (ZSTD) | trained dictionary drop (version-2 semantics) | the dictionary drop: plaintext = dictionary bytes |
| `0x03` (xz), `0x32` (text-xform), `0x33` (shuffle+xz), `0x34` (xml-xform) | **warm-start prefix source** | the *source* drop whose plaintext's canonical prefix view is the consumer's LZMA preset dictionary ([59-cross-group-prefix.md](59-cross-group-prefix.md)) |

Any other `codec_id` in a version-3 entry is `UnsupportedFeature`.

A consumer drop of a prefix entry carries `dict_id = class_id`,
`representation.codec = codec_id`, and `flags` WITHOUT the SEEKABLE
bit. The reader decodes the source drop, verifies `BLAKE3(plaintext) ==
drop_id`, derives the canonical prefix view for `codec_id`
([59-cross-group-prefix.md](59-cross-group-prefix.md)) and decodes the
consumer's inner XZ stream with that preset dictionary.

Writers emit version 3 whenever a prefix entry is present (a section
with trained ZSTD dictionaries only stays version 2). Readers of
versions 1 and 2 are unchanged: old images still read. Version 3
entries are committed the same way as version 2 — there is no Merkle
slot; a prefix entry commits to the source drop's `DropId`, and a
wrong or missing source fails the consumer drop's own `DropId` check
closed.

### Worked example (version 3)

One trained ZSTD dictionary (class 0) plus one xml-xform warm-start
prefix entry (source = the previous group drop, class 2):

```
03                              section_version = 3
02                              dict_count = 2
02 00 c4 a1 7b 3f ... (32 B)    codec 0x02 (ZSTD), class 0, dictionary drop id
34 02 9d 0e 55 10 ... (32 B)    codec 0x34 (xml-xform), class 2, source group drop id
```

Total: 2 + 34 × 2 = 70 bytes.

## Section layout (version 1 — legacy inline)

```
+----------------------------------------------------+
| section_version : u8   (= 1)                       |  offset 0
+----------------------------------------------------+
| dict_count      : u8                               |  offset 1
+----------------------------------------------------+
| entries[]       : dict_count × DictionaryEntryV1   |  offset 2
+----------------------------------------------------+
```

Total width: `2 + Σ (6 + dict_len)` bytes.

## DictionaryEntryV1 layout

```
+----------------------------------------------------+
| codec_id        : u8                               |  offset 0
+----------------------------------------------------+
| class_id        : u8                               |  offset 1
+----------------------------------------------------+
| dict_len        : u32 LE                           |  offset 2
+----------------------------------------------------+
| dict_data       : dict_len bytes                   |  offset 6
+----------------------------------------------------+
```

Entry width: `6 + dict_len` bytes.

## Byte-offset table (version 1)

| Offset | Width | Field | Type | Endianness | Notes |
|---|---|---|---|---|---|
| 0 | 1 | section_version | u8 | — | `1` |
| 1 | 1 | dict_count | u8 | — | 0..255 entries |
| 2 | 1 | codec_id | u8 | — | per entry |
| 3 | 1 | class_id | u8 | — | per entry (dictionary id) |
| 4 | 4 | dict_len | u32 | LE | ≤ 1 MiB |
| 8 | dict_len | dict_data | bytes | — | the raw dictionary bytes |

### Field semantics (version 1)

`codec_id` and `class_id` mean the same as in version 2.
`dict_len` is the byte length of `dict_data`, capped at 1 MiB (a larger
value is `Corrupt`); `dict_data` holds the dictionary bytes inline.
Version 1 is readable forever (every image written before version 2)
and is no longer emitted.

## Commitment (no Merkle slot)

The dictionary section carries **no Merkle slot**:
[46-merkle-root.md](46-merkle-root.md) keeps ten slots and the
330-byte `"limnifs/v1"` preimage is unchanged. Under version 2 the
dictionary bytes are committed transitively:

```
ManifestRoot → slab_index → SlabId → slab bytes
             → dictionary drop record → DropId → BLAKE3(dictionary bytes)
```

A reader resolving a version-2 entry from the loaded slab store MUST
verify `BLAKE3(plaintext) == drop_id` and fail closed (`Corrupt`) on a
mismatch, on a missing drop, or on a decode failure. Consequences:

- **Tampering the dictionary bytes** (or the slab holding them) fails
  the `DropId` check when the entry is resolved.
- **Swapping two entries' drop ids** leaves each id naming a real drop
  whose bytes hash to it, but the dict-aided drops now decode against
  the wrong dictionary — their plaintext no longer hashes to their own
  `DropId`, so drop-level verification fails closed.
- **The section is an index, not root-committed.** Two manifests
  differing only in dictionary section bytes share a `ManifestRoot`;
  dictionary-free images are byte-identical (section absent, drop
  records unchanged).

## Validation rules

A dictionary section is valid iff:

1. At least 2 bytes are available for the fixed prefix.
2. `section_version` is `1`, `2` or `3`. Any other value: `UnsupportedFeature`.
3. Every entry parses completely within the containing buffer
   (otherwise `TooShort`).
4. Version 1 only: `dict_len <= 1 MiB`. Larger: `Corrupt`.
5. Version 2 (and version-3 `codec_id = 0x02`) only: each entry's
   `drop_id` MUST resolve to a drop in a reachable slab whose decoded
   plaintext hashes to `drop_id`. A missing drop, decode failure, or
   hash mismatch: `Corrupt`. Version-3 prefix entries
   (`codec_id` in `0x03`/`0x32`/`0x33`/`0x34`) name the source drop of
   the consumer's preset dictionary ([59-cross-group-prefix.md](59-cross-group-prefix.md));
   the same verification applies when the source is resolved, and a
   consumer drop whose `representation.codec` differs from the entry's
   `codec_id` is `Corrupt`.
6. Duplicate dictionary ids (`class_id`) within the section are
   `Corrupt`.
7. Trailer probing: the section is not self-describing. Readers probe
   the trailer in writer order (profile descriptor
   ([56-profile-descriptor.md](56-profile-descriptor.md)) → dictionary
   section). A version-1 inline section can begin with the same byte
   pattern as a profile descriptor (both open `version = 1` + a small
   count/length), so a reader MAY probe both offsets and keep the
   interpretation that consumes the most bytes.

## Worked example (version 2)

One ZSTD dictionary for the text class, stored as a drop:

```
02                              section_version = 2
01                              dict_count = 1
02                              codec_id = 0x02 (ZSTD)
00                              class_id = 0 (text dictionary id)
c4 a1 7b 3f ... (32 bytes)      drop_id = DropId of the dictionary drop
```

Total: 2 + 34 = 36 bytes. The dictionary drop itself appears in a slab
as a record with `representation = (0x00, 0x00, 0x00)`, `dict_id = 0xFF`,
`plaintext_len = len(dictionary bytes)`, and
`DropId = BLAKE3(dictionary bytes)` (see [31-drop-record.md](31-drop-record.md)).

## Worked example (version 1)

One inline dictionary of 4 bytes:

```
01                              section_version = 1
01                              dict_count = 1
02                              codec_id = 0x02 (ZSTD)
00                              class_id = 0
04 00 00 00                     dict_len = 4
d0 cf 11 e0                     dict_data
```

Total: 2 + 6 + 4 = 12 bytes.

## Cross-references

- [§5.13 Dictionary section](../wire-format/23-manifest.md) — semantic
  description and trailer position.
- [§5.11 Slab hints](../wire-format/23-manifest.md) — fixed trailer
  order (profile → dictionary → hints → vault ref → delta linkage).
- [31-drop-record.md](31-drop-record.md) — `dict_id` (byte 48) and the
  drop `DropId` that commits plaintext.
- [46-merkle-root.md](46-merkle-root.md) — why the section carries no
  slot and how version 2 commits transitively.
- [32-representation.md](32-representation.md) — the STORE
  representation of a dictionary drop.
- [59-cross-group-prefix.md](59-cross-group-prefix.md) — version-3
  prefix entries, the canonical prefix views and the LZMA preset-
  dictionary semantics.
