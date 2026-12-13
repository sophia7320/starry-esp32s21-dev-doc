# 镜像与烧写契约

内核产物的 RISC-V Image 头由 someboot 链接/入口布置提供；烧写要求：

| 项 | 值 |
|---|---|
| 内核写入地址 | flash `0x210000`（4 MiB `linux` 分区） |
| 清单写入地址 | flash `0x60F000`（分区末 4 KiB，末 12 字节为清单） |
| 清单 | `{magic 0x455A4953, image_size, crc32}`，CRC32 覆盖 `image_size` 字节，初值 0 |
| 头校验 | `0x38 = 0x05435352`；`u64 @ 0x10` 为内存跨度 |
| 写入顺序 | 先写 Image，最后写清单 |

```bash
espflash write-bin -c esp32s31 -p PORT -B 921600 0x210000 Image
espflash write-bin -c esp32s31 -p PORT -B 921600 0x60F000 linux.size
```

仓库内 `demo/pack.py` 生成 demo 的 `Image` 与 `linux.size`（同一清单格式与偏移）；
`tgoskits` 侧不提供独立的打包脚本，板级镜像由构建产物按上述契约封装。
