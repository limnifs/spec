# Layer 3 — Bit-level layout

This directory is the **bit-level layer** of the LimniFS specification. It
is the source of truth a parser implementer reaches for when they need
to know exactly which byte goes where. Each file pins the wire layout
of one fixed-width type or section, down to the byte offset and bit
position.

Layer 3 is normative. Where Layer 2 (`wire-format/`) says "the slab
header contains a magic field", Layer 3 says "bytes 0..4 of every slab
are `0x4C 0x49 0x4D 0x31`". A reader implementing from Layer 3 alone
must produce a conformant parser.

## How to read Layer 3

Each file follows the same shape:

1. **Heading** — names the type and links back to its Layer 2 section.
2. **Total width** — exact size in bytes (or "variable" with the
   length-prefix rule).
3. **Byte-offset table** — one row per field, with offset, width, name,
   type, endianness, and notes. Field order is fixed.
4. **Bit-position diagram** — ASCII diagram of the byte stream with
   every field labelled, for visual cross-checking.
5. **Validation rules** — what readers MUST reject (bad magic, nonzero
   reserved, truncated input, etc.).
6. **Worked example** — a small concrete bytestring annotated
   field-by-field.

ASCII art is the primary notation; formal RFC-style byte layout is used
where it removes ambiguity. Cross-references are markdown links to the
owning Layer 2 section and to the relevant registry.

## File index

| File | Type | Source |
|---|---|---|
| [30-slab-header.md](30-slab-header.md) | 56-byte slab header (§3.2) | `wire-format/21-drop-store.md` |
| [31-drop-record.md](31-drop-record.md) | 50-byte drop record (§3.3) | `wire-format/21-drop-store.md` |
| [48-seekable-container.md](48-seekable-container.md) | seekable drop container (`flags` bit0) | `wire-format/21-drop-store.md` |
| [51-csv-xform-container.md](51-csv-xform-container.md) | csv-xform container, codec `0x25` (§3.3 drop payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [52-num-xform-container.md](52-num-xform-container.md) | num-xform container, codec `0x27` (§3.3 drop payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [53-pcm-xform-container.md](53-pcm-xform-container.md) | pcm-xform container, codec `0x28` (§3.3 drop payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [54-metadata-xform-container.md](54-metadata-xform-container.md) | metadata-xform container, codec `0x29` (§5.3 metadata reference payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [32-representation.md](32-representation.md) | 3-byte `Representation` triple (§2.2) | `01-glossary.md` |
| [35-manifest-header.md](35-manifest-header.md) | 16-byte manifest header (§5.1) | `wire-format/23-manifest.md` |
| [36-feature-flags.md](36-feature-flags.md) | feature flags section (§5.2) | `wire-format/23-manifest.md` |
| [37-locator-entry.md](37-locator-entry.md) | length-prefixed locator URI (§12) | `registries/12-locator.md` |
| [38-metadata-reference.md](38-metadata-reference.md) | metadata reference section (§5.3, v1 verbatim / v2 compressed payload) | `wire-format/23-manifest.md` |
| [39-slab-index.md](39-slab-index.md) | slab index section (§5.4) | `wire-format/23-manifest.md` |
| [40-history.md](40-history.md) | history section (§5.9) | `wire-format/23-manifest.md` |
| [43-ec-params.md](43-ec-params.md) | EC params section (§5.6) | `wire-format/23-manifest.md` |
| [44-dms-policy.md](44-dms-policy.md) | DMS policy section (§5.7) | `wire-format/23-manifest.md` |
| [45-delta-linkage.md](45-delta-linkage.md) | delta linkage section (§5.8) | `wire-format/23-manifest.md` |
| [46-merkle-root.md](46-merkle-root.md) | Merkle root construction (§5.10) | `wire-format/23-manifest.md` |
| [49-slab-hints.md](49-slab-hints.md) | slab hints section (§5.11, storage class / role / length / placement) | `wire-format/23-manifest.md` |
| [50-vault-ref.md](50-vault-ref.md) | thin-manifest vault reference (§5.12) | `wire-format/23-manifest.md` |
| [55-dictionary-section.md](55-dictionary-section.md) | dictionary section (§5.13, v1 inline / v2 content-addressed drop ids / v3 warm-start prefix sources) | `wire-format/23-manifest.md` |
| [56-profile-descriptor.md](56-profile-descriptor.md) | profile descriptor section (§5.11 trailer, write profile name + overhead flags) | `wire-format/23-manifest.md` |
| [57-text-xform-container.md](57-text-xform-container.md) | text-xform container, codec `0x32` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [58-xml-xform-container.md](58-xml-xform-container.md) | xml-xform container, codec `0x34` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [59-cross-group-prefix.md](59-cross-group-prefix.md) | cross-group prefix dictionaries: dictionary section v3, canonical prefix views, LZMA preset-dictionary streams (§5.13) | `wire-format/23-manifest.md` |
| [60-ml-xform-container.md](60-ml-xform-container.md) | ml-xform container (`MLF1`), codec `0x35` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [61-precomp-deflate-container.md](61-precomp-deflate-container.md) | precomp-deflate container (`PCD1`/`PCD2`), codec `0x36` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [62-precomp-jpeg-container.md](62-precomp-jpeg-container.md) | precomp-jpeg container (`PCJ1`/`PCJ2`/`PCJ3`), codec `0x37` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [63-ml-tensor-delta-container.md](63-ml-tensor-delta-container.md) | ml-tensor-delta container (`MTD1`), codec `0x39` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [64-precomp-deflate-lw-container.md](64-precomp-deflate-lw-container.md) | precomp-deflate-lw container (`PDL1`), codec `0x3A` (§3 drop store payload) | [`registries/11-codec.md`](../registries/11-codec.md) |
| [33-inode.md](33-inode.md) | inode record (§4.1) | `wire-format/22-metadata.md` |
| [34-directory-node.md](34-directory-node.md) | directory node (§4.2) leaf layout | `wire-format/22-metadata.md` |
| [47-metadata-blob.md](47-metadata-blob.md) | metadata blob (§4: inodes + dir nodes) | `wire-format/22-metadata.md` |
| 42-crypto-params.md | crypto params section (§5.5) | `wire-format/23-manifest.md` |
| 43-ec-params.md | EC params section (§5.6) | `wire-format/23-manifest.md` |
| 44-dms-policy.md | DMS policy section (§5.7) | `wire-format/23-manifest.md` |
| 45-delta-linkage.md | delta linkage section (§5.8) | `wire-format/23-manifest.md` |

Pinned codec container vectors for the experimental container codecs
(`0x35`–`0x37`) are in
[`appendices/C-codec-container-vectors.md`](../appendices/C-codec-container-vectors.md).

Files marked in the index but not yet present are tracked by the spec
restructure plan (`TODO.impl/01-spec/01-spec-restructure-plan.md`).
