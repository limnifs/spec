# 54 — metadata-xform container (codec `0x29`)

**Status:** experimental (registered in [`registries/11-codec.md`](../registries/11-codec.md))
**Owning section:** [§5.3 metadata reference](38-metadata-reference.md) — the `inline_metadata` bytes or the external `metadata-*.bin` sidecar when the reference's `codec` byte is `0x29`
**Decoded payload:** the layer-2 metadata blob ([`47-metadata-blob.md`](47-metadata-blob.md))
**Total width:** `13 + len(xz stream)`

## Purpose

The metadata blob packs every inode's 41-byte fixed prefix **row-wise**,
interleaved with its content handle, followed by the directory nodes and
the shared inline table. A generic LZ encoder therefore sees one long
stream where a constant column (uid, gid, nlink, mode, the redundant
`ctime` copy of `mtime`) sits next to a high-entropy column (nanosecond
timestamps, drop ids, file names) in every record; neither column gets a
clean statistical model. On the tiny-files corpus (50,002 inodes, 3.34 MB
blob) plain xz lands at 365 KB — 58 bits per file for a 32.7-bit
timestamp field.

`metadata-xform` is a self-describing **lossless columnar transform**
for the metadata blob. It parses the blob, splits it into typed columns
(delta-encoded inode numbers, zigzag-delta timestamps with the
`ctime == mtime` redundancy elided, deduplicated slice drop-ids, plain or
front-coded directory names, …), concatenates the columns, and runs the
profile's XZ stream over that payload. Decompression reconstructs the
**exact** metadata blob bytes: `metadata_hash` (`BLAKE3` of the blob) is
unchanged, the blob layout stays v0.1 as specified in
[`47-metadata-blob.md`](47-metadata-blob.md), and all of its validation
rules still apply after decode.

The container is a codec payload, not a layout change: it is carried
verbatim by the metadata reference v2 `inline_metadata` field or by the
external metadata sidecar, and the reference's `codec` byte is `0x29`.

## Container

| Offset | Width | Field          | Type    | Notes                                             |
|-------:|------:|----------------|---------|----------------------------------------------------|
| 0      | 4     | magic          | ASCII   | `0x4D 0x58 0x46 0x31` (`MXF1`)                     |
| 4      | 1     | mode           | `u8`    | `0` = columnar payload, `1` = raw blob payload     |
| 5      | 4     | plaintext_len  | `u32` LE | byte length of the reconstructed metadata blob     |
| 9      | 4     | payload_len    | `u32` LE | byte length of the transformed payload             |
| 13     | …     | payload_xz     | bytes   | XZ stream decoding to exactly `payload_len` bytes  |

```text
 0        4    5         9         13
 +--------+----+---------+---------+------------------------ ... -----+
 | 'MXF1' | md | plain_l | pay_l   |  xz stream (payload)             |
 +--------+----+---------+---------+------------------------ ... -----+
```

`plaintext_len` MUST equal the metadata reference's `uncompressed_len`.
The XZ stream is a standard XZ container (a writer MAY emit multiple
blocks); a reader MUST reject a result whose length is not `payload_len`.

### mode 0 — columnar payload

The XZ plaintext is the columnar payload defined below.

### mode 1 — raw blob payload

The XZ plaintext is the metadata blob **verbatim**
(`payload_len == plaintext_len`). Writers use this mode when the input
cannot be reproduced exactly by the columnar transform (unknown file
type, non-contiguous slice map, directory node version ≠ 1, trailing
bytes), so every input still round-trips inside the same container.

## Columnar payload

All multi-byte integers are little-endian. `varint` is LEB128: 7 bits
per byte, low bit-group first, high bit set on all but the final byte.
`zigzag(v) = (v << 1) ^ (v >> 63)` over a 64-bit two's-complement
value; decode `unzigzag(z) = (z >> 1) ^ -(z & 1)`. A *zigzag delta* of a
column is `zigzag(cur − prev)` with wrapping 64-bit subtraction
(seeded with `prev = 0`); the decoder reconstructs
`cur = prev + unzigzag(z)` with wrapping addition. The transform is a
bijection for every `u64` pair.

### Payload header

| Offset | Width | Field           | Type    | Notes                                        |
|-------:|------:|-----------------|---------|-----------------------------------------------|
| 0      | 4     | inode_count     | `u32` LE | number of inode records                       |
| 4      | 4     | dir_node_count  | `u32` LE | number of directory-node records              |
| 8      | 1     | flags           | `u8`    | bitfield, see below                           |
| 9      | 1     | reserved        | `u8`    | MUST be `0`; readers reject nonzero           |

Payload flag bits:

| Bit | Mask  | Name                        | Meaning when set                                      |
|----:|------:|-----------------------------|-------------------------------------------------------|
| 0   | `0x01`| `SHARED_TABLE_PRESENT`      | the blob carried a shared inline table after the nodes |
| 1   | `0x02`| `CTIME_ALL_EQUAL`           | every inode has `ctime_ns == mtime_ns` (no ctime section) |
| 2   | `0x04`| `NAMES_FRONT_CODED`         | directory names are front-coded (see §Names)           |
| 3   | `0x08`| `DROP_LEN_EQ_SLICE_LEN`     | every slice's `drop_byte_len` equals its file slice length (no drop-len column) |
| 4–7 | `0xF0`| reserved                    | MUST be zero; readers reject nonzero                   |

