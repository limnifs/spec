# 60 — ml-xform container (codec `0x35`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x35`)
**Decoded payload:** the drop's plaintext (the original model-container file), byte-exact
**Total width:** `13 + len(xz stream)`

## Purpose

Model checkpoints are distributed in several container formats that
interleave the same tensor payloads differently: `safetensors` (JSON
header plus one contiguous data buffer), PyTorch's zip serialization
(`data.pkl` plus raw `data/<key>` storage entries), and TensorFlow's
HDF5 checkpoints (`tf_model.h5`: object headers and dataset payloads).
Two serializations of the same weights therefore share few
content-defined chunk boundaries even though every tensor payload is
byte-identical (or axis-reversed) once normalized.

`ml-xform` is a self-describing, **lossless** container-aware
transform: it parses the container, extracts its tensors, and emits
them as a **canonical tensor stream** — sorted by `(name, shape,
dtype)` with one uniform row-major layout, byte order and naming
convention — followed by a reconstruction section that describes where
each tensor's bytes lived in the original file and which literal bytes
sat between them. The same weights in different containers produce
byte-identical canonical tensor streams. Decompression reconstructs the
**exact** original container bytes, so drop identity
(`BLAKE3(plaintext)`) is unchanged.

Anything that does not parse is stored verbatim in `mode 1` (raw): the
input bytes inside the same container, so every input round-trips
byte-exactly.

## Container `MLF1`

| Offset | Width | Field         | Type     | Notes                                                          |
|-------:|------:|---------------|----------|----------------------------------------------------------------|
| 0      | 4     | magic         | ASCII    | `0x4D 0x4C 0x46 0x31` (`MLF1`)                                 |
| 4      | 1     | mode          | `u8`     | `0` = canonical payload, `1` = raw payload                     |
| 5      | 4     | plaintext_len | `u32` LE | byte length of the reconstructed plaintext                     |
| 9      | 4     | payload_len   | `u32` LE | **uncompressed** byte length of the transformed payload        |
| 13     | …     | payload_xz    | bytes    | XZ stream decoding to exactly `payload_len` bytes              |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'MLF1' | md | plain_l | pay_l   |  xz stream (payload)             |
 +--------+----+---------+---------+------------------------ ... -----+
