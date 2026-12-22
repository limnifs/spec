### 17. Versioning policy

This section is normative.

#### 17.1 Per-layer versions

Three independent version numbers in the manifest header (§5.1):

- `drop_store_version`
- `metadata_version`
- `manifest_version`

Each starts at `1` for spec v0.1. Bump-incompatible changes (wire
format breaking) increment the corresponding version. The spec
reserves version `0` for "version not set" — readers MUST reject
version `0`.

#### 17.2 Compatibility rules

A reader declaring support for spec vX.Y MUST accept any image whose:

- `drop_store_version ≤ drop_store_max` (per-reader limit)
- `metadata_version ≤ metadata_max`
- `manifest_version ≤ manifest_max`

If any version exceeds the reader's limit, the reader returns
`UnsupportedVersion { layer, version, max }`.

#### 17.3 Feature flags vs versions

Feature flags negotiate POST-version capabilities. A reader
implementing spec v1.0 might not implement the `solid-blocks-v2`
flag; it sees the flag as `optional`-unknown and falls back to
per-slab windows (§20.1).

A version bump means a wire-format breaking change. A new feature
flag means a new optional capability. The two mechanisms are
independent — never conflate them.

#### 17.4 Deprecation

IDs and field offsets are NEVER reused. Deprecation = new field +
tombstone flag. Historical images with deprecated fields MUST remain
readable.

#### 17.5 Release versions and when the wire format may change

Releases are versioned as `MAJOR.MINOR.PATCH`. Wire-format stability
is stricter than the SemVer minimum because every released reader is
a live decoder of images already in the field:

- **Patch (`X.Y.Z → X.Y.Z+1`) and minor (`X.Y → X.Y+1`) releases MUST
  NOT change the bytes or interpretation of the default writer
  output.** The default writer output of any release MUST remain
  readable (verify, list, byte-exact extract) by every previously
  released reader inside the readability window (§17.8). A new
  format-affecting capability may land in a patch or minor release
  only as an opt-in path (a configuration knob that defaults to off
  and/or an optional feature flag, §17.6) — never as the default.
- **Major releases (`X+1.0.0`; and the `0.x → 1.0` transition)** are
  the only releases that may change the default writer output, bump a
  header layer version (§17.1), or retire support for a deprecated
  wire construct at the end of the readability window (§17.8). Even in
  a major release, old images remain readable within the window and
  IDs/offsets are never reused (§17.4).

A header layer-version bump (`drop_store_version`, `metadata_version`,
`manifest_version`) is a wire-format break by definition (§17.1,
§17.2): readers reject versions above their per-layer maximum. A bump
is therefore not a mechanism for shipping a new default inside a patch
or minor release; it belongs to a major release (or to an explicitly
opt-in experimental path). Within a line, the writer MUST continue to
emit the layer version that every released reader of that line
accepts.

#### 17.6 Reader/writer compatibility contract

The central invariant:

> **The default writer output of every release MUST be readable by
> every released reader.**

Concretely:

- **Writer default** — a default `limni limn` / `write_directory`
  invocation MUST emit only wire constructs that readers inside the
  readability window (§17.8) understand: header layer versions ≤ their
  maxima, the released container/footer versions, and registered flags
  that are optional or that the reader implements. Changing the
  default output requires a major release (§17.5).
- **Format-affecting changes are opt-in** — a change that alters bytes,
  section layout, container/footer versions, codec IDs, default
  codecs, or field meaning is format-affecting. It MUST be either
  (a) gated by a configuration knob whose default is off (and, where
  the format provides a flag, accompanied by an optional feature flag),
  or (b) carried by a header/section version bump in a major release
  (§17.1, §17.5). Enabling an opt-in feature changes the compatibility
  contract for that image: its readers are the readers that implement
  the feature.
- **Readers** — a reader MUST accept every image whose layer versions
  are ≤ its per-layer maxima (§17.2), whose required flags it
  recognizes (§18.1), and whose construct versions it implements. A
  reader MUST reject unknown required flags, unknown required section
  versions, and unsupported required capabilities with a structured
  error (`UnsupportedFeature` / `UnsupportedVersion`) — never guess
  or misparse. Unknown optional flags are ignored (§18.2).

Format-affecting changes include, non-exhaustively: manifest header
fields or reserved-bit usage; any section's byte layout or version;
insertion or reordering of mandatory sections; optional trailer
sections that an older reader cannot skip safely (placement must keep
older probes working, e.g. delta linkage stays the final section);
drop-record or slab-header layout; container/footer versions (LMSK,
xform containers); codec, AEAD, locator, or feature-flag registry
additions emitted by the default path; changed meaning of an existing
field or ID. Compression tuning that produces different bytes at the
same codec ID is not format-affecting provided every reader decodes
both.

#### 17.7 Feature flags vs versions: declaration and negotiation

Feature flags negotiate post-version capabilities; layer/section
versions mark incompatible layout changes. The two mechanisms are
independent — never conflate them (§17.3).

- **Declaration** — the manifest feature-flags section (§5.2) lists
  `(flag_id, required)` entries referencing the registry (§14). The
  writer MUST declare every non-mandatory capability the image relies
  on and MUST set `required = 1` only when the image cannot be read
  correctly without support for that flag. Advisory or ignorable
  capabilities MUST be declared optional (`required = 0`).
- **Negotiation on open** — a reader's known-flag set is the set of
  IDs in the §14 registry at the spec revision it implements. For
  every entry on open: a required flag whose ID is unknown returns
  `UnsupportedFeature(flag_id)` and refuses the image (§18.1); an
  unknown optional flag is ignored and reading proceeds as if it were
  absent (§18.2). Conformance vectors (§19.1) pin both directions.
