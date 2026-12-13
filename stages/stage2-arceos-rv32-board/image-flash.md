# 镜像与烧写契约

## 1. Image 头

someboot RV32 的 `.head.text` 提供标准 RISC-V Image 头：

| 偏移 | 字段 | 板级值 |
|---|---|---|
| `0x00` | `code0` | `auipc t0, %pcrel_hi(kernel_entry)` |
| `0x04` | `code1` | `jalr zero, %pcrel_lo(...)` |
| `0x08` | `text_offset` | `0` |
| `0x10` | `image_size` | `__kernel_load_end - _head` |
| `0x18` | `flags` | `0` |
| `0x20` | `version` | `2` |
| `0x24` | reserved | `0` |
| `0x28` | reserved | `0` |
| `0x30` | `magic` | `0x005643534952`（`"RISCV\0\0\0"`） |
| `0x38` | `magic2` | `0x05435352` |
| `0x3c` | reserved | `0` |

## 2. 清单

| 项 | 值 |
|---|---|
| 位置 | `linux` 分区末 12 字节（`0x70F000 + 0xFF4`） |
| 结构 | `struct { u32 magic; u32 image_size; u32 image_crc32; }`（小端） |
| magic | `0x455A4953`（`"SIZE"`） |
| CRC | `esp_rom_crc32_le(0, image, image_size)`，覆盖 `image_size` 字节 |

## 3. loader 校验

1. 读取分区末 12 字节并校验 magic；
2. `image_size >= 0x3c` 且 `image_size <= part->size - 12`；
3. 按 `image_size` 拷贝到 `0x50000000`；
4. 校验 CRC32；
5. 校验 `0x38` magic2；
6. 读取 `u64 @ 0x10` 的 span：`span >= image_size` 且
   `0x50000000 + span <= 0x50E80000`。

任一失败 loader 中止，不启动 OpenSBI 之后的流程。

## 4. 写入位置

| 地址 | 产物 | 说明 |
|---|---|---|
| `0x210000` | `Image` | 5 MiB `linux` 分区 |
| `0x70F000` | `linux.size` | 分区末 4 KiB，最后写入 |

完整发布包还包含 bootloader（`0x2000`）、分区表（`0x8000`）、OpenSBI（`0x10000`）、
loader（`0x50000`）与 rootfs（`0x710000`）；具体数据见 `global-data.md`。

## 5. 尺寸约束

`linux` 分区 5 MiB（阶段四扩展，见 `scripts/esp32s31/partition-table.csv`），可用载荷 = 5 MiB − 12 B。StarryOS 默认 `opt-level=3` 产物超出该上限，
板级预设因此使用 `-Copt-level=z`。ArceOS hello 构建不触发该限制。

## 6. 打包

- `someboot` 入口与链接脚本决定 Image 头与镜像末尾；
- 清单由构建产物计算 CRC32 后写入 `linux.size`；
- `demo/pack.py` 是同一契约的参考实现（`PART_SIZE = 0x400000`、
  `FLASH_MANIFEST = 0x60F000`，对应 4 MiB 厂商分区；板级 5 MiB 分区清单为 `0x70F000`）；
- `tgoskits` 侧不提供独立打包脚本，构建后按上述偏移与清单格式封装。

## 7. 刷写

工具与命令见 `global-data.md`（espflash 4.7.0，`-c esp32s31`、`-B 921600`）。
约束：

- 清单必须最后写入；
- 仅更新内核时不动 bootloader、OpenSBI、loader、rootfs、data；
- 修改分区表时先写 `partition-table.bin`（`0x8000`）。

## 8. 构建后打包（预设驱动）

`axbuild` 在构建成功后执行预设环境 `AXBUILD_POST_BUILD` 指向的脚本：

- `scripts/esp32s31/pack.py`：objcopy 生成 `Image`，校验 RISC-V Image 头（`0x30`/`0x38`）、
  内存跨度与分区容量，写入 4096 字节 `linux.size`（末 12 字节清单）；
- 输出目录由 `ESP32S31_OUT_SUBDIR` 指定（ArceOS 为 `target/esp32s31-arceos`）；
- `ESP32S31_PARTITION_SIZE` 由预设给出（阶段二为 `0x400000`）。

```bash
cargo xtask arceos build --preset esp32s31
# target/esp32s31-arceos/Image
# target/esp32s31-arceos/linux.size  -> flash 0x60F000
```
