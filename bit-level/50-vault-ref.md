# 50 — Vault reference section (bit-level)

- **Source:** [§5.12 Vault reference](../wire-format/23-manifest.md)
- **Total width:** 65 bytes (fixed in v1)
- **Alignment:** optional trailer section of a **thin manifest**,
  emitted after the slab-hints section and before delta linkage (when
  present; thin snapshots in a flat vault carry no delta linkage).
- **Section version:** 1.

A thin manifest belongs to a **flat vault** — one shared slab
namespace serving thousands of snapshots. Instead of inlining a
per-snapshot slab list (and chaining delta bases O(depth) deep), a
thin manifest leaves its `slab_index` section empty (`entry_count = 0`)
and appends a `VaultRef` identifying the vault and the content-addressed
root hash of the vault index at snapshot time. Drop resolution is O(1)
through the vault's `DropRegistry` (`drop_id -> slab_id`), regardless
of snapshot count.

## Section layout (v1)

```
+----------------------------------------------------+
| section_version : u8   (= 1)                       |  offset 0
+----------------------------------------------------+
| vault_id        : 32 bytes                         |  offset 1
+----------------------------------------------------+
| index_root      : 32 bytes                         |  offset 33
+----------------------------------------------------+
```

Total width: `1 + 32 + 32 = 65` bytes.

## Byte-offset table

| Offset | Width | Field | Type | Endianness | Notes |
|---|---|---|---|---|---|
| 0 | 1 | section_version | u8 | — | currently `1` |
| 1 | 32 | vault_id | bytes | — | vault identifier (opaque 32-byte id) |
| 33 | 32 | index_root | bytes | — | BLAKE3 root of the vault index at commit |

## Field semantics

### section_version (offset 0, u8)

Layout version of this section. Currently `1`. Other versions:
`UnsupportedFeature`.

### vault_id (offset 1..33, 32 bytes)

Identifies the vault whose slab namespace resolves the manifest's
drops. A reader MUST verify `vault_id` matches the open vault before
resolving drops — prevents cross-vault confusion.

### index_root (offset 33..65, 32 bytes)

BLAKE3 commitment over the vault index state when the snapshot was
committed (or adopted). Advisory at read time (newer vault indexes
after appends or unrelated prunes remain valid so long as all drops
referenced by this snapshot's metadata blob remain present in the
vault); authoritative for audit trails.

## Feature flag and thin-manifest contract

- A thin manifest MUST declare feature flag `0x0004` (`vault-ref`,
  optional in §14).
- Its `slab_index` section (§5.4) MAY have `entry_count = 0` — the
  usual non-empty slab-index cross-check is satisfied by the vault's
  shared slab namespace instead of inline entries.
- The Merkle root (§5.10) is unchanged (ten slots): metadata blob,
  header, feature flags (including `0x0004`), metadata reference,
  empty slab index, and history are all committed exactly as in a
  standalone manifest. Standalone images remain 100% unchanged and
  readable by v1 readers.

## Validation rules

1. Exactly 65 bytes available for v1.
2. `section_version == 1`. Other versions: `UnsupportedFeature`.
3. Feature flag `0x0004` MUST be present in the manifest's feature
   flags section.

## Cross-references

- [§5.4 Slab index](../wire-format/23-manifest.md) — empty slab index
  permitted for thin manifests.
- [§14 Feature-flag registry](../registries/14-feature-flags.md) —
  flag `0x0004` (`vault-ref`).