- **Adding a capability** — add a registry row (starting
  `experimental`, promoted to `standard` once proven) and emit it
  optional; never change the meaning of an existing flag ID. A flag
  alone cannot change the layout of existing bytes; if it does, it
  MUST be paired with a version bump and shipped opt-in (§17.6).
- **Unknown registry rows in other registries** follow §18.3: AEAD and
  codec make the image unreadable; an unknown locator scheme makes
  that slab unreadable; an unknown classifier is ignored.

#### 17.8 Deprecation and readability window

- **Old images stay readable.** A released wire construct — header
  layer version, section version, footer/container version, codec ID,
  AEAD ID, locator scheme, feature flag — MUST remain readable for the
  entire readability window. The window covers every release back to
  and including the oldest reader pinned by the cross-version gate
  (§17.9; currently `0.3.66`), and once 1.0 ships, the current and
  previous major versions.
- **Deprecation is additive.** Deprecation = registry `status =
  deprecated` plus, for fields, a new field and a tombstone flag
  (§17.4). IDs and field offsets are NEVER reused — not after
  deprecation, not in a new major version, not for a different
  meaning. Historical images with deprecated fields MUST remain
  readable.
- **Retirement** — support may be retired only in a major release
  after the readability window closes, with a spec amendment and an
  explicit change to the cross-version gate's pinned reader set
  (§17.9). A retiring reader MUST reject the retired construct with a
  structured error, never misparse it.
- Deprecation never deletes a registry row (§9.1).

#### 17.9 Cross-version reader gate

The enforcement mechanism for §17.6 is
`.github/workflows/cross-version.yml` in `limnifs/limnifs`:

- **What it writes** — the current `limni` release binary (shipped
  feature set `tar,sparse-index,xattr`) writes a tree containing drops
  > 1 MiB (the LMSK seekable-emission threshold) with
  `limni limn --profile balanced` — the default writer path.
- **What it asserts** — each pinned previous-release binary (fetched
  from GitHub Releases) verifies and extracts the image, and the
  extracted tree is compared byte-for-byte (`diff -r`) with the
  source. A failure blocks the PR.
- **Pinned readers** — currently `0.3.66` (the last release before
  LMSK v2; the reader that failed in #457) and `0.3.87` (the release
  before the gate landed). The pin list is the executable definition
  of the readability window's lower bound (§17.8).
- **Adding a reader** — when a release ships and becomes the new
  "previous release" for a format-affecting change, add its binary tag
  to the gate in the same PR as the change (or in the release PR that
  makes it current). Pinning the immediately preceding release keeps
  coverage continuous.
- **Retiring a reader** — only when the readability window closes
  (major release) or by explicit spec amendment; the retiring PR MUST
  state why the dropped reader is outside the window. Readers MUST
  NOT be dropped to make a failing gate pass.
- **Scope limits** — the gate covers the **default** writer output
  only. Opt-in formats (`defaults.seekable_v2`, vault snapshots,
  EC/DMS, non-default profiles, raised external-metadata thresholds)
  are outside the default contract and rely on their own compatibility
  tests. The gate is a regression tripwire, not a substitute for
  §17.5–§17.8.

#### 17.10 Changelog and compatibility note

Every PR that changes bytes written, reader acceptance, a registry
row, or a section version MUST carry:

1. **A spec change** in this repository updating the affected
   section(s) and registry (§9.2) — landed before or with the code.
2. **A CHANGELOG entry** in `limnifs/limnifs` under the release that
   ships it, stating the compatibility impact explicitly: what
   changed on the wire, which layer/section/flag is involved, whether
   the default writer output changed (it may not in a patch/minor —
   §17.5), the opt-in knob and its default, and the effect on older
   readers. Use the `Compatibility:` label in the entry.
3. **Tests** — conformance vectors / unit tests for the new bytes or
   rejection; and for any change touching the default writer path, the
   cross-version gate (§17.9) MUST pass without widening the pinned
   reader set.

A PR that cannot fill in the compatibility note is not ready to merge.
The CHANGELOG entry is also the release-note source, so downstream
consumers see the guarantee at a glance.

#### 17.11 Worked example: LMSK v2 made the default (#457)

The seekable drop container (`bit-level/48-seekable-container.md`)
has a back-to-front footer: LMSK v1 (8 B/frame) and LMSK v2
(40 B/frame with per-frame BLAKE3 commitments, added for
frame-auditable vault drops, #361). A reader decodes the footer's
`version`; a reader that only knows v1 fails the drop.

- **What happened** — in v0.3.67 the writer began emitting LMSK v2
  unconditionally for drops > 1 MiB. No header layer version changed
  and no feature flag was added, so readers ≤ 0.3.66 encountered an
  unknown footer version and could not decode those drops (silent
  0.3.x break, reported via the tebako consumer).
- **What violated this policy** — making a new container version the
  **default** writer output in a patch release is a format-affecting
  default change (§17.5, §17.6); it must be opt-in or wait for a major
  release.
- **The fix (v0.3.89)** — the default writer emits LMSK v1 again.
  LMSK v2 is opt-in via `defaults.seekable_v2` (default `false`,
  `false` in every built-in profile); vault snapshots set it `true`
  themselves because their drops need frame-auditable commitments.
  The spec (`bit-level/48`) records v1 as the writer default and v2
  as opt-in. The cross-version reader gate (§17.9) was added with
  pinned readers `0.3.66` and `0.3.87`, and the CHANGELOG entry names
  the compatibility impact explicitly (§17.10).
- **Under this policy going forward** — LMSK v2 remains legal as an
  opt-in capability. Flipping it to the default is a major-release
  decision, taken only once the readability window (§17.8) no longer
  includes readers that cannot decode v2.
