# 56 — Profile descriptor section (bit-level)

- **Source:** [§5.11 Trailer order](../wire-format/23-manifest.md)
  (first member of the manifest's optional trailer).
- **Total width:** variable — `3 + name_len` bytes (`name_len` in
  `0..=64`).
- **Alignment:** optional trailer section of the manifest, emitted
  after history and before the dictionary section, slab hints, vault
  reference and delta linkage (spec §5.11 trailer order). Delta
  linkage MUST stay the final section when present.
- **Section versions:** `1`.

The profile descriptor records which write profile was used and
which overhead layers were active at write time — BLAKE3 hashing,
cross-file dedup, content classification, integrity verification,
RW mode, auto-turnover — so any reader can handle the image
correctly regardless of the profile or optimizations the writer
used. It carries **no Merkle slot** (§5.10 stays ten sections): two
manifests differing only in the profile descriptor share a root.
The flags are advice, not commitments; the feature flags section
(§5.2) and the sections themselves remain authoritative.

Writers emit the section only when a profile name was selected;
profile-less images are byte-identical with the section absent.

## Section layout (version 1)

```
+----------------------------------------------------+
| section_version : u8   (= 1)                       |  offset 0
+----------------------------------------------------+
| name_len        : u8                               |  offset 1
+----------------------------------------------------+
| name            : name_len bytes, UTF-8            |  offset 2
+----------------------------------------------------+
| flags           : u8                               |  offset 2 + name_len
+----------------------------------------------------+
```

Total width: `3 + name_len` bytes.

## Field semantics

### section_version (offset 0, u8)

The layout version of this section. Currently `1`. Any other value
fails closed (`UnsupportedFeature`).

### name_len (offset 1, u8)

Byte length of the profile name that follows, `0..=64`. `0` means
the descriptor is unnamed (no name bytes follow; `flags` is at
offset 2). A value above `64` is `Corrupt`.

### name (offset 2, name_len bytes)

The profile name as UTF-8 (e.g. `balanced`, `max-ratio`, `web`,
`archive`, `embedded`). Free-form: readers MUST NOT derive behavior
from the name; the `flags` bits carry the machine-readable state.
Invalid UTF-8 is `Corrupt`.

### flags (offset 2 + name_len, u8)

Bit set of the overhead layers that were active at write time:

| bit | mask | meaning when set |
|---|---|---|
| 0 | `0x01` | BLAKE3 hashing enabled (drop ids are content-addressed) |
| 1 | `0x02` | cross-file dedup enabled |
| 2 | `0x04` | content classification enabled |
| 3 | `0x08` | integrity verification (Merkle root) enabled |
| 4 | `0x10` | RW mode (vs read-only) |
| 5 | `0x20` | auto-turnover enabled |
| 6–7 | `0xC0` | reserved, MUST be `0` |

Reserved bits are not validated by current readers (the section is
advisory); writers MUST emit them clear.

## Validation rules

A profile descriptor section is valid iff:

1. At least 3 bytes are available (`version`, `name_len`, `flags`
   when unnamed).
2. `section_version == 1`. Other versions: `UnsupportedFeature`.
3. `name_len <= 64` and `name_len` more bytes are available before
   `flags`. Otherwise: `Corrupt`.
4. `name` is valid UTF-8. Otherwise: `Corrupt`.
5. Trailer probing: the section is not self-describing and carries
   no Merkle slot, so a reader locates it by probing the trailer in
   writer order (profile descriptor → dictionary section), on a
   fresh cursor per probe. A version-1 inline dictionary section
   can begin with the same byte pattern as a profile descriptor
   (both open `version = 1` + a small count/length); a reader MAY
   probe both offsets and keep the interpretation that consumes the
   most bytes. The strict slab-hints probe and the flag-gated vault
   reference are checked independently of this probe.

## Worked example

The `web` profile with dedup, classification, BLAKE3 hashing and
Merkle verification active, read-only, no auto-turnover:

```
01                                                  section_version = 1
03                                                  name_len = 3
77 65 62                                            name = "web"
0F                                                  flags = 0x0F (blake3 | dedup | classify | verify)
```

Total: 1 + 1 + 3 + 1 = 6 bytes.

An unnamed descriptor for an RW image with auto-turnover:

```
01                                                  section_version = 1
00                                                  name_len = 0
3F                                                  flags = 0x3F (all six layers)
```

Total: 3 bytes.

## Cross-references

- [§5.11 Slab hints / trailer order](../wire-format/23-manifest.md)
  — the fixed trailer order this section heads.
- [55-dictionary-section.md](55-dictionary-section.md) — the next
  trailer member; its validation rule 7 describes the shared probe.
- [46-merkle-root.md](46-merkle-root.md) — the ten root-committed
  sections this section is not part of.