Bits 1 and 3 are vacuously true when the blob has no inodes / no slices;
writers still set them.

### Column order

The sections below appear in exactly this order. Counts marked
*derived* are computed from already-decoded columns (inode flags and
modes) — the decoder never needs a length prefix for them.

1. **`inode_flags`** — `inode_count` bytes; inode `i`'s `flags` byte
   ([`33-inode.md`](33-inode.md)).
2. **`inode_number`** — `inode_count` varints; zigzag deltas of
   `number`, seeded 0.
3. **`mode`** — `inode_count` varints (u32).
4. **`uid`** — `inode_count` varints (u32).
5. **`gid`** — `inode_count` varints (u32).
6. **`nlink`** — `inode_count` varints (u32).
7. **`mtime`** — `inode_count × 8` bytes; zigzag deltas of `mtime_ns`
   seeded 0, each stored as a little-endian `u64` (fixed width, not
   varint — byte-aligned lanes compress better for timestamp streams).
8. **`ctime`** — if `CTIME_ALL_EQUAL` is clear: a bitmap of
   `⌈inode_count / 8⌉` bytes where bit `i` is set iff
   `ctime_ns != mtime_ns` for inode `i`; then, for each set bit in
   ascending inode order, a little-endian `u64` zigzag delta
   `ctime_ns − mtime_ns`. Clear bit ⇒ `ctime_ns == mtime_ns`. When the
   flag is set the section is absent and every `ctime_ns` equals
   `mtime_ns`.
9. **`atime`** — for each inode with `ATIME_PRESENT` (`flags` bit 0),
   in inode order, a little-endian `u64` zigzag delta
   `atime_ns − mtime_ns` (presence is derived from `inode_flags`).
10. **`xattr`** — for each inode with `HAS_XATTRS` (`flags` bit 1), in
    inode order: a varint `block_len`; then, after the whole length
    column, the raw xattr block bytes concatenated (the block as it
    appears in the blob, including its `xattr_count`).
11. **`shared_inline_index`** — for each regular-file inode with
    `SHARED_INLINE` (`flags` bit 3), in inode order: a varint index into
    the shared inline table.
12. **`inline_data`** — for each regular-file inode with `INLINE_DATA`
    (`flags` bit 2) and `SHARED_INLINE` clear, in inode order: a varint
    `inline_len`; then, after the whole length column, the inline bytes
    concatenated.
13. **`slice_map`** — for each regular-file inode with both
    `INLINE_DATA` and `SHARED_INLINE` clear, in inode order:
    1. a varint `slice_count`;
    2. if the total slice count `S > 0`: for each slice in inode order,
       a varint **file slice length** `file_byte_end − file_byte_start`.
       The map MUST be contiguous from byte 0 (as `33-inode.md`
       requires), so `file_byte_start` is the running sum of the
       previous lengths within the file and is not stored;
    3. a varint distinct drop-id count `D`, then `D × 32` bytes of
       drop-id table in first-occurrence order, then `S` varints
       indexing that table (in slice order);
    4. for each slice, a little-endian `u32` `drop_byte_start`;
    5. if `DROP_LEN_EQ_SLICE_LEN` is clear: for each slice, a varint
       `drop_byte_len`. When the flag is set, `drop_byte_len` equals the
       file slice length.
14. **`dir_hash`** — for each `S_IFDIR` inode, in inode order: 32 bytes
    (`btree_node_hash`).
15. **`symlink_target`** — for each `S_IFLNK` inode, in inode order: a
    varint `target_len`; then, after the whole length column, the target
    bytes concatenated.
16. **`dev_pipe`** — for each `S_IFBLK` / `S_IFCHR` / `S_IFIFO` /
    `S_IFSOCK` inode, in inode order: a varint `dev` / `pipe_id` (u64).
17. **`dir_entry_counts`** — `dir_node_count` varints: `entry_count`
    per directory node, in blob order.
18. **`names`** — one of two encodings selected by
    `NAMES_FRONT_CODED`:
    - plain: for all entries (node order, then entry order) a varint
      `name_len`, then all name bytes concatenated;
    - front-coded: for all entries a varint **prefix length** — the
      number of leading bytes the entry shares with the previous name
      *in the same node* (the first entry of a node has prefix 0) — then
      for all entries a varint **suffix length** (`name_len − prefix`),
      then all suffix bytes concatenated. A name is reconstructed as
      `previous_name[..prefix] ‖ suffix`.
19. **`dir_inode_numbers`** — for all entries, a varint zigzag delta of
    `inode_number`, seeded 0 at the start of **each node**.
20. **`dir_entry_types`** — one byte per entry.
21. **`shared_inline_table`** (only if `SHARED_TABLE_PRESENT`): a varint
    entry count, then per entry a varint length, then all entry bytes
    concatenated.

