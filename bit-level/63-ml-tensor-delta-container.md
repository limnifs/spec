# 63 — ml-tensor-delta container (codec `0x39`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning layer-2 section:** [§3 drop store](../wire-format/21-drop-store.md) (drop payload for codec `0x39`)
**Decoded payload:** the drop's plaintext (one tensor segment or literal segment), byte-exact
**Total width:** `13 + len(xz stream)`

## Purpose

`ml-xform` (`0x35`, [60](60-ml-xform-container.md)) canonicalises a
whole model container but keeps the drop identity as
`BLAKE3(original container bytes)`, so two containers of the same
weights — and especially two fine-tune or quantisation siblings of one
base — still store different bytes.

`ml-tensor-delta` is a **base-referenced delta codec**: the compressed
payload carries the 32-byte `DropId` of one **base drop**, and the
decoder reconstructs the target plaintext from that base drop's
plaintext plus a residual. The writer's opt-in tensor path (below)
emits one drop per tensor segment of a model container, so identical
tensors deduplicate by `DropId` and changed tensors become delta drops
against the base snapshot's tensor drop.

The codec is additive: it is never emitted by the default writer
paths, and readers that do not know codec `0x39` reject such drops as
an unsupported codec.

## Base drop resolution

A drop whose representation codec is `0x39` references a base drop by
`DropId`:

1. The reader MUST resolve known base-drop ids for the image the drop
   belongs to: first the image's own slab set, then — for layered
   images and vault snapshots — the overlay/base chain in the same way
   layer-referenced drops resolve (`--base` layers, vault slabs,
   `verify --deep --base`).
2. The resolved base plaintext MUST satisfy `BLAKE3(base) ==
   base_drop_id`; a missing base, an undecodable base, a hash mismatch,
   or a resolution chain deeper than the reader's chain bound
   (64 hops) MUST fail closed (`Corrupt`).
3. A base drop MAY itself be a codec-`0x39` drop (delta chains across
   successive snapshots); resolution recurses within the same bound.

The base reference is part of the codec payload, not a manifest
section: the manifest, slab and drop-record layouts are unchanged and
the drop's own `dict_id` stays `0xFF` (`NO_DICT`).

## Container `MTD1`

| Offset | Width | Field         | Type     | Notes                                                          |
|-------:|------:|---------------|----------|----------------------------------------------------------------|
| 0      | 4     | magic         | ASCII    | `0x4D 0x54 0x44 0x31` (`MTD1`)                                 |
| 4      | 1     | mode          | `u8`     | `0` = tensor delta, `1` = byte XOR                             |
| 5      | 4     | plaintext_len | `u32` LE | byte length of the reconstructed plaintext                     |
| 9      | 4     | payload_len   | `u32` LE | **uncompressed** byte length of the transformed payload        |
| 13     | …     | payload_xz    | bytes    | XZ stream decoding to exactly `payload_len` bytes              |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'MTD1' | md | plain_l | pay_l   |  xz stream (payload)             |
 +--------+----+---------+---------+------------------------ ... -----+
