### 5. Manifest (Layer 3)

This section is normative. The manifest is the small signed head of
the image; the `ManifestRoot` is the image's identity (§1.2).

#### 5.1 Magic + format header

The first 16 bytes of every `.limni` manifest:

| Field | Type | Notes |
|---|---|---|
| magic | 4 bytes | `LMFS` (0x4C 0x4D 0x46 0x53) |
| drop_store_version | u16 LE | §17 |
| metadata_version | u16 LE | §17 |
| manifest_version | u16 LE | §17 |
| reserved | 6 bytes | MUST be zero |

`magic` lets readers reject misidentified bytes. The three version
fields are independent (per-layer versioning, §17). The reserved field
pads the header to a 16-byte aligned fixed width (power-of-two, common
header convention); readers MUST reject non-zero reserved bytes as a
`Corrupt` error so future spec amendments can repurpose the field
without silent misinterpretation by older readers.

#### 5.2 Feature flags

A list of `(flag_id, required: bool)` tuples. Each flag references the
feature-flag registry (§14). Required flags unknown to the reader MUST
cause `UnsupportedFeature(flag)`; optional flags unknown to the reader
MUST be ignored (§18).

Byte-level layout: see [bit-level/36-feature-flags.md](../bit-level/36-feature-flags.md).
Section version 1: `[version: u8][entry_count: u32 LE][entry × N]`
where each entry is `[flag_id: u16 LE][required: u8]` (3 bytes).
Section begins at offset 16 (immediately after the manifest header).

#### 5.3 Metadata reference

`H(metadata) = BLAKE3(layer_2_metadata_blob)` plus a locator for the
metadata blob. Locator formats are in §12. The Merkle root (§5.10)
commits to `H(metadata)` directly so an attacker cannot swap the
metadata blob without invalidating the root.

For small images (metadata blob ≤ 1 MiB by default; the schema task
[01-flatbuffers-schema] may adjust this), the locator MAY be `inline`
and the metadata blob embedded in this section.

Two wire versions exist; readers switch on the version byte and fail
closed (`UnsupportedFeature`) on any other value.

- **Version 1 (uncompressed payload).**
  `[version: u8 = 1][metadata_hash: 32 bytes][locator_count: u32 LE][locator entries × N][inline_metadata_len: u32 LE][inline_metadata bytes]`.
  The inline bytes, and any external sidecar the locators name, are
  the metadata blob verbatim. Either `locator_count >= 1` or
  `inline_metadata_len > 0` MUST hold; otherwise the metadata is
  unreachable.
- **Version 2 (compressed payload; current writers).** Adds
  `uncompressed_len` and `codec` so the on-wire payload — the inline
  bytes, or the external sidecar file the locators name — may be
  compressed.
  `[version: u8 = 2][metadata_hash: 32 bytes][uncompressed_len: u32 LE][codec: u8][locator_count: u32 LE][locator entries × N][inline_metadata_len: u32 LE][inline_metadata bytes]`.
  `metadata_hash` is still `BLAKE3(uncompressed blob)`: readers
  decompress per `codec` ([registries/11-codec.md](../registries/11-codec.md);
  `0x00` = store, verbatim) and MUST check the decompressed length
  equals `uncompressed_len` before hashing. The inline ceiling
  (default 1 MiB) bounds `inline_metadata_len`, the on-wire
  (compressed) length; an external sidecar has no ceiling beyond the
  file the opener chose to read.

Byte-level layout: see [bit-level/38-metadata-reference.md](../bit-level/38-metadata-reference.md).

#### 5.4 Slab index

A list of `(slab_id, locator_entries[])` tuples — one entry per slab
referenced by this image. `slab_id` is the `SlabId` (§2.2); locator
entries are per §12.

The slab index MUST contain every slab referenced by every drop in
the metadata layer. Conversely, slabs in the index MUST be referenced
by at least one drop (otherwise they are garbage; turnover GC handles
this — §8.3).

Byte-level layout: see [bit-level/39-slab-index.md](../bit-level/39-slab-index.md).
Section version 1: `[version: u8][entry_count: u32 LE][entry × N]`
where each entry is `[slab_id: 40 bytes][locator_count: u32 LE][locator entries × M]` (locator_count MUST be ≥ 1; slab_id MUST be unique within the section).

