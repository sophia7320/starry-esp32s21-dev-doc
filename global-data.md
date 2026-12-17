# 项目全局数据

本文件记录跨阶段共享的关键常量与外部元数据。数值以工作区代码、厂商分区表与发布包为准；
操作步骤见各阶段文档。

## 1. 板卡与 SoC

| 项 | 值 |
|---|---|
| 模组 | ESP32-S31-WROOM-3-N16R16V |
| CPU | 2×RV32IMAFC @ 320 MHz；操作系统只使用 hart1 |
| ISA | RV32IMAFC；F 无 D，软浮点；Sv32 |
| PSRAM | 16 MiB @ `0x50000000`；非缓存别名 `0xC0000000` |
| SRAM | 512 KiB @ `0x2F000000` |
| Flash | 16 MiB |
| UART0 | `0x2038A000`，115200 8N1 |
| CLIC | S 窗口 `0x10A01000`（DTB `riscv,clic`）；timer 输入 5，软件中断输入 1 |
| 定时器 | `time`/`timeh`，320 MHz |
| 异常委托 | `MEDELEG=0xb100`（U-ecall、取指/load/store page fault） |
| 启动链 | ROM → ESP-IDF bootloader → loader（factory `0x50000`）→ OpenSBI fw_jump `0x50F00000` → 内核 `0x50000000` |
| OpenSBI | 1.9 / SBI 3.0；`FW_TEXT_START=0x50F00000`、`FW_JUMP_ADDR=0x50000000`；DBCN console |

## 2. 物理内存与保留区

| 项 | 地址 | 大小 |
|---|---|---|
| 内核可用 RAM 上界 | `0x50E78000` | — |
| pstore | `0x50E78000` | 32 KiB |
| fw-heap | `0x50E80000` | 256 KiB |
| guard | `0x50EFF000` | 4 KiB |
| OpenSBI | `0x50F00000` | 192 KiB |
| DMA pool | `0x2F040000` | 56 KiB |
| trap SRAM | `0x2F04E000` | 8 KiB |

内嵌 DTB 的 memory 节点：`0x50000000..0x50E78000`。

## 3. 板级地址空间

| 构建 | 内核虚拟地址 | 物理加载 | 直接映射基址 |
|---|---|---|---|
| ArceOS（非 uspace） | `0x50000000`（恒等） | `0x50000000` | `0`（恒等） |
| ArceOS `esp32s31-uspace` | `0xC0000000` | `0x50000000` | `0x60000000` |
| StarryOS | `0xC0000000` | `0x50000000` | `0x60000000` |

StarryOS 板级布局：

| 区域 | 地址 |
|---|---|
| 直接映射 | `0xB0000000..0xB0E78000`（=`0x60000000 + PA`） |
| 内核镜像 | `0xC0000000`（→ `0x50000000`） |
| 用户空间 | `0x00001000..0x60000000`（1.5 GiB） |
| 用户栈 | 最大 8 MiB，栈顶上限 `0x60000000` |
| 信号跳板 | `0x5F000000` |

约束：`PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`。

## 4. Flash 分区表

当前板级分区表 `tgoskits/scripts/esp32s31/partition-table.csv`（在厂商表
`esp32-s31-linux/bootloader/partitions-esp32s31.csv` 的基础上将 `linux` 从 4 MiB 扩展为
5 MiB，`rootfs` 与 `data` 随之后移）：

| 分区 | 偏移 | 大小 |
|---|---|---|
| nvs | `0x9000` | 24 KiB |
| phy_init | `0xF000` | 4 KiB |
| opensbi | `0x10000` | 256 KiB（loader 只拷贝前 192 KiB） |
| factory（loader） | `0x50000` | 1792 KiB |
| linux（payload） | `0x210000` | 5 MiB |
| linux manifest | `0x70F000` | 分区末 4 KiB |
| rootfs | `0x710000` | 8 MiB |
| data | `0xF10000` | 960 KiB |

## 5. Loader 载荷契约

| 项 | 值 |
|---|---|
| 内核拷贝地址 | `0x50000000` |
| 头 magic | `0x30 = "RISCV\0\0\0"`，`0x38 = 0x05435352` |
| 内存跨度 | `u64 @ 0x10`；要求 `image_size <= span` 且 `0x50000000 + span <= 0x50E80000` |
| 清单位置 | `linux` 分区末 12 B（`0x70F000 + 0xFF4`；阶段 2 的 4 MiB 分区为 `0x60F000 + 0xFF4`） |
| 清单格式 | `{magic 0x455A4953, image_size, crc32}`；CRC32 覆盖 `image_size` 字节，初值 0 |

## 6. 写入条目

| 地址 | 产物 | 约束 |
|---|---|---|
| `0x0` | `flash.bin` | 整片镜像，单次写入 |
| `0x2000` | `bootloader.bin` | 仅整包 |
| `0x8000` | `partition-table.bin` | 改分区表时 |
| `0x10000` | `opensbi.bin` | 仅整包 |
| `0x50000` | `s31-linux-loader.bin` | 仅整包 |
| `0x210000` | `Image` | 常规内核更新 |
| `0x70F000` | `linux.size` | 必须最后写入；阶段 2 的 4 MiB 分区为 `0x60F000` |
| `0x710000` | `rootfs.squashfs` | 仅整包 |

## 7. 社区 Linux 发布数据

| 项 | 值 |
|---|---|
| 项目 | `annoyedmilk/esp32-s31-linux`，<https://github.com/annoyedmilk/esp32-s31-linux> |
| 本工作区源码检出 | `v1.0.0-rc3`（`ffb044c`） |
| 刷写发布包 | `esp32s31-linux-v0.11.0-esp32s31-flash/`（v0.11.0，UART only） |
| `bootloader.bin` | 23 024 B |
| `partition-table.bin` | 3 072 B |
| `opensbi.bin` | 134 012 B |
| `s31-linux-loader.bin` | 1 504 048 B |
| `Image` | 3 982 276 B |
| `linux.size` | 4 096 B |
| `rootfs.squashfs` | 8 298 496 B |
| `flash.bin` | 14 655 488 B |
| 上游刷写说明 | `FLASH.txt` 使用 `esptool==5.5.0` |

## 8. 工具与版本

| 工具 | 版本/参数 |
|---|---|
| `espflash` | 4.7.0（`~/.cargo/bin/espflash`）；`-c esp32s31`；`-B 921600` |
| Rust | `nightly-2026-11-13`（仓库 `rust-toolchain.toml`） |
| QEMU | `qemu-system-riscv32` 11.1.4 |
| `dtc` | DTC v1.8.1（`/usr/bin/dtc`） |
