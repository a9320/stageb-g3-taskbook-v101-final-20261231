# CHUNKS_MANIFEST · givegpt.rar · base64 分块（7 块）

**目标文件**：`givegpt.rar`，38482 字节，SHA-256 `6d0986f07cf75dc8245f5eb8ffe7c5e1f939ef6d5d75cf0f87337d2f58baaccc`。
**拼法**：按 part01 → part07 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 51312 个字符的 base64 串；`base64.b64decode(...)` 后应为 38482 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `7acd70dacd41225a1ba4d46855d1ab2bf667416e4ac2f3d07a8262a65d340a29` | 6000 | `7c5d0f815b20b07256fb5ee8bc4743ed408c3f9e515812cb6ee132a541281534` |
| `part02.txt` | 8000 | `4906d71b98c7a8bd7408df8a967dc9056ee2bae069a1ecfd43ac0b7cf9499e9d` | 6000 | `277cdef0804b8a7d1429d758890bdfd532c0727d50e02292c526b91a02b951e5` |
| `part03.txt` | 8000 | `200e13c6e0d1fec4482a52b5626a334ecb7aff2c3c35eeea6008615b6e7f88af` | 6000 | `6a0f6be24338ed2d08a92e372c39a32fb8efaa09ed2a1bc51674c3d196c6d273` |
| `part04.txt` | 8000 | `45129a6fc7a5cfa3941c190a2ff8db2387d113604c5d851f26851a4153f03b3f` | 6000 | `a8a5b30d06788864c901e0d755c0401d5aa16332d0cde42a257be7b1d6834721` |
| `part05.txt` | 8000 | `30c6d5589177a344b396d0d8312e08d4d7fb1012872f896eac9be70f83f75a91` | 6000 | `01fb0fca6a93292d640522e15845758fee38b31502d209049776ff345eb26b4c` |
| `part06.txt` | 8000 | `62a53e2ae52140da703dc343d4a2a1e43460d1559e857ad37b46c3bc0de73aef` | 6000 | `ece9cbc146b9fd2120b174530658279bfab56facc627294f6244cefdcd56bb1c` |
| `part07.txt` | 3312 | `7afa37b01f1f538aa919f8fbb792fd2cab9da344df64b0e1ac8dde0dd68a80a1` | 2482 | `848a894dcac061cf856382f0644515556e1d8f0da75982e93329d250eef27388` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "7acd70dacd41225a1ba4d46855d1ab2bf667416e4ac2f3d07a8262a65d340a29", "decoded_bytes": 6000, "decoded_sha256": "7c5d0f815b20b07256fb5ee8bc4743ed408c3f9e515812cb6ee132a541281534"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "4906d71b98c7a8bd7408df8a967dc9056ee2bae069a1ecfd43ac0b7cf9499e9d", "decoded_bytes": 6000, "decoded_sha256": "277cdef0804b8a7d1429d758890bdfd532c0727d50e02292c526b91a02b951e5"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "200e13c6e0d1fec4482a52b5626a334ecb7aff2c3c35eeea6008615b6e7f88af", "decoded_bytes": 6000, "decoded_sha256": "6a0f6be24338ed2d08a92e372c39a32fb8efaa09ed2a1bc51674c3d196c6d273"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "45129a6fc7a5cfa3941c190a2ff8db2387d113604c5d851f26851a4153f03b3f", "decoded_bytes": 6000, "decoded_sha256": "a8a5b30d06788864c901e0d755c0401d5aa16332d0cde42a257be7b1d6834721"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "30c6d5589177a344b396d0d8312e08d4d7fb1012872f896eac9be70f83f75a91", "decoded_bytes": 6000, "decoded_sha256": "01fb0fca6a93292d640522e15845758fee38b31502d209049776ff345eb26b4c"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "62a53e2ae52140da703dc343d4a2a1e43460d1559e857ad37b46c3bc0de73aef", "decoded_bytes": 6000, "decoded_sha256": "ece9cbc146b9fd2120b174530658279bfab56facc627294f6244cefdcd56bb1c"}, {"part": "part07.txt", "chars": 3312, "text_sha256": "7afa37b01f1f538aa919f8fbb792fd2cab9da344df64b0e1ac8dde0dd68a80a1", "decoded_bytes": 2482, "decoded_sha256": "848a894dcac061cf856382f0644515556e1d8f0da75982e93329d250eef27388"}]
```

