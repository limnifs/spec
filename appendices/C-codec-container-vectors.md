# C — Codec container vectors

**Status:** pinned conformance vectors for the experimental codec
containers in [`bit-level/60`](../bit-level/60-ml-xform-container.md)
through [`bit-level/62`](../bit-level/62-precomp-jpeg-container.md).

Each vector is a complete codec payload (`compressed` bytes of the drop
record; the drop record's `plaintext_len` is the input length) together
with the plaintext it decodes to. The vectors pin the containers of
codecs `0x35` (`ml-xform`), `0x36` (`precomp-deflate`: `PCD1`, `PCD2`
modes 0, 1 and 2) and `0x37` (`precomp-jpeg`: `PCJ1`, `PCJ2`, `PCJ3`).

## How the vectors were produced

All vectors were generated with the Rust reference implementation at
limnifs/limnifs commit `ece44a1e` (v0.4.11), `CodecTunables::default()`,
by a throwaway unit test that compressed each input with the codec and
then decoded the container with the same codec:

- the generator asserted `decompress(codec_id, container, input_len) == input`
  byte-for-byte for every vector (the round trip was verified in the
  same run that printed the hex);
- running the generator twice produced byte-identical output for every
  vector (the inner XZ streams are standard XZ (`0x03`) streams under
  the default tunables);
- the decompressed payloads were independently parsed against the
  bit-level layouts in `bit-level/60`–`62` (stream table, candidate
  table, block metadata, arithmetic/coefficient data) and the parsed
  sizes matched `payload_len` exactly.

A reader decodes the container header, decodes the inner XZ stream where
the container says so, parses the transformed payload per the bit-level
document, and rebuilds the plaintext. A writer that reproduces the same
plaintext, codec id and default tunables MUST produce the same container
bytes (the codec determinism requirement in
[`registries/11-codec.md`](../registries/11-codec.md)).

Note: the inner XZ stream bytes are fixed for the pinned reference XZ
encoder and tunables; a conformant reader only has to **decode** the XZ
stream (any XZ decoder yields the same payload bytes).

## Vector index

| Vector | Codec | Container | Input (B) | Container (B) | Notes |
|---|---|---:|---:|---:|---|
| C.1 | `0x36` precomp-deflate | `PCD1` | 66 | 157 | legacy exact metadata, GZIP member |
| C.2 | `0x36` precomp-deflate | `PCD2` mode 0 | 87 | 121 | exact metadata, stored block |
| C.3 | `0x36` precomp-deflate | `PCD2` mode 1 | 66 | 153 | predictor metadata, id 1, zero deviations |
| C.4 | `0x37` precomp-jpeg | `PCJ1` | 167 | 221 | legacy zigzag-varint planes, 8×8 gray baseline |
| C.5 | `0x37` precomp-jpeg | `PCJ2` | 312 | 290 | baseline 8×8 4:2:0, arithmetic stream |
| C.6 | `0x37` precomp-jpeg | `PCJ3` | 542 | 390 | progressive SOF2 8×8 4:2:0, 10 scans |
| C.7 | `0x35` ml-xform | `MLF1` mode 0 | 81 | 177 | safetensors, 1 tensor |
| C.8 | `0x35` ml-xform | `MLF1` mode 0 | 512 | 337 | PyTorch zip, 1 tensor |
| C.9 | `0x35` ml-xform | `MLF1` mode 0 | 1280 | 377 | HDF5 kernel tensor (reverse-axes layout 1) |
| C.10 | `0x35` ml-xform | `MLF1` mode 1 | 64 | 141 | raw fallback |
| C.11 | `0x36` precomp-deflate | `PCD2` mode 2 | 67 | 149 | zlib re-encoder, config id 1 (L6) |


## C.1 — `PCD1` (codec `0x36`), exact metadata

Input: a 66-byte GZIP member (10-byte header, 48-byte raw DEFLATE
stream — one fixed-Huffman block coding 176 bytes of text — and the
8-byte CRC32/ISIZE trailer). `PCD1` payload (215 bytes): one stream with
slice `[10, 48)`, raw pool 176 bytes, exact metadata 12 bytes (block
header `nbits = 3`, packed byte `0x03` = BFINAL 1 / BTYPE 1 fixed,
`n_matches = 2`, then the runs/lens/dists regions and `tail_pad`),
skeleton 18 bytes. Rebuilding the 48-byte stream from the metadata and
re-inserting it yields the 66-byte GZIP member.

- Codec: `0x36` (PCD1, mode 0)
- Input length: 66 bytes; container length: 157 bytes
- `payload_len`: 215 bytes

Input (`plaintext`, hex):

```text
    1f8b08000000000000032bc94855282ccd4cce56482aca2fcf5348cbaf50c82a
    cd2d2856c82f4b2d5228014ae72456552aa4e4a773950c02b500685aeb11b000
    0000
```

Container (hex):

```text
    504344310042000000d7000000fd377a585a0000016922de3602002101180000
    0047583a43e000d600545d0000e024e68579c436c72269661ba9a371a5dbfc8b
    08e5000507b33b42b1645eac4e7c0846f53fae74f3907549a8e438b495745781
    8c82947dd8258922dd0df7f7a876833343f95be4907ee0a7833053945c3b0000
    0043e2858500016cd701000000d0df0a3f3e300d8b020000000001595a
```


## C.2 — `PCD2` meta mode 0 (codec `0x36`), exact metadata

Input: an 87-byte GZIP member whose raw DEFLATE stream is one stored
block (69 bytes) carrying 64 bytes of text. `PCD2` payload (96 bytes):
one stream with `meta_mode = 0`, slice `[10, 69)`, raw pool 64 bytes,
exact metadata 5 bytes (`nbits = 8`, packed byte `0x01` = BFINAL 1 /
BTYPE 0 stored, `stored_len = 64`, `runs_len = 0`, `tail_pad = 0`),
skeleton 18 bytes. The encoded predictor metadata was not strictly
smaller than the exact metadata, so the exact layout was kept.

- Codec: `0x36` (PCD2, mode 0)
- Input length: 87 bytes; container length: 121 bytes

Input (`plaintext`, hex):

```text
    1f8b0800000000000003014000bfff3031323334353637383961626364656630
    3132333435363738396162636465663031323334353637383961626364656630
    31323334353637383961626364656663ac7ca740000000
```

Container (hex):

```text
    50434432005700000060000000fd377a585a0000016922de3602002101180000
    0047583a43e0005f00335d0000e025117980d7cd06f86d2e5dc75979a371b7e4
    a1da87bdf821a47de4297413ffbc00cb7803e2cfe8a7adef5f287cb400000000
    00954d7b9200014b60bd42b97e9042990d010000000001595a
```


## C.3 — `PCD2` meta mode 1 (codec `0x36`), predictor metadata

Input: the same 66-byte GZIP member as C.1 (48-byte raw DEFLATE
stream, one fixed-Huffman block, 176 bytes of text). `PCD2` payload
(213 bytes): one stream with `meta_mode = 1`, slice `[10, 48)`, raw
pool 176 bytes, predictor metadata 9 bytes — `predictor_id = 1` (zlib
`deflate_slow` level 6), block header `nbits = 3`, packed `0x03`,
`n_tokens = 44`, `n_mismatches = 0`, `gaps_len = kinds_len = lens_len =
0`, `tail_pad = 0` (zero deviation bytes: the predictor reproduced the
block's token stream exactly) — skeleton 18 bytes.

- Codec: `0x36` (PCD2, mode 1)
- Input length: 66 bytes; container length: 153 bytes

Input (`plaintext`, hex):

```text
    1f8b08000000000000032bc94855282ccd4cce56482aca2fcf5348cbaf50c82a
    cd2d2856c82f4b2d5228014ae72456552aa4e4a773950c02b500685aeb11b000
    0000
```

Container (hex):

```text
    504344320042000000d5000000fd377a585a0000016922de3602002101180000
    0047583a43e000d4004f5d0000e024e68579c436c6dc4b3e8599f932821b27a3
    7b46682c02800bc7fe750d85c20f2d41943137a039f10bf59f16f38f25485f14
    7c740b53e0d79a07f9d90ed119786ae3fb1f0f4d02832fe532eb00000015d83b
    e1000167d501000000737c0d2f3e300d8b020000000001595a
```


## C.4 — `PCJ1` (codec `0x37`), zigzag-varint coefficient planes

Input: a 167-byte 8×8 grayscale baseline (SOF0) JPEG with optimized
Huffman tables. `PCJ1` payload (239 bytes): one candidate (`soi = 0`,
slice `[160, 5)`), skeleton 162 bytes, `n_segments = 1`, pad record
`(4, 15)`, then the single scan component's 64 zigzag-band planes
(coefficient planes in scan-order block order).

- Codec: `0x37` (PCJ1, mode 0)
- Input length: 167 bytes; container length: 221 bytes
- `payload_len`: 239 bytes

Input (`plaintext`, hex):

```text
    ffd8ffe000104a46494600010100000100010000ffdb00430008060607060508
    0707070909080a0c140d0c0b0b0c1912130f141d1a1f1e1d1a1c1c20242e2720
    222c231c1c2837292c30313434341f27393d38323c2e333432ffc0000b080008
    000801011100ffc40014000100000000000000000000000000000006ffc40018
    10000203000000000000000000000000000005062233ffda0008010100003f00
    270b559d4fffd9
```

Container (hex):

```text
    50434a3100a7000000ef000000fd377a585a0000016922de3602002101180000
    0047583a43e000ee00945d00008016ea9f02e3cf5181a1b5af4b7e56e3df266b
    b6d027ec347935a6608f01f904a4bf9d2701a90ef34f68037e2b5a76c0002a65
    9204826ddd44653a7a70c4783df9df4eb58e5d9939143b6055d6886b64db47a1
    fe0b93032756776b2580eba7c9a245a6ef21f31b5354bd7e0008ccdb4e40d164
    50895eb331d01c5b82b94a689b88b4950c40b5be0623bbd31095d962f32e8800
    00b2ed17c80001ac01ef010000a117351f3e300d8b020000000001595a
```


## C.5 — `PCJ2` (codec `0x37`), baseline arithmetic stream

Input: a 312-byte 8×8 RGB baseline (SOF0) JPEG with 4:2:0 chroma
subsampling. `PCJ2` container mode 0 (raw payload, 277 bytes): one
candidate (`soi = 0`, slice `[294, 16)`), skeleton codec 1 (XZ; stored
236 bytes, decoded skeleton 296 bytes), `n_segments = 1`, pad record
`(0, 0)`, `arith_len = 29` and the arithmetic-coded coefficient grids
(29 bytes starting `00 fe 40 …`).

- Codec: `0x37` (PCJ2, mode 0)
- Input length: 312 bytes; container length: 290 bytes
- Container mode byte: `0`

Input (`plaintext`, hex):

```text
    ffd8ffe000104a46494600010100000100010000ffdb00430008060607060508
    0707070909080a0c140d0c0b0b0c1912130f141d1a1f1e1d1a1c1c20242e2720
    222c231c1c2837292c30313434341f27393d38323c2e333432ffdb0043010909
    090c0b0c180d0d1832211c213232323232323232323232323232323232323232
    323232323232323232323232323232323232323232323232323232323232ffc0
    0011080008000803012200021101031101ffc400150001010000000000000000
    0000000000000006ffc400191001000203000000000000000000000000000506
    2332a1ffc4001501010100000000000000000000000000000205ffc4001c1100
    010305000000000000000000000000040001030211132131ffda000c03010002
    110311003f009783a7eb8f8021d264b6ea02952e36daffd9
```

Container (hex):

```text
    50434a320038010000150100000100a6021001ec01fd377a585a0000016922de
    36020021011800000047583a43e0012700af5d007fb61bedf0844058e391de10
    27568a1c8ed236671a0822abc75c6ae7a1b86137a39e7f251b3b6fd3160feaf6
    106f21f224a535967465307c41ceb803f2236f1b4aea4eee1b7cbdc6ef326e44
    e733881dd79795686c69a1ee3ab2cfc1737b0079f176d47d4557a4ca4ad6e306
    51eee389c1ac581077e364daeed1965c0c655a48b965bc91ba7ee5355b13fe41
    a9feb5c42a399809b6b669467ebc6c4420189d3e124d9b312e8245da99a9269d
    b6d29b0000b57246a70001c701a8020000e53683793e300d8b02000000000159
    5a0100001d00fe40b7b3f24e360045ac815046eaa1fd65ffcac7e441cd23e3e2
    0000
```


## C.6 — `PCJ3` (codec `0x37`), progressive SOF2 arithmetic stream

Input: a 542-byte 8×8 RGB progressive (SOF2) JPEG with 4:2:0 chroma
subsampling. `PCJ3` container mode 0 (raw payload, 377 bytes): one
candidate `kind = 1` (progressive), `soi = 0`, 10 slices (offsets 237,
274, 311, 349, 384, 418, 433, 468, 504, 539), skeleton codec 1 (XZ;
stored 280 bytes), `arith_len = 29`, then one pad-record list per
slice (each `n_segments = 1`, pads listed in the payload order: `(5,31)
(3,7) (3,7) (1,1) (4,15) (1,1) (2,3) (4,15) (5,31) (0,0)`). The scan
scripts (SOF2, DHT, DRI, SOS) are re-parsed from the rebuilt skeleton
prefix and each of the 10 scans is re-encoded from the shared
arithmetic-decoded padded coefficient grids.

- Codec: `0x37` (PCJ3, mode 0)
- Input length: 542 bytes; container length: 390 bytes
- Container mode byte: `0`

Input (`plaintext`, hex):

```text
    ffd8ffe000104a46494600010100000100010000ffdb00430008060607060508
    0707070909080a0c140d0c0b0b0c1912130f141d1a1f1e1d1a1c1c20242e2720
    222c231c1c2837292c30313434341f27393d38323c2e333432ffdb0043010909
    090c0b0c180d0d1832211c213232323232323232323232323232323232323232
    323232323232323232323232323232323232323232323232323232323232ffc2
    0011080008000803012200021101031101ffc400150001010000000000000000
    0000000000000005ffc4001501010100000000000000000000000000000204ff
    da000c0301000210031000000196213fffc40016100003000000000000000000
    0000000000000304ffda00080101000105024467ffc400171100030100000000
    00000000000000000000020312ffda0008010301013f01955b27ffc400171100
    03010000000000000000000000000000010203ffda0008010201013f015b51ff
    c4001510010100000000000000000000000000000031ffda0008010100063f02
    8fffc4001510010100000000000000000000000000000031ffda000801010001
    3f2181ffda000c0301000200030000001007ffc4001611000300000000000000
    00000000000000001121ffda0008010301013f10454fffc40016110003000000
    0000000000000000000000001131ffda0008010201013f10469fffc400151001
    01000000000000000000000000000000f1ffda0008010100013f1080ffd9
```

Container (hex):

```text
    50434a33001e020000790100000101000aed0103920202b70203dd0202800301
    a20301b10301d40302f803029b0401019802fd377a585a0000016922de360200
    21011800000047583a43e0020b00dc5d007fb61bedf0844058e391de1027568a
    1c8ed236671a0822abc75c6ae7a1b86137a39e7f251b3b6fd3160feaf6106f21
    f224a535967465307c41ceb803f2236f1b4aea4eee1b7cbdc6ef326e44e73388
    1dd79795686c69a1ee3ab2cfc1737b0079f176d47d4557a4ef88d6e30651eee3
    89c1ac581077e364daeed1965c0c6045ab0e4c313c93bb4fdf915fae25716654
    ba9c538acf5f2b34591d9158ddca162b8674ece6601fbdfefc3943386c000ca8
    49477f4169fc916a53f76e2da6b9b0336ecb7e57cc5e4ade88c0f9309e0e15e9
    a9ce3b2251143c5462bbc88f4c00930b18c50001f4018c0400003d07b0d03e30
    0d8b020000000001595a1d00fe40b7b3f24e360045ac815046eaa1fd65ffcac7
    e441cd23e3e2000001051f01030701030701010101040f01010101020301040f
    01051f010000
```


## C.7 — `MLF1` mode 0 (codec `0x35`), safetensors

Input: an 81-byte `safetensors` file with one `F32` tensor named `w`
of shape `[2, 2]` (16-byte payload `00 11 22 … ff`). `MLF1` payload
(154 bytes): `tensor_count = 1`, tensor `w` (dtype 0, rank 2,
`dims = [2, 2]`, payload 16 bytes), `format = 1` (safetensors),
`literal_len = 65` (the 8-byte header length + 57-byte JSON header),
`segment_count = 2` (literal 65 bytes; tensor 16 bytes, layout 0).

- Codec: `0x35` (MLF1, mode 0)
- Input length: 81 bytes; container length: 177 bytes
- Container mode byte: `0`

Input (`plaintext`, hex):

```text
    39000000000000007b2277223a7b226474797065223a22463332222c22736861
    7065223a5b322c325d2c22646174615f6f666673657473223a5b302c31365d7d
    7d00112233445566778899aabbccddeeff
```

Container (hex):

```text
    4d4c463100510000009a000000fd377a585a0000016922de3602002101180000
    0047583a43e0009900685d0000803ca05d8a7d5e85346b25beed2f5bd2221b06
    06fede2244242520b0fc2c0ee960898fed282dd9fbfdd420448975fe9112e1f8
    ef09396f31da8ed0a1e4062e9196b527860ddd42ccb38c71fbd0366490d1753d
    62acbba8b56d5a7d71000c76c9de5b62b69dd0000038e721ef000180019a0100
    004282ba333e300d8b020000000001595a
```


## C.8 — `MLF1` mode 0 (codec `0x35`), PyTorch zip

Input: a 512-byte PyTorch zip state dict (`data.pkl`, `data/0`,
`version`) with one `F32` tensor named `w` of shape `[2, 2]`. `MLF1`
payload (602 bytes): `tensor_count = 1`, tensor `w`, `format = 2`
(PyTorch zip), `literal_len = 496`, `segment_count = 3` (literal 244
bytes — the pickle entry; tensor 16 bytes layout 0; literal 252 bytes —
the remaining zip entries).

- Codec: `0x35` (MLF1, mode 0)
- Input length: 512 bytes; container length: 337 bytes
- Container mode byte: `0`

Input (`plaintext`, hex):

```text
    504b030414000000000000000000000000009a0000009a000000100000006172
    63686976652f646174612e706b6c80027d2858010000007763746f7263682e5f
    7574696c730a5f72656275696c645f74656e736f725f76320a28285807000000
    73746f7261676563746f7263680a466c6f617453746f726167650a5801000000
    3058030000006370754a0400000074514b004a020000004a02000000864a0200
    00004a01000000868963636f6c6c656374696f6e730a4f726465726564446963
    740a29527452752e504b03041400000000000000000000000000100000001000
    00000e000000617263686976652f646174612f3000112233445566778899aabb
    ccddeeff504b0304140000000000000000000000000002000000020000000f00
    0000617263686976652f76657273696f6e330a504b0102140014000000000000
    000000000000009a0000009a0000001000000000000000000000000000000000
    00617263686976652f646174612e706b6c504b01021400140000000000000000
    000000000010000000100000000e00000000000000000000000000c800000061
    7263686976652f646174612f30504b0102140014000000000000000000000000
    0002000000020000000f00000000000000000000000000040100006172636869
    76652f76657273696f6e504b05060000000003000300b7000000330100000000
```

Container (hex):

```text
    4d4c463100000200005a020000fd377a585a0000016922de3602002101180000
    0047583a43e0025901085d0000803ca05d8a7d5e85346b25beed2f5bd2221b06
    06fede2244242520b0fc2c0ef538ae614169533e8579f05fe78e3b0ae5e8aeb8
    88f036525210dc33cecc13a6d51a3738654289f7cef97e4caad8ab5ef327ac79
    95898a615d1761647857750d8cafcb8735d338cb522bc5b839c43e91c7249f58
    481172a4b5b6e302ae248aa9f42e6ad10f3ee7293a4c7d73ba5caf7996b02e42
    7a99660e095f09eb4fabb3a835697d752ce652292f75ac707371c083d91a0eda
    2b8415df95ac12cfa705099fed17a931fc5389a07de8d5fe2239952812ecb793
    ec83a66fa48931f731e36e6c04b027ed7be6655c60a3a3488e94102f9b25c451
    573c9a4e4491f9081a61f2f084b7a45c7df3ed2800a2ad530c0001a002da0400
    00726769ee3e300d8b020000000001595a
```


## C.9 — `MLF1` mode 0 (codec `0x35`), HDF5 with kernel tensor

Input: a 1280-byte HDF5 v0 file with one `F32` dataset at
`/model/tf_test_1/model/encoder/fc/kernel:0` of shape `[2, 2]`. `MLF1`
payload (1392 bytes): `tensor_count = 1`, canonical tensor name
`model.encoder.fc.weight`, dtype 0, rank 2, `dims = [2, 2]`,
`format = 3` (HDF5), `literal_len = 1264`, `segment_count = 3`
(literal 96 bytes — the superblock; tensor 16 bytes with `layout = 1`
(reverse-axes, the Keras `kernel` convention); literal 1168 bytes — the
remaining header/group/dataset bytes).

- Codec: `0x35` (MLF1, mode 0)
- Input length: 1280 bytes; container length: 377 bytes
- Container mode byte: `0`

Input (`plaintext`, hex):

```text
    894844460d0a1a0a000000000008080004001000000000000000000000000000
    ffffffffffffffff0005000000000000ffffffffffffffff0000000000000000
    d804000000000000000000000000000000000000000000000000000000000000
    00112233445566778899aabbccddeeff01000300010000005000000000000000
    0100180000000000010200000000000002000000000000000200000000000000
    030008000000000011201f000400000008001200000000000301600000000000
    0000100000000000000000000000000048454150000000001000000000000000
    0100000000000000f0000000000000006b65726e656c3a300000000000000000
    534e4f4401000100000000000000000070000000000000000000000000000000
    000000000000000000000000000000005452454500000100ffffffffffffffff
    ffffffffffffffff000000000000000000010000000000000000000000000000
    0100010001000000180000000000000011001000000000003001000000000000
    d000000000000000484541500000000008000000000000000100000000000000
    a8010000000000006663000000000000534e4f44010001000000000000000000
    6001000000000000000000000000000000000000000000000000000000000000
    5452454500000100ffffffffffffffffffffffffffffffff0000000000000000
    b001000000000000000000000000000001000100010000001800000000000000
    1100100000000000e00100000000000088010000000000004845415000000000
    080000000000000001000000000000005802000000000000656e636f64657200
    534e4f4401000100000000000000000010020000000000000000000000000000
    000000000000000000000000000000005452454500000100ffffffffffffffff
    ffffffffffffffff000000000000000060020000000000000000000000000000
    0100010001000000180000000000000011001000000000009002000000000000
    3802000000000000484541500000000008000000000000000100000000000000
    08030000000000006d6f64656c000000534e4f44010001000000000000000000
    c002000000000000000000000000000000000000000000000000000000000000
    5452454500000100ffffffffffffffffffffffffffffffff0000000000000000
    1003000000000000000000000000000001000100010000001800000000000000
    11001000000000004003000000000000e8020000000000004845415000000000
    10000000000000000100000000000000b80300000000000074665f746573745f
    3100000000000000534e4f440100010000000000000000007003000000000000
    0000000000000000000000000000000000000000000000005452454500000100
    ffffffffffffffffffffffffffffffff0000000000000000c803000000000000
    0000000000000000010001000100000018000000000000001100100000000000
    f803000000000000980300000000000048454150000000000800000000000000
    010000000000000070040000000000006d6f64656c000000534e4f4401000100
    0000000000000000280400000000000000000000000000000000000000000000
    00000000000000005452454500000100ffffffffffffffffffffffffffffffff
    0000000000000000780400000000000000000000000000000100010001000000
    18000000000000001100100000000000a8040000000000005004000000000000
```

Container (hex):

```text
    4d4c4631000005000070050000fd377a585a0000016922de3602002101180000
    0047583a43e0056f012e5d0000803c7d5044e7e0ea7cb2f977b23792c6f9c08f
    15e76db1dd485a0039fa16879febdbcbbd626ac505a4962f2088c4e8fc6ed970
    894293aeac4e73cc4cf0fb1a795d4b3d39dc5259901dafc4fd1963b63bf8af83
    59a0f2b10dd9e7a9f1b90cbab50963798911674aba9a2856e5837f0240053e0d
    41cf0bbfd4f1b0f0d6886b9da09db01ec4d5c8fccdce2f7985369b315477acd2
    1bc63112c1ec4a3cefa35b7680ef3503569253b4cc37198f6e6dab1d901dda1e
    0e2a5165f7b91150792cd4210ea975317835f79db2246a15aaa91065a2c8e7b8
    2519eb3c6c30eaafab0a8120f589335a9a60a8a00fd8f90a5cf51073eb441811
    f2c47b9f2977239a24f72f6d0bd337dabd85db0f31f9e493a374878cb073b86f
    2001d54f49157125de39557e752f2bc1438abc868020b976d0a00000001dc6ba
    c50001c602f00a000065e9d5f53e300d8b020000000001595a
```


## C.10 — `MLF1` mode 1 (codec `0x35`), raw fallback

Input: 64 bytes that do not parse as any supported model container
(`03 0a 11 18 …`). `MLF1` container `mode = 1`, `plaintext_len =
payload_len = 64`: the payload is the original bytes verbatim. Any
unparseable input round-trips this way.

- Codec: `0x35` (MLF1, mode 1)
- Input length: 64 bytes; container length: 141 bytes
- Container mode byte: `1`

Input (`plaintext`, hex):

```text
    030a11181f262d343b424950575e656c737a81888f969da4abb2b9c0c7ced5dc
    e3eaf1f8ff060d141b222930373e454c535a61686f767d848b9299a0a7aeb5bc
```

Container (hex):

```text
    4d4c4631014000000040000000fd377a585a0000016922de3602002101180000
    0047583a43e0003f00475d000182e05689c2f1f0e5dff5e1d031ae11005a088a
    0e251bf15e0e9956739216e55dc50256a1a00175bf0af739ca31cfeeb490dd60
    d7d69978e00e01c6ae95d46feb3c70983ec0550000f0ecd9cb00015f4020b579
    6b9042990d010000000001595a
```


## C.11 — `PCD2` mode 2 (codec `0x36`), re-encoder metadata

Input: a 67-byte GZIP member (10-byte header, 49-byte raw DEFLATE
stream — zlib level 6, `wbits = -15`, `memLevel = 8` coding 180 bytes of
"The quick brown fox jumps over the lazy dog. " ×4 repeated text — and
the 8-byte CRC32/ISIZE trailer). `PCD2` meta mode 2: one stream with
slice `[10, 49)`, raw pool 180 bytes, metadata 1 byte `01`
(`config_id = 1`, zlib level 6 default strategy), skeleton 18 bytes
(gzip header + trailer). `payload_len = 209`, container 149 bytes.
Rebuilding the stream with the zlib L6 re-encoder over the 180 raw
bytes reproduces the 49-byte DEFLATE stream byte-exactly.

- Codec: `0x36` (PCD2, mode 2)
- Input length: 67 bytes; container length: 149 bytes
- `payload_len`: 209 bytes; metadata: `01` (config id 1)

Input (`plaintext`, hex):

```text
    1f8b08000000000000030bc94855282ccd4cce56482aca2fcf5348cbaf50c82a
    cd2d2856c82f4b2d5228014ae72456552aa4e4a7eb29840c0ec5001b8dff44b4
    000000
```

Container (hex):

```text
    504344320043000000d1000000fd377a585a0000016922de3602002101180000
    0047583a43e000d0004c5d0000e024e894e7a3aac71c2b3079717abf600a76f1
    2b4e690c31bb11048702c7abe9eda3ea83ff806c386956f7fd9c5b7f57c03fd2
    6998f74621f61ecc99f97d4f652ec3251de9ad082b7f4a00001e66d7da000164
    d1010000001da8195c3e300d8b020000000001595a
```


## Cross-references

- [`bit-level/60-ml-xform-container.md`](../bit-level/60-ml-xform-container.md)
  — `MLF1` container, canonical payload, segment table
- [`bit-level/61-precomp-deflate-container.md`](../bit-level/61-precomp-deflate-container.md)
  — `PCD1`/`PCD2` payload, exact, predictor and re-encoder metadata
- [`bit-level/62-precomp-jpeg-container.md`](../bit-level/62-precomp-jpeg-container.md)
  — `PCJ1`/`PCJ2`/`PCJ3` payloads and arithmetic stream
- [`registries/11-codec.md`](../registries/11-codec.md) — codec ids
  `0x35`, `0x36`, `0x37`