#### 5.5 Crypto params

| Field | Type | Notes |
|---|---|---|
| image_key_id | u8 | `0x00` = no encryption; 1..N = AEAD id (§10) |
| image_key | 32 bytes | present iff `image_key_id != 0` |
| nonce_params | NonceParams | nonce derivation (per `02-algorithms.md §5`) |
| ad_params | AdParams | associated-data construction (per `02-algorithms.md §5`) |
| recipients | repeated `HPKEEnvelope` | per-recipient key wrapping (§15) |
| signature_bundle | `Option<SignatureBundle>` | optional sigstore signature over the Merkle root |

When `image_key_id = 0`, the image is plaintext (slab crypto hint field
MUST also be 0; readers reject mismatches).

`recipients` is the per-recipient HPKE envelopes wrapping the
`image_key`. Adding a recipient appends an envelope (image key
unchanged, drops untouched). Removing a recipient drops an envelope
(residual access is a stated threat-model property — re-key = new
image version).

#### 5.6 EC params (optional)

When present, the image uses Reed-Solomon EC (§16) by default:

| Field | Type | Notes |
|---|---|---|
| k | u8 | data shards per slab (typical: 4) |
| m | u8 | parity shards per slab (typical: 2) |
| polynomial | u16 LE | GF(2^8) polynomial; default `0x011D` |
| per_slab_overrides | map<SlabId, (k, m)> | optional |

Byte-level layout: see [bit-level/43-ec-params.md](../bit-level/43-ec-params.md).
Section version 1: `[version: u8][k: u8][m: u8][polynomial: u16 LE][override_count: u32 LE][override × N]`
where each override is `[slab_id: 40 bytes][k: u8][m: u8]` (42 bytes).
k MUST be ≥ 1; m MUST be ≥ 1; k + m MUST be ≤ 256 (GF(2^8) limit).
Each override's slab_id MUST be unique and MUST appear in the slab index (§5.4).

#### 5.7 DMS policy (optional)

When present, the image carries a Dead Man's Switch / key escrow
record. v0.1 supports Shamir k-of-n only (§21.2 — time-lock deferred):

| Field | Type | Notes |
|---|---|---|
| scheme | u8 | `0x00 = Shamir` |
| k | u8 | shares required to reconstruct |
| n | u8 | total shares |
| shares | repeated `ShareRecord` | `ShareRecord = (custodian_id, share_data)` |
| reconstruction_hint | `Option<string>` | optional human-readable note |

Byte-level layout: see [bit-level/44-dms-policy.md](../bit-level/44-dms-policy.md).
Section version 1: `[version: u8][scheme: u8][k: u8][n: u8][share_count: u32 LE (must equal n)][share × N][reconstruction_hint_len: u32 LE][reconstruction_hint bytes]`
where each share is `[custodian_id_len: u32 LE][custodian_id bytes][share_data_len: u32 LE][share_data bytes]`.
scheme MUST be 0x00 (Shamir); k MUST be ≥ 1; n MUST satisfy 1 ≤ k ≤ n ≤ 255; share_count MUST equal n; custodian_ids MUST be unique within the section.

#### 5.8 Delta linkage

When this image is a delta (§8.1), this section carries:

| Field | Type | Notes |
|---|---|---|
| base_root | ManifestRoot | the parent image's `ManifestRoot` |
| tree_ops | repeated `TreeOp` | `Add | Remove | Replace` (§20.2 — no first-class `Rename` op in v0.1) |

When the image is not a delta, this section is absent. Readers detect
deltas by section presence.

Byte-level layout: see [bit-level/45-delta-linkage.md](../bit-level/45-delta-linkage.md).
Section version 1: `[version: u8][base_root: 32 bytes][tree_op_count: u32 LE][tree_op × N]`
where each tree op is `[op_type: u8][path_len: u32 LE][path bytes][inode_number: u64 LE (for Add/Replace only)]`.
op_type MUST be 0x01 (Add), 0x02 (Remove), or 0x03 (Replace). v0.1 compiles renames to Remove+Add per §20.2.

#### 5.9 History

