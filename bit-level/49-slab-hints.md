# 49 — Slab hints section (bit-level)

- **Source:** [§5.11 Slab hints](../wire-format/23-manifest.md)
- **Total width:** variable (`5 + Σ entry_lengths`)
- **Alignment:** optional trailer section of the manifest. Emitted
  between the dictionary section and the delta-linkage section —
  delta linkage MUST remain the final section of the manifest, so the
  tail-anchored delta probe of v1 readers keeps working.
- **Section version:** 1.

The slab hints section carries per-slab placement metadata that does
not affect content identity: storage class (hot/warm/cold), slab role
(data/parity/manifest), expected slab byte length, and an optional
placement hint string. It exists so tiered storage products can place
slabs across providers and tiers without changing the slab index, the
locator format, or the Merkle root.

## Section layout (v1)

```
+----------------------------------------------------+
| section_version : u8   (= 1)                       |  offset 0
+----------------------------------------------------+
| entry_count     : u32 LE                           |  offset 1
+----------------------------------------------------+
| entries[]       : entry_count × SlabHintEntry      |  offset 5
+----------------------------------------------------+
```

Total width: `5 + Σ entry_lengths` bytes.

## SlabHintEntry layout

```
+----------------------------------------------------+
| slab_id.ordinal : u64 LE                           |  offset 0
+----------------------------------------------------+
| slab_id.hash    : 32 bytes                         |  offset 8
+----------------------------------------------------+
| storage_class   : u8                               |  offset 40
+----------------------------------------------------+
| role            : u8                               |  offset 41
+----------------------------------------------------+
| slab_len        : u64 LE                           |  offset 42
+----------------------------------------------------+
| hint_len        : u8                               |  offset 50
+----------------------------------------------------+
| hint            : hint_len bytes (UTF-8)           |  offset 51
+----------------------------------------------------+
```

Entry width: `40 + 1 + 1 + 8 + 1 + hint_len` bytes.

## Byte-offset table (section level)

| Offset | Width | Field | Type | Endianness | Notes |
|---|---|---|---|---|---|
| 0 | 1 | section_version | u8 | — | currently `1` |
| 1 | 4 | entry_count | u32 | LE | number of hint entries that follow |
| 5 | variable | entries | SlabHintEntry[] | — | packed contiguously |

## Field semantics

### section_version (offset 0, u8)

The layout version of this section. Currently `1`. Other versions:
`UnsupportedFeature`.

### entry_count (offset 1..5, u32 LE)

Number of `SlabHintEntry` records. MAY be `0` (a hints section with
no entries is valid but pointless; writers MUST NOT emit an empty
hints section).

### slab_id (per entry, 40 bytes)

The `SlabId` the hints apply to, encoded exactly as in the slab index
([39-slab-index.md](39-slab-index.md)): u64 LE ordinal + 32-byte
hash. Every hint entry's `slab_id` MUST exist in this manifest's slab
index; a hint for an unknown slab is `Corrupt`. Duplicate `slab_id`s
within the hints section are `Corrupt`.

### storage_class (per entry, u8)

| Value | Class | Meaning |
|---|---|---|
| `0x00` | hot | online, latency-class reads expected |
| `0x01` | warm | infrequent access; retrievable immediately |
| `0x02` | cold | archival; reads may require an asynchronous restore |

Readers MUST NOT reject unknown class values — the field is advisory
and forward-compatible. Unknown values are treated as `0x00` by
class-unaware logic and surfaced verbatim to class-aware callers.

A slab whose hints carry class `0x02` (cold) is **restore-required**:
any product-layer read orchestration MUST treat its locators as
possibly unavailable until a restore completes. The class byte is the
authoritative marker; locators do not carry a separate restore flag.

### role (per entry, u8)

| Value | Role | Meaning |
|---|---|---|
| `0x00` | data | carries drop records (the normal case) |
| `0x01` | parity | erasure-coded redundancy companion ([43-ec-params.md](43-ec-params.md)); never referenced by a drop's slice map |
| `0x02` | manifest | metadata/critical-section replica |

Readers MUST NOT reject unknown role values (forward-compatible). A
`parity`-role slab is not referenced by any drop — the usual
"every slab in the index is referenced by a drop" rule ([39-slab-index.md](39-slab-index.md))
does not apply to slabs whose hints declare `role = parity`.

### slab_len (per entry, u64 LE)

Expected total byte length of the slab container (header + records +
solid window). Advisory: the authoritative length is the fetched
object's length. Products use it to validate placement (a cold-tier
object of the wrong length is a corruption signal) and to size
prefetch/restore budgets without fetching.

### hint (per entry, variable)

Optional UTF-8 placement note, length-prefixed by `hint_len` (u8, so
at most 255 bytes). MAY be empty. Recommended forms (advisory):
`provider:region` (e.g. `s3:us-east-1`, `glacier-deep:us-west-2`) or
a product-defined placement tag. Readers MUST NOT interpret its
content.

## Merkle-root treatment

The slab hints section has **no Merkle slot** ([46-merkle-root.md](46-merkle-root.md)
keeps ten slots). Consequences, deliberately:

- Two manifests differing only in slab hints share the same root:
  hints are placement advice, not content commitment. Drop content
  integrity remains anchored by `BLAKE3(plaintext) == drop_id` and
  the slab index hash.
- Readers that do not know this section (v1 readers) still verify the
  manifest successfully: hints are emitted in the optional trailer
  *before* the final delta-linkage section, and a v1 reader's
  tail-anchored delta probe finds delta linkage at the manifest's
  end, reproducing the writer's root byte-for-byte. The hints bytes
  are skipped and ignored (spec §18.2 optional-flag policy; the
  feature-flag `0x0003` is declared optional).

## Validation rules

A slab hints section is valid iff:

1. At least 5 bytes are available for the fixed prefix.
2. `section_version == 1`. Other versions: `UnsupportedFeature`.
3. Each entry parses completely within the containing buffer.
4. Every entry's `slab_id` exists in the manifest's slab index, or —
   for delta images (§8.1) — is reachable through the overlay chain
   (the base manifest's slab index). Otherwise: `Corrupt`.
5. `slab_id`s are unique within the section. Otherwise: `Corrupt`.
6. `storage_class`, `role`, `slab_len` are advisory; no value
   constraint beyond width. Unknown class/role values MUST be
   accepted.
7. The manifest MUST declare feature flag `0x0003` (optional) when
   this section is present.

## Worked example

One slab, cold tier, parity role, hint `glacier-deep:us-west-2`:

```
01                              section_version = 1
01 00 00 00                      entry_count = 1
00 00 00 00 00 00 00 00          slab_id.ordinal = 0
[32 zero bytes]                  slab_id.hash
02                              storage_class = cold (restore required)
01                              role = parity
A0 86 01 00 00 00 00 00          slab_len = 100000
14                              hint_len = 20
"glacier-deep:us-west-2"         hint (20 bytes)
```

Total: 5 + 40 + 1 + 1 + 8 + 1 + 20 = 76 bytes.

## Cross-references

- [§5.11 Slab hints](../wire-format/23-manifest.md) — semantic
  description and trailer position.
- [39-slab-index.md](39-slab-index.md) — the slab entries these
  hints annotate.
- [37-locator-entry.md](37-locator-entry.md) — locator entries on
  the same slabs.
- [43-ec-params.md](43-ec-params.md) — parity role consumers.
- [46-merkle-root.md](46-merkle-root.md) — why hints carry no slot.
- [§14 Feature-flag registry](../registries/14-feature-flags.md) —
  flag `0x0003` (`slab-hints`).
