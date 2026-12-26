# 38 — Metadata reference section (bit-level)

- **Source:** [§5.3 Metadata reference](../wire-format/23-manifest.md)
- **Total width:** variable — v1: `37 + locator_bytes + inline_metadata_len`;
  v2: `42 + locator_bytes + inline_metadata_len`
- **Alignment:** immediately follows the feature flags section (§5.2)
  in the manifest's section sequence.
- **Section versions:** `1` (uncompressed payload, per [pivot
  D3](https://github.com/limnifs/limnifs/blob/main/docs/superpowers/specs/2026-07-29-wire-format-pivot.md))
  and `2` (compressed payload; current writers).

The metadata reference tells the reader where to fetch the
filesystem metadata blob (Layer 2) and commits to that blob's
BLAKE3 hash. The Merkle root (§5.10) includes `H(metadata)` directly
so swapping the metadata blob invalidates the root.

For small images (≤ 1 MiB by default), the metadata blob MAY be
inlined into this section. For larger images, the blob is fetched
via one or more locator entries.

Readers switch on `section_version`. Version 1 carries the metadata
blob verbatim. Version 2 adds `uncompressed_len` and `codec` so the
on-wire payload — the inline bytes, or the external sidecar file the
locators name — may be compressed. `metadata_hash` is **always**
`BLAKE3` of the *uncompressed* blob in both versions. Any other
version fails closed (`UnsupportedFeature`).

## Section layout (v1)

```
+----------------------------------------------------+
| section_version     : u8   (= 1)                   |  offset 0
+----------------------------------------------------+
| metadata_hash       : 32 bytes (BLAKE3)            |  offset 1
+----------------------------------------------------+
| locator_count       : u32 LE                       |  offset 33
+----------------------------------------------------+
| locator_entries[]   : locator_count × LocatorEntry |  offset 37
+----------------------------------------------------+
| inline_metadata_len : u32 LE                       |  variable
+----------------------------------------------------+
| inline_metadata     : inline_metadata_len bytes    |  variable
+----------------------------------------------------+
```

Total width: `37 + Σ locator_entry_lengths + 4 + inline_metadata_len` bytes.

## Section layout (v2 — current writers)

```
+----------------------------------------------------+
| section_version     : u8   (= 2)                   |  offset 0
+----------------------------------------------------+
| metadata_hash       : 32 bytes (BLAKE3)            |  offset 1
+----------------------------------------------------+
| uncompressed_len    : u32 LE                       |  offset 33
+----------------------------------------------------+
| codec               : u8                           |  offset 37
+----------------------------------------------------+
| locator_count       : u32 LE                       |  offset 38
+----------------------------------------------------+
| locator_entries[]   : locator_count × LocatorEntry |  offset 42
+----------------------------------------------------+
| inline_metadata_len     : u32 LE                       |  variable
+----------------------------------------------------+
| inline_metadata         : inline_metadata_len bytes        |  variable
+----------------------------------------------------+
```

Total width: `42 + Σ locator_entry_lengths + 4 + inline_metadata_len` bytes.

`LocatorEntry` is `[length: u32 LE][uri bytes]` per
[37-locator-entry.md](37-locator-entry.md), identical in both versions.

## Field semantics

### section_version (offset 0, u8)

The layout version of this section: `1` or `2`. Bumped on
bump-incompatible changes to the section layout. Any other value is
`UnsupportedFeature`.

### metadata_hash (offset 1..33, 32 bytes)

`H(metadata) = BLAKE3(layer_2_metadata_blob)`. Readers MUST verify
that the fetched (or inlined) metadata blob hashes to exactly this
value; mismatch is `Corrupt`.

The hash commits to the metadata blob's bytes — independent of
codec, AEAD, or representation choices. Two images with the same
metadata blob have the same `metadata_hash`. In version 2 the hash
is computed over the **decompressed** blob, never the on-wire
(compressed) payload.

### uncompressed_len (v2 only, offset 33..37, u32 LE)

Byte length of the uncompressed metadata blob. Readers MUST check
that the decoded payload has exactly this length; mismatch is
`Corrupt`. For `codec = 0x00` (store) it equals the on-wire payload
length.

### codec (v2 only, offset 37, u8)

Codec id ([registries/11-codec.md](../registries/11-codec.md)) the
on-wire payload is encoded with, as one standalone codec stream.
`0x00` (store) means the payload is the metadata blob verbatim —
writers emit `0x00` when compression does not shrink the blob;
current writers otherwise default to Brotli (`0x04`). A reader that
does not know the codec fails closed (`UnsupportedFeature`).

### locator_count (offset 33 in v1, offset 38 in v2, u32 LE)

Number of locator entries that follow. MAY be `0` when the inline
length is `> 0`. Otherwise MUST be `>= 1` — a metadata reference
with no locators and no inline blob is unreachable and `Corrupt`.

Locator racing (§I9): when `locator_count > 1`, readers fetch from
all in parallel; first successful bytes win.

### locator_entries (v1 offset 37.., v2 offset 42.., variable)

`locator_count` consecutive `LocatorEntry` records per
[37-locator-entry.md](37-locator-entry.md). Each entry is a
length-prefixed URI in the `scheme ":" scheme_specific_part` form.

When the metadata blob is inlined, `locator_count` MAY be `0` or
MAY include alternative non-inline locators (e.g., a cache hit).
Readers prefer the inline blob when present. In version 2 the file a
locator names holds the encoded payload (as `codec` says), not the
uncompressed blob.

### inline_metadata_len (variable offset, u32 LE)

Byte length of the inlined payload that follows. `0` when the
metadata is not inlined; positive when it is. Default ceiling `1 MiB`
(configurable via the manifest's parameters section, when that
section exists in a later spec revision) — in version 2 the ceiling
bounds this **on-wire** length (the compressed payload), not
`uncompressed_len`.

### inline_metadata (variable offset)

- **v1:** the metadata blob itself, byte-for-byte what
  `metadata_hash` commits to.
- **v2:** the payload encoded with `codec`. Readers decode it to
  exactly `uncompressed_len` bytes and verify
  `BLAKE3(decoded) == metadata_hash`.

Readers verify the hash before parsing the metadata's contents.

## Validation rules

A metadata reference section is valid iff:

1. At least 37 bytes (v1) or 42 bytes (v2) are available for the
   fixed prefix.
2. `section_version` is `1` or `2`. Other versions:
   `UnsupportedFeature`.
3. `locator_count` and the inline length together provide at least
   one source for the metadata blob: `locator_count >= 1` OR inline
   length `> 0`. Otherwise: `Corrupt` (metadata unreachable).
4. Each locator entry is individually valid per
   [37-locator-entry.md](37-locator-entry.md) rule set.
5. Inline length `<= configured_ceiling` (default 1 MiB). Otherwise:
   `Corrupt`.
6. Version 2 only: `codec` MUST be a codec id the reader knows
   (otherwise `UnsupportedFeature`), and decoding the payload (inline
   bytes, or the fetched external payload) MUST yield exactly
   `uncompressed_len` bytes (otherwise `Corrupt`).
7. When the metadata blob is present (inlined, or fetched through a
   locator), `BLAKE3(uncompressed blob) == metadata_hash`. Otherwise:
   `Corrupt`. (This rule runs after the section is parsed; the parser
   proper only checks the structural rules 1–6.)

## Worked examples

### v1 — external metadata, single file locator

A small image whose metadata blob lives at
`file:///var/lib/limnifs/metadata.bin`:

```
01                                                  section_version = 1
DE AD BE EF ... 32 bytes total                       metadata_hash
01 00 00 00                                          locator_count = 1
1F 00 00 00                                          locator entry length = 31
66 69 6C 65 3A 2F 2F 2F 76 61 72 ... 31 bytes        "file:///var/lib/..."
00 00 00 00                                          inline_metadata_len = 0
                                                     (no inline bytes)
```

Total: 1 + 32 + 4 + 4 + 31 + 4 = 76 bytes.

### v1 — inlined metadata

A small image with the metadata blob inlined (1024 bytes):

```
01                                                  section_version = 1
12 34 56 ... 32 bytes total                          metadata_hash
00 00 00 00                                          locator_count = 0
00 04 00 00                                          inline_metadata_len = 1024
[1024 bytes of metadata]                             inline_metadata
```

Total: 1 + 32 + 4 + 4 + 1024 = 1065 bytes. Reader verifies
`BLAKE3(inline_metadata) == metadata_hash`.

### v1 — mirrored metadata with inline fallback

A medium image mirrored to HTTPS and S3, with an inline fallback:

```
01                                                  section_version = 1
[32 bytes metadata_hash]
02 00 00 00                                          locator_count = 2
[https locator entry]
[s3 locator entry]
00 10 00 00                                          inline_metadata_len = 4096
[4096 bytes inline_metadata]
```

Reader races the two locators; if both fail, falls back to inline.

### v2 — inlined compressed metadata

A 4096-byte metadata blob whose Brotli stream is 600 bytes, inlined:

```
02                                                  section_version = 2
12 34 56 ... 32 bytes total                          metadata_hash = BLAKE3(uncompressed blob)
00 10 00 00                                          uncompressed_len = 4096
04                                                  codec = 0x04 (brotli)
00 00 00 00                                          locator_count = 0
58 02 00 00                                          inline_metadata_len = 600
[600 bytes brotli stream]                            inline_metadata
```

Total: 1 + 32 + 4 + 1 + 4 + 4 + 600 = 646 bytes. The reader decodes
the Brotli stream to 4096 bytes, checks the length, then verifies
`BLAKE3(decoded) == metadata_hash`.

### v2 — external compressed sidecar

An 8192-byte metadata blob stored as a Brotli sidecar:

```
02                                                  section_version = 2
DE AD BE EF ... 32 bytes total                       metadata_hash
00 20 00 00                                          uncompressed_len = 8192
04                                                  codec = 0x04 (brotli)
01 00 00 00                                          locator_count = 1
1A 00 00 00                                          locator entry length = 26
66 69 6C 65 3A 6D 65 ... 26 bytes                     "file:metadata-<hash8>.bin"
00 00 00 00                                          inline_metadata_len = 0
```

Total: 1 + 32 + 4 + 1 + 4 + 4 + 26 + 4 = 76 bytes. The sidecar file
holds the Brotli stream; the reader decodes it to 8192 bytes and
verifies the hash.

## Cross-references

- [§5.3 Metadata reference](../wire-format/23-manifest.md) —
  semantic description.
- [37-locator-entry.md](37-locator-entry.md) — locator entry layout.
- [registries/11-codec.md](../registries/11-codec.md) — codec ids
  (`0x00` store, `0x04` brotli, `0x29` metadata-xform).
- [54-metadata-xform-container.md](54-metadata-xform-container.md) —
  the metadata-xform payload codec.
- [§5.10 Merkle root](../wire-format/23-manifest.md) — how
  `metadata_hash` participates in the root.
- [§I2 (architecture)](https://github.com/limnifs/limnifs/blob/main/TODO.impl/00-architecture/00-overview.md)
  — drop source / locator racing.
- [§14 Feature-flag registry](../registries/14-feature-flags.md) —
  flags that govern optional sections (EC §5.6, DMS §5.7, etc.).