An append-only log of operations applied to derive this image from its
inputs:

| Field | Type | Notes |
|---|---|---|
| op | u8 | `0x01 = build`, `0x02 = delta`, `0x03 = flatten`, `0x04 = turnover`, `0x05 = deepen` |
| timestamp | u64 LE | nanoseconds since Unix epoch (or 0 in deterministic mode, §1.4) |
| inputs | repeated `ManifestRoot` | the inputs to this operation |
| params | bytes | operation-specific parameters (opaque to readers) |

`history` entries are deterministic except for `timestamp`. The
conformance harness verifies determinism by running the build pipeline
twice and asserting equality of everything except `timestamp`.

Byte-level layout: see [bit-level/40-history.md](../bit-level/40-history.md).
Section version 1: `[version: u8][entry_count: u32 LE][entry × N]`
where each entry is `[op: u8][timestamp: u64 LE][input_count: u32 LE][inputs × input_count × 32 bytes][params_len: u32 LE][params bytes]`. entry_count MUST be ≥ 1 (every image has a build entry).

#### 5.10 Merkle root

```
ManifestRoot = BLAKE3(
  "limnifs/v1"
  || H(metadata)
  || H(format_header)
  || H(feature_flags)
  || H(metadata_reference)
  || H(slab_index)
  || H(crypto_params)
  || H(ec_params)
  || H(dms_policy)
  || H(delta_linkage)
  || H(history)
)
```

The domain separator `limnifs/v1` prevents cross-protocol confusion.
Flat construction (not deep tree) so each section is individually
verifiable. The metadata hash appears directly so swapping the metadata
blob invalidates the root. Sections that are absent in this manifest
(e.g., `delta_linkage` for a non-delta image) are treated as
zero-length empty strings in their slot.

Byte-level layout: see [bit-level/46-merkle-root.md](../bit-level/46-merkle-root.md).
Total input to the final BLAKE3: 10-byte separator + 10 × 32-byte
section hashes = 330 bytes. The 32-byte output is the image's
`ManifestRoot`.

The trailing **dictionary section** (§5.13) carries **no Merkle slot**
— §5.10 stays ten sections and the 330-byte preimage is unchanged.
Under dictionary section version 2 the dictionary bytes are
content-addressed drops, so they are committed transitively through
the root: `ManifestRoot → slab_index → SlabId → slab bytes →
dictionary drop record → DropId → BLAKE3(dictionary bytes)`. A reader
verifies that `DropId` when it resolves an entry (§5.13).

#### 5.11 Slab hints (optional)

Per-slab placement metadata that does not affect content identity:
storage class (hot/warm/cold — cold slabs are restore-required),
slab role (data/parity/manifest), expected slab byte length, and an
optional placement hint string. Declared with feature flag
`0x0003` (`slab-hints`, optional). Tiered-storage products use these
hints to place slabs across providers and tiers and to orchestrate
cold restores; readers that do not know the section skip and ignore
it.

The slab hints section is a member of the manifest's **optional
trailer**, which writers emit in this fixed order:

1. profile descriptor (optional) — records the write profile name
   and which overhead layers (BLAKE3 hashing, dedup, classification,
   Merkle verify, RW mode, auto-turnover) were active at write time.
   `[version: u8 = 1][name_len: u8][name: name_len bytes][flags: u8]`;
   no Merkle slot. Byte-level layout:
   [bit-level/56-profile-descriptor.md](../bit-level/56-profile-descriptor.md),
2. dictionary section (optional, §5.13),
3. slab hints (optional, flag `0x0003`),
4. vault reference (optional, flag `0x0004`, §5.12),
5. delta linkage (optional) — MUST be the final section when present.

Placing slab hints before delta linkage keeps delta linkage the
manifest's tail, so readers that predate this section still find the
trailer's delta section with a tail-anchored probe and reproduce the
writer's root.

Slab hints carry **no Merkle slot** (§5.10 stays ten sections): two
manifests differing only in slab hints share the same root. Drop
integrity remains anchored by `BLAKE3(plaintext) == drop_id` and the
slab-index hash; hint integrity is out of scope for the root.