```

`plaintext_len` MUST equal the drop record's `plaintext_len`. The XZ
stream is an ordinary XZ (`0x03`) stream and MUST decode to exactly
`payload_len` bytes. Before decompression a reader MUST bound
`payload_len` (`<= 2 × plaintext_len + 65536`) and MUST NOT allocate
beyond that bound. There is no checksum or payload version field; the
magic is the format discriminator. After reconstruction the reader
verifies the drop's own `DropId` (`BLAKE3(plaintext)`) as for any
other drop.

Every integer in the payload is fixed-width little endian; there are no
varints, alignment or padding.

## Tensor type wire codes

The tensor delta payload names element types with a `u8` code:

| Code | Type | Code | Type |
|---:|---|---:|---|
| 0 | F32 | 7 | I8 |
| 1 | F16 | 8 | U8 |
| 2 | BF16 | 9 | U16 |
| 3 | F64 | 10 | U32 |
| 4 | I64 | 11 | U64 |
| 5 | I32 | 12 | BOOL |
| 6 | I16 | `0x80 \| id` | GGML block type `id` (`id < 0x80`) |

Codes `13..=0x7F` are invalid. GGML ids are the `ggml_type` values of
llama.cpp's `ggml.h`; the writer only emits GGML codes whose block
layout is known (F32/F16/BF16/F64/I8/I16/I32/I64 and the block types
Q4_0, Q4_1, Q5_0, Q5_1, Q8_0, Q4_K, Q5_K, Q6_K and the remaining
`ggml_type` ids with a published block size). Plain GGML element types
normalise to the standard codes above (identical little-endian bytes).

`canonical shape` of a tensor is its row-major dims; a GGUF tensor's
`ne` dims are stored fastest-varying-first and are reversed. `layout`
is `0` (direct: stored bytes are canonical) or `1` (reverse-axes: HDF5
kernel datasets; the stored bytes are `reverse_axes(canonical)`).

## mode 1 — byte XOR

| Width | Field | Notes |
|---:|---|---|
| 32 | `base_drop_id` | base drop `DropId` |
| `plaintext_len` | `residual` | `target[i] = residual[i] XOR base[i]` |

Requires `len(base) == plaintext_len`; the decoder MUST reject a
mismatch. Used for non-tensor segments (container headers/padding).

## mode 0 — tensor delta

| Width | Field | Notes |
|---:|---|---|
| 32 | `base_drop_id` | base tensor drop `DropId` |
| `u8` | `op` | `0` = XOR, `1` = float convert, `2` = quantised |
| `u8` | `target_type` | tensor type wire code |
| `u8` | `target_rank` | `<= 32` |
| `target_rank × u64` | `target_dims` | canonical shape |
| `u8` | `target_layout` | `0` direct, `1` reverse-axes |
| `u8` | `base_type` | tensor type wire code |
| `u8` | `base_rank` | `<= 32` |
| `base_rank × u64` | `base_dims` | canonical shape |
| `u8` | `base_layout` | `0` direct, `1` reverse-axes |
| `plaintext_len` | `residual` | op-specific, below |

The descriptor lengths MUST agree: `target_dims × target_type` byte
size equals `plaintext_len`; `base_dims × base_type` byte size equals
the resolved base plaintext length; the element counts of base and
target MUST be equal.

The decoder canonicalises the base tensor (applying the axis reversal
when `base_layout = 1`) and reconstructs the **canonical** target
bytes; it then applies `target_layout` (axis reversal when `1`) to
obtain the target plaintext. Axis reversal is the involution of
[60](60-ml-xform-container.md) applied to the tensor's own shape.

### op 0 — XOR

Both tensors have the same type and shape. `residual` is
`target_canonical XOR base_canonical`, optionally byte-plane shuffled
by the element width: for plain element types with element size `w` in
`{2, 4, 8}` the residual is the transpose of `n = len / w` items of `w`
bytes (`shuffled[j·n + i] = raw[i·w + j]`), for GGML quantised types
and 1-byte types it is unshuffled. The decoder unshuffles and XORs.

### op 1 — float convert

Both types are standard float types (F32/F16/BF16/F64) with equal
element count. `predictor` is the base canonical payload converted
element-wise to the target dtype (IEEE round-to-nearest-even f32 ↔ f16
and f32 ↔ bf16; f64 via f64). `residual` is `target_canonical XOR
predictor`, byte-plane shuffled by the target element width when it is
in `{2, 4, 8}`.

### op 2 — quantised

`target_type` is one of the GGML quantised types Q4_0 (`2`), Q4_1
(`3`), Q5_0 (`6`), Q5_1 (`7`), Q8_0 (`8`), Q4_K (`12`), Q5_K (`13`),
Q6_K (`14`); `target_layout` MUST be `0`. `base_type` is a type whose
values can be dequantised to `f32` (the standard floats or the quant
types above).

The target plaintext is a whole number of GGML storage blocks. The
residual is a per-block stream with the same total length as the
target; for every block, in order:

1. the target block's **header bytes** verbatim, where the header is
   the block's scale fields:
   `Q4_0`: `d` (2 B); `Q4_1`: `d, m` (4 B); `Q5_0`: `d` (2 B);
   `Q5_1`: `d, m` (4 B); `Q8_0`: `d` (2 B); `Q4_K`/`Q5_K`: `d, dmin,
   scales[12]` (16 B); `Q6_K`: `scales[16], d` (18 B — the header is
   stored first in the residual stream although the on-disk block
   places it last);
2. the target block's code bytes XOR the codes **predicted** from the
   base tensor's dequantised block values using the target block's own
   header scales: per element, the value is quantised to the nearest
   code for `(scale, min)` read from the header (clamped to the code
   range), then packed into the exact GGML block code layout
   (`ggml-quants.c` layouts).

The decoder reads the header from the residual, dequantises the
matching base block to `f32` (mirroring the reference
`dequantize_row_*` functions), predicts the codes, XORs the residual
code bytes, and rebuilds the target block in its on-disk layout
(`header ++ codes`, except Q6_K `codes ++ header`). Prediction quality
affects only the compressed size — the XOR is exact for any base.

## Determinism and bounded decoding

For a given target plaintext, base plaintext, and codec tunables the
encoder MUST emit identical bytes. All lengths and offsets are
bounds-checked before allocation; the decoder MUST reject unknown
modes, ops, type codes, layouts, ranks above 32, lengths that disagree
with `plaintext_len` or the resolved base, and blocks that do not fill
the residual stream exactly. Malformed input fails with `Corrupt`
(never misparses).

## Writer note (non-normative)

The opt-in tensor writer path (`write_directory_with_ml_tensor_dedup`,
`write_layer_with_ml_tensor_dedup`,
`commit_vault_snapshot_with_ml_tensor_dedup`) parses `safetensors`,
PyTorch zip, HDF5 and GGUF containers into file-order segments and
emits one content-addressed drop per segment (slice map unchanged).
A segment whose `DropId` is already in the write's base set is emitted
as a `CODEC_REFERENCED` hit (zero bytes). Changed segments encode as
`MTD1` when a same-named base tensor drop (or same-ordinal literal
segment of equal length) is in the base set and the delta is smaller
than a plain tournament-compressed drop; otherwise they are stored as
an ordinary drop.