```

`plaintext_len` MUST equal the drop record's `plaintext_len`. The XZ
stream occupies the rest of the codec payload (`bytes 13..end`); it is
an ordinary XZ (`0x03`) stream and MUST decode to exactly `payload_len`
bytes. There is no checksum, trailer, or payload version field; the
magic is the only format discriminator.

### mode 1 — raw payload

The XZ plaintext is the original plaintext, byte for byte.
`payload_len` MUST equal `plaintext_len`.

### mode 0 — canonical payload

After the XZ layer, the payload is the canonical tensor stream followed
by the reconstruction section. Every integer is **fixed-width little
endian**; there are no varints in this payload and no alignment or
padding between fields.

#### Canonical tensor stream

| Width | Field | Notes |
|---:|---|---|
| `u32` LE | `tensor_count` | MUST be `<= 1,048,576` and `<= payload_len / 8 + 1` |
| repeated `tensor_count` times, in canonical order (below) | tensor entry | |

A tensor entry is:

| Width | Field | Notes |
|---:|---|---|
| `u16` LE | `name_len` | MUST be `1..=4096` |
| `name_len` | `name` | UTF-8 bytes, no terminator; canonical dotted name |
| `u8` | `dtype` | dtype code, table below |
| `u8` | `rank` | MUST be `<= 32` |
| `rank × u64` LE | `dims` | canonical row-major shape; `rank` MAY be 0 |
| `u64` LE | `payload_len` | MUST equal `product(dims) × elem_size(dtype)` |
| `payload_len` | `payload` | canonical tensor bytes (row-major, little-endian elements) |

The canonical tensor stream ends immediately after the last tensor's
payload bytes; it is a pure function of the tensor set (`limnifs_core::
codec::transform_ml::canonical_tensor_stream`).

**Canonical order.** Tensors are sorted ascending by:

1. `name` — raw bytewise lexicographic comparison of the name bytes;
2. `shape` — element-wise `u64` lexicographic comparison of `dims`
   (a shorter prefix sorts first);
3. `dtype` — ascending by dtype code (the wire value below).

Two tensors with the same `(name, shape, dtype)` triple are a writer
error: the writer treats the container as unparseable and falls back to
`mode 1`. The reference decoder reads tensors in stream order and does
not require sorted order or reject duplicate triples.

**Dtype codes** (stable wire values; element size in bytes):

| Code | Dtype | Elem size | Code | Dtype | Elem size |
|---:|---|---:|---:|---|---:|
| 0 | F32 | 4 | 7 | I8 | 1 |
| 1 | F16 | 2 | 8 | U8 | 1 |
| 2 | BF16 | 2 | 9 | U16 | 2 |
| 3 | F64 | 8 | 10 | U32 | 4 |
| 4 | I64 | 8 | 11 | U64 | 8 |
| 5 | I32 | 4 | 12 | BOOL | 1 |
| 6 | I16 | 2 | | | |

Codes `13..=255` are invalid.

#### Reconstruction section

Immediately after the canonical tensor stream:

| Width | Field | Notes |
|---:|---|---|
| `u8` | `format` | `1` = safetensors, `2` = PyTorch zip, `3` = HDF5 |
| `u32` LE | `literal_len` | byte length of the literal blob |
| `literal_len` | `literals` | all non-tensor byte ranges of the original file, in file order |
| `u32` LE | `segment_count` | MUST be `<= payload_len / 9 + 1` |
| repeated `segment_count` times | segment entry | covers the original file from byte 0 |

A segment entry is:

| Width | Field | Notes |
|---:|---|---|
| `u8` | `kind` | `0` = literal, `1` = tensor; no other value is valid |
| `u64` LE | `len` | byte length of this segment in the original file |
| kind 0 | `u64` LE `literal_offset` | byte offset into the literal blob |
| kind 1 | `u32` LE `tensor_index`, `u8` `layout` | index into the (sorted) tensor table; layout `0` = direct, `1` = reverse-axes |

**Layout `reverse_axes`.** `layout = 1` records that the original
container stored the tensor with reversed axis order relative to the
canonical shape (the TensorFlow/Keras `kernel` convention). For a tensor
of rank `r` with canonical shape `(d0, …, d{r−1})`, the original
payload's element at source multi-index `(i0, …, i{r−1})` is the
canonical element at reversed multi-index `(i{r−1}, …, i0)`; the original
shape is `(d{r−1}, …, d0)`. Rank ≤ 1 is the identity, rank 2 is a
transpose, rank 3 maps `(d0, d1, d2)` to `(d2, d1, d0)`. The operation
is an involution: applying it to the canonical payload with the
canonical shape recovers the original bytes.

The canonical payload is `tensor_count` plus the tensor entries plus
the reconstruction section. The reference encoder emits no bytes after
the last segment; the reference decoder does not require that the
decompressed payload be fully consumed (trailing bytes after the last
segment are accepted and ignored).

#### Reconstruction

To decode a `mode 0` payload with expected plaintext length
`plaintext_len`:

1. Parse `tensor_count` and the tensor entries (bounds checks below).
2. Parse `format`, the literal blob, and the segment entries; sum
   `len` with checked arithmetic and require the sum to equal
   `plaintext_len` **before** allocating the output.
3. Allocate an output of `plaintext_len` bytes and process segments
   in order:
   - `kind 0`: require `literal_offset + len` within the literal blob;
     append `literals[literal_offset .. literal_offset + len]`.
   - `kind 1`: require `tensor_index < tensor_count` and the referenced
     tensor's `payload_len` to equal the segment's `len`; append the
     tensor payload (layout `0`), or its axis-reversed form (layout `1`;
     the result MUST again have length `len`).
   - After every segment the output MUST NOT exceed `plaintext_len`.
4. The final output length MUST equal `plaintext_len`.

The canonical writer produces segments that tile `[0, plaintext_len)`
exactly in file order, with the literal blob holding the gaps in file
order and no unreferenced tensors; a reader accepts any segment table
that satisfies the checks above (segments need not be sorted, a tensor
may be referenced zero, one, or more times, and literal ranges may be
arbitrary and overlapping).

## Writer rules (informative)

- **Mode selection.** The writer emits `mode 0` when the input parses as
  a supported container and yields a non-empty canonical payload (no
  duplicate `(name, shape, dtype)` triples); otherwise it emits
  `mode 1` with the original bytes. There is no size comparison at this
  layer: a parseable container always takes `mode 0`, and the profile's
  drop selection compares the resulting container with the general
  whole-file baseline and keeps the smaller representation (ties keep
  the baseline). The codec has no knobs of its own; the profile's XZ
  tunables apply only to the inner XZ stream and never change the
  payload bytes.
- **Structure before compression.** The payload is assembled first and
  compressed with the profile's XZ stream; `payload_len` is the
  uncompressed payload length and is recorded from the assembled
  payload.
- **Parser acceptance and limits.** All parsers treat the input as
  untrusted: bounds-checked reads, counts capped (`MAX_TENSORS`
  1,048,576, `rank <= 32`, `name_len <= 4096`), and structural
  recursion depth- and cycle-bounded. Any anomaly makes the whole file
  fall back to `mode 1`.
  - **safetensors (`format 1`):** 8-byte LE header length (2..=64 MiB),
    a single JSON object at offset 8 (byte 8 is `{`) naming the data
    section start `8 + header_len`; `__metadata__` is ignored; every
    other key is a tensor with a supported dtype string (the 13 names
    above), a shape of `<= 32` non-negative integer dims, and
    `data_offsets = [begin, end]` with `begin <= end`, `end − begin`
    equal to `product(shape) × elem_size`, and both offsets within the
    data section. Names are the JSON keys verbatim; layout is `0`.
  - **PyTorch zip (`format 2`):** stored (uncompressed) ZIP entries
    (`method 0`, `comp_size == uncomp_size`), parsed from the central
    directory; `data.pkl` (the entry whose name ends in `data.pkl`; the
    prefix before that suffix names the storage entries) is evaluated
    by a restricted pickle VM covering the opcodes standard `torch.save`
    state dicts use (`_rebuild_tensor_v2`, `_rebuild_parameter`,
    `collections.OrderedDict`, persistent ids `('storage', <StorageType>,
    key, device, numel)`). Tensor names are the state-dict string keys;
    dtype comes from the storage class: FloatStorage→F32,
    HalfStorage→F16, BFloat16Storage→BF16, DoubleStorage→F64,
    LongStorage→I64, IntStorage→I32, ShortStorage→I16, CharStorage→I8,
    ByteStorage→U8, BoolStorage→BOOL. An optional `byteorder` entry must
    say `little`. Views must be row-major contiguous with a non-negative
    element offset; byte extents must be disjoint and in range. Storage
    payloads are the `data/<key>` entries. Layout is `0`.
  - **HDF5 (`format 3`):** superblock v0/v1 (8-byte offsets and
    lengths, base address 0), version-1 object headers with `0x10`
    continuation messages, old-style symbol-table groups (level-0
    `TREE` B-tree → `SNOD` → `HEAP` local-heap names) and datasets with
    contiguous (layout class 1) or compact (class 0) storage and
    little-endian float (`F16`/`F32`/`F64`) or fixed-point
    (`I8`/`U8`/`I16`/`U16`/`I32`/`U32`/`I64`/`U64`) datatypes.
    Unsupported datasets (v2/v3 superblock, chunked/other layout,
    big-endian, other datatype classes) and group subtrees that do not
    parse are left as literal bytes, so the file still round-trips
    exactly. A file with no parseable dataset falls back to `mode 1`.
    Dataset names are normalized before canonical sorting:

    | HDF5 dataset path suffix | Canonical name | Layout |
    |---|---|---|
    | `/model/<hub>/model/<rest>/kernel:0` | `model.<rest>.weight` | `1` (reverse axes) |
    | `/model/<hub>/model/<rest>/gamma:0` | `model.<rest>.weight` | `0` |
    | `/model/<hub>/model/<rest>/embeddings:0` | `model.<rest>.weight` | `0` |
    | `/model/<hub>/model/<rest>/beta:0` | `model.<rest>.bias` | `0` |
    | `/model/<hub>/model/<rest>/bias:0` | `model.<rest>.bias` | `0` |
    | `/model/<hub>/model/<rest>/weight:0` | `model.<rest>.weight` | `0` |

    A trailing `:0` is stripped from the last path component; `kernel`,
    `gamma`, `embeddings` map to leaf `weight`, `beta` to `bias`, and any
    other leaf is kept verbatim. Paths under `/model/<hub>/model/` drop
    those first three path components and are prefixed `model.`; all
    other paths are all components joined with `.` (so a
    `layers.0`-style component stays intact). Only `kernel` datasets are
    axis-reversed.
- **Writer integration.** The built-in `ml-model` categorizer
  recognizes model containers (`transform_ml::recognize`) for files of
  at least 4 KiB (and at most the profile's `max_drop_size` and the
  64 MiB whole-file ceiling) and routes them to `ml-xform` as
  whole-file drops.

## Validation rules

1. `magic` MUST be `MLF1` and the payload at least 13 bytes long.
2. `mode` MUST be `0` or `1`.
3. `plaintext_len` MUST equal the drop record's `plaintext_len`.
4. The XZ stream (`bytes 13..end`) MUST decode to exactly `payload_len`
   bytes.
5. Mode 1: `payload_len` MUST equal `plaintext_len`; the XZ plaintext is
   the result.
6. Mode 0: `payload_len` MUST be at most
   `2 × plaintext_len + 4,194,304` bytes (checked before decoding the
   XZ stream).
7. Mode 0 payload: `tensor_count <= 1,048,576` and
   `<= payload_len / 8 + 1`; every `name_len` in `1..=4096`; name bytes
   valid UTF-8; `dtype <= 12`; `rank <= 32`; `payload_len` fits `usize`
   and equals `product(dims) × elem_size(dtype)`; `format` in `1..=3`;
   segment `len` fits `usize` and the sum of segment lengths equals
   `plaintext_len`; `literal_offset + len` lies inside the literal
   blob; `tensor_index < tensor_count`; a tensor segment's `len` equals
   the referenced tensor's `payload_len`; `layout` is `0` or `1`;
   axis reversal MUST succeed and yield exactly `len` bytes; the output
   never exceeds `plaintext_len` and equals it at the end.
8. Any field read past the end of the payload is `Corrupt`. An unknown
   mode, dtype code, format id, segment kind, or layout value is
   `Corrupt`.

## Determinism

Given the same plaintext and the same XZ tunables, the container bytes
are a pure function of the input: the canonical payload sorts tensors by
`(name, shape, dtype)` with bytewise name and numeric shape/dtype
tie-breaks, emits each tensor's canonical row-major payload, and tiles
the original file with segments in file order (gaps become literal
segments with sequential literal offsets). Like the other transforms, a
parseable container is always `mode 0` and an unparseable one always
`mode 1`.

## Cross-references

- [`registries/11-codec.md`](../registries/11-codec.md) — codec id `0x35`
- [`57-text-xform-container.md`](57-text-xform-container.md) — the same
  `13 + xz stream` container shape
- [`C-codec-container-vectors.md`](../appendices/C-codec-container-vectors.md)
  — pinned `MLF1` vectors (mode 0 for all three formats, mode 1 raw)
- limnifs/limnifs#560 — implementation and measurements (`docs/ml-xform.md`)