Byte-level layout: see [bit-level/49-slab-hints.md](../bit-level/49-slab-hints.md).
Section version 1: `[version: u8][entry_count: u32 LE][entry × N]`
where each entry is `[slab_id: 40 bytes][storage_class: u8][role: u8][slab_len: u64 LE][hint_len: u8][hint bytes]`.
Every `slab_id` MUST exist in the slab index (§5.4) or, for delta
images, be reachable through the overlay chain — layers re-emit hints
for base slabs their carried drops reference.

#### 5.12 Vault reference (optional, thin manifests)

A thin manifest belongs to a flat vault (shared slab namespace) and
carries an empty `slab_index` (§5.4, `entry_count = 0`) plus a
65-byte `VaultRef` trailer section naming `(vault_id, index_root)`,
declared with optional feature flag `0x0004` (`vault-ref`). Drops
referenced by the metadata blob resolve in O(1) through the vault's
`DropRegistry` rather than per-snapshot slab lists or O(depth) delta
chains.

Byte-level layout: see [bit-level/50-vault-ref.md](../bit-level/50-vault-ref.md).
Section version 1: `[version: u8 = 1][vault_id: 32 bytes][index_root: 32 bytes]`.

#### 5.13 Dictionary section (optional)

Trained compression dictionaries (currently ZSTD) that drop records
reference through `dict_id` (byte 48 of the drop record, §3.3). Each
entry is keyed by a `dict_id` (0..254) carried in its `class_id`
field; a drop whose `dict_id` equals that id and whose codec matches
`codec_id` is decompressed with the entry's dictionary bytes. The
section is an optional trailer member, emitted after the profile
descriptor and before slab hints, vault reference and delta linkage
(§5.11 trailer order). Writers emit it only when dictionary training
ran and paid for itself; dictionary-free images are byte-identical
(section absent, drop records unchanged).

Two wire versions exist; readers switch on the version byte.

- **Version 1 (inline).**
  `[version: u8 = 1][dict_count: u8]`, then per dictionary
  `[codec_id: u8][class_id: u8][dict_len: u32 LE][dict_data: dict_len]`.
  The dictionary bytes live in the manifest itself. Every existing
  image stays readable under this layout.
- **Version 2 (content-addressed).**
  `[version: u8 = 2][dict_count: u8]`, then per dictionary
  `[codec_id: u8][class_id: u8][drop_id: 32]` — **no inline bytes**.
  Each entry names a normal drop stored in a slab: its plaintext is
  the dictionary bytes, `DropId = BLAKE3(dictionary bytes)`, its
  representation is STORE, and its `dict_id` is `0xFF` (`NO_DICT`) so
  the drop decodes standalone. The dictionary drop dedups by `DropId`
  like any content and sorts into the slab stream like any other
  drop. Current writers emit version 2 only.

Unknown versions fail closed (`UnsupportedFeature`). A reader MUST
reject a version-1 dictionary longer than 1 MiB and any truncated
entry (`Corrupt` / `TooShort`).

**Commitment.** The dictionary section carries **no Merkle slot**
(§5.10 stays ten sections). In version 2 the dictionary bytes are
committed transitively through the root:

```
ManifestRoot → slab_index → SlabId → slab bytes
             → dictionary drop record → DropId → BLAKE3(dictionary bytes)
```

A reader resolving a version-2 entry through the loaded slab store
MUST verify `BLAKE3(plaintext) == drop_id` and fail closed (`Corrupt`)
on a mismatch, a missing drop, or a decode failure. Tampering the
dictionary bytes fails that check; swapping two entries' drop ids
makes dict-aided drops decode against the wrong dictionary, and their
own `DropId = BLAKE3(plaintext)` verification (§3.3) then fails. The
section itself is an index, not root-committed; the version-1 inline
layout remains readable but is no longer emitted.

Byte-level layout: see [bit-level/55-dictionary-section.md](../bit-level/55-dictionary-section.md).
Version 1: `[version: u8 = 1][dict_count: u8][codec_id: u8][class_id: u8][dict_len: u32 LE][dict_data: dict_len] × dict_count`.
Version 2: `[version: u8 = 2][dict_count: u8][codec_id: u8][class_id: u8][drop_id: 32] × dict_count`.
---
