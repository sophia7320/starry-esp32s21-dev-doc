# ESP32-S31 平台、社区 Linux 与刷写

本文件声明式记录 ESP32-S31 硬件、社区 Linux 发布包与刷写工具的元数据，以及 `espflash` 刷写命令。

## 1. ESP32-S31 元数据

| 项 | 值 |
|---|---|
| 板卡/模组 | ESP32-S31-WROOM-3-N16R16V |
| CPU | 2×RV32IMAFC @ 320 MHz；操作系统只使用 hart1 |
| ISA | RV32IMAFC；F 无 D，软浮点；Sv32 |
| PSRAM | 16 MiB @ `0x50000000`；非缓存别名 `0xC0000000` |
| SRAM | 512 KiB @ `0x2F000000` |
| Flash | 16 MiB |
| UART0 | `0x2038A000`，115200 8N1 |
| CLIC | `0x10A01000`（S 窗口，DTB `riscv,clic`）；timer 输入 5，软件中断输入 1 |
| 定时器 | `time`/`timeh`，320 MHz |
| 中断 | 仅 CLIC；`MEDELEG=0xb100`（U-ecall、取指/load/store page fault） |
| 启动链 | ROM → ESP-IDF bootloader → loader（factory `0x50000`）→ OpenSBI fw_jump `0x50F00000` → 内核 `0x50000000` |
| OpenSBI | 1.9 / SBI 3.0；`FW_TEXT_START=0x50F00000`、`FW_JUMP_ADDR=0x50000000`、DBCN console |

物理内存保留：

| 区域 | 地址 | 大小 |
|---|---|---|
| pstore | `0x50E78000` | 32 KiB |
| fw-heap | `0x50E80000` | 256 KiB |
| guard | `0x50EFF000` | 4 KiB |
| OpenSBI | `0x50F00000` | 192 KiB |
| DMA pool | `0x2F040000` | 56 KiB |
| trap SRAM | `0x2F04E000` | 8 KiB |

## 2. 社区 Linux 元数据

| 项 | 值 |
|---|---|
| 项目 | `annoyedmilk/esp32-s31-linux`，<https://github.com/annoyedmilk/esp32-s31-linux> |
| 本工作区源码检出 | `v1.0.0-rc3`（`ffb044c`） |
| 刷写发布包 | `esp32s31-linux-v0.11.0-esp32s31-flash/`（v0.11.0，UART only） |
| 串口 | 同一 UART 口，115200 8N1，root 登录 |
| 发布包内固件 | `bootloader.bin` 23 024 B、`partition-table.bin` 3 072 B、`opensbi.bin` 134 012 B、`s31-linux-loader.bin` 1 504 048 B |
| 发布包内内核 | `Image` 3 982 276 B、`linux.size` 4 096 B（末 12 B 为清单） |
| 发布包内 rootfs | `rootfs.squashfs` 8 298 496 B |
| 整片镜像 | `flash.bin` 14 655 488 B（写入 `0x0`） |
| 上游刷写说明 | `FLASH.txt` 使用 `esptool==5.5.0`；本工作区统一用 `espflash` |

分区表（`partitions-esp32s31.csv`）：

| 分区 | 偏移 | 大小 |
|---|---|---|
| nvs | `0x9000` | 24 KiB |
| phy_init | `0xF000` | 4 KiB |
| opensbi | `0x10000` | 256 KiB（loader 只拷贝前 192 KiB） |
| factory（loader） | `0x50000` | 1792 KiB |
| linux（payload） | `0x210000` | 4 MiB |
| linux manifest | `0x60F000` | 分区末 4 KiB |
| rootfs | `0x610000` | 8 MiB |
| data | `0xE10000` | 1984 KiB |

内核载荷契约：

| 项 | 值 |
|---|---|
| 拷贝地址 | `0x50000000` |
| 头 magic | `0x30 = "RISCV\0\0\0"`，`0x38 = 0x05435352` |
| 内存跨度 | `u64 @ 0x10`；要求 `0x50000000 + span <= 0x50E80000` |
| 清单 | 分区末 12 B：`{magic 0x455A4953, image_size, crc32}`；CRC32 覆盖 `image_size`，初值 0 |

## 3. 刷写工具元数据

| 项 | 值 |
|---|---|
| 工具 | `espflash` |
| 版本 | `espflash 4.7.0` |
| 路径 | `~/.cargo/bin/espflash` |
| 芯片参数 | `-c esp32s31` |
| 端口 | UART0，示例 `/dev/ttyUSB0` |
| 波特率 | `-B 921600` |

## 4. 刷写命令

变量：

```bash
PORT=/dev/ttyUSB0
FLASH=~/.cargo/bin/espflash
```

### 4.1 完整社区发布包

```bash
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x2000   bootloader.bin
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x8000   partition-table.bin
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x10000  opensbi.bin
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x50000  s31-linux-loader.bin
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x210000 Image
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x610000 rootfs.squashfs
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x60F000 linux.size   # 最后写入
```

`flash.bin` 单次写入等价：

```bash
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x0 flash.bin
```

### 4.2 仅更新内核载荷

```bash
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x210000 Image
$FLASH write-bin -c esp32s31 -p $PORT -B 921600 0x60F000 linux.size   # 最后写入
```

约束：

- 清单必须最后写入；loader 读取分区末 12 B 校验镜像大小与 CRC32。
- 只更新内核时不动 bootloader、OpenSBI、loader、rootfs 与 data 分区。
- 需要重写分区表时先写 `partition-table.bin`（`0x8000`），再按上述顺序写其余镜像。
- 写入前断开其他串口工具；写入后复位，串口 115200 8N1 观察启动日志。