`inode_count`, `dir_node_count` and the derived counts are all bounded
by the blob length; readers MUST reject counts that cannot fit in the
remaining payload before allocating.

### Reconstruction

The decoder reads the sections in order, then emits the v0.1 blob:

1. `u32 inode_count`;
2. for each inode `i`: the 41-byte fixed prefix (`number`, `mode`, `uid`,
   `gid`, `mtime`, `ctime`, `nlink`, `flags`), then `atime` iff
   `ATIME_PRESENT`, then the raw xattr block iff `HAS_XATTRS`, then the
   content handle selected exactly as `33-inode.md` dispatches it:
   - regular file, `SHARED_INLINE` ⇒ `u32` index;
   - regular file, `INLINE_DATA` ⇒ `u32 len` + bytes;
   - regular file, neither ⇒ `u32 slice_count` + per slice
     `file_byte_start` (running sum), `file_byte_end`, 32-byte drop id
     (table lookup), `u32 drop_byte_start`, `u32 drop_byte_len`;
   - `S_IFDIR` ⇒ 32-byte hash; `S_IFLNK` ⇒ `u32 len` + target;
     devices/pipes ⇒ `u64`;
3. `u32 dir_node_count`; for each node: `u8 version = 1`, `u32
   entry_count`, then per entry `u32 name_len` + name + `u64
   inode_number` + `u8 entry_type`;
4. the shared inline table iff `SHARED_TABLE_PRESENT`: `u32 count`, then
   per entry `u32 len` + bytes.

The result MUST be exactly `plaintext_len` bytes and MUST hash to the
reference's `metadata_hash`.

## Validation rules

A writer MUST NOT emit, and a reader MUST reject, when:

- the magic is not `MXF1`, or the container is shorter than 13 bytes;
- `mode` is neither `0` nor `1`;
- `plaintext_len != uncompressed_len` of the metadata reference;
- the XZ stream decodes to a length other than `payload_len`;
- mode 1's payload length differs from `plaintext_len`;
- the payload reserved byte is nonzero, or any reserved flag bit is set;
- a derived count or column length exceeds the remaining payload bytes
  (checked before allocation);
- a varint is longer than 10 bytes or overflows `u64`;
- a slice map is not contiguous from byte 0, or a drop-id index is out
  of range, or a name prefix exceeds the previous name's length;
- the reconstructed blob differs in length from `plaintext_len`.

The blob's own validation rules (`47-metadata-blob.md`) run after
decode; the container does not weaken them.

## Determinism

The container is a pure function of the input blob bytes and the XZ
level: same input + same level ⇒ same container bytes. The only
data-dependent choice is the directory-name encoding: the writer
compresses the plain and the front-coded name sections with the same XZ
tunables and picks the smaller (ties go to plain). This comparison is
deterministic.

## Worked example

Blob (150 bytes; inode 1 = regular inline file `"abc"`, inode 2 =
directory):

```text
02 00 00 00                       inode_count = 2
[Inode 1]  number 1, mode 0o100644, uid 0, gid 0,
           mtime = ctime = 100, nlink 1, flags 0x04,
           inline_len 3, "abc"
[Inode 2]  number 2, mode 0o040755, uid 0, gid 0,
           mtime = ctime = 100, nlink 2, flags 0x00,
           btree_node_hash = 11 × 32
01 00 00 00                       dir_node_count = 1
[Node 0]   version 1, entry_count 1,
           name "abc" -> inode 1, type 1
```

Payload (mode 0; flags `0x0A` = `CTIME_ALL_EQUAL | DROP_LEN_EQ_SLICE_LEN`):

```text
02 00 00 00                       inode_count = 2
01 00 00 00                       dir_node_count = 1
0A                                flags
00                                reserved
04 00                             inode_flags
02 02                             inode_number deltas (zigzag)
A4 83 02 ED 83 01                 mode varints (33188, 16877)
00 00                             uid varints
00 00                             gid varints
01 02                             nlink varints
C8 00 00 00 00 00 00 00           mtime delta: zigzag(100) = 200
00 00 00 00 00 00 00 00           mtime delta: 0
03 61 62 63                       inline_len 3 + "abc"
11 11 … 11                        dir_hash (32 bytes)
01                                dir_entry_counts = 1
03 61 62 63                       plain names: len 3 + "abc"
02                                dir_inode_numbers: zigzag(1) = 2
01                                dir_entry_types = 1
```

Container: `4D 58 46 31` (`MXF1`) `00` `96 00 00 00` (150)
`55 00 00 00` (85) + XZ(payload). Reconstruction yields the original
150-byte blob.

## Cross-references

- [`38-metadata-reference.md`](38-metadata-reference.md) — the section
  that carries this container (`codec` byte `0x29`).
- [`47-metadata-blob.md`](47-metadata-blob.md) — the decoded payload.
- [`33-inode.md`](33-inode.md), [`34-directory-node.md`](34-directory-node.md)
  — the row layouts this transform columnarizes.
- [`../registries/11-codec.md`](../registries/11-codec.md) — codec
  registry row.
