# 板级身份与预设

## ax-config

- `components/ax-config/src/boards/esp32s31.rs`：
  `Board { id: "esp32s31", target: TARGET_RISCV32 }`。
- `boards/mod.rs` 注册 `ESP32S31`。
- `components/ax-config/src/boards/esp32s31.dts` 与其编译产物 `esp32s31.dtb`：
  - memory：`0x50000000..0x50E78000`；
  - `/cpus`：`timebase-frequency = 320000000`，单 CPU 节点 `reg = <1>`；
  - CLIC：`compatible = "riscv,clic"`，`reg = <0x10A01000 0x1000>`。

pstore、fw-heap、OpenSBI 位于 memory 节点之外，不进入内核内存图。

## axbuild 预设

`scripts/axbuild/src/arceos/config/presets/esp32s31.rs`：

| 预设 | 关键环境 | 用途 |
|---|---|---|
| `esp32s31` | `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR=0x50000000`、`SOMEBOOT_BUILTIN_DTB=components/ax-config/src/boards/esp32s31.dtb` | ArceOS hello，无 uspace |
| `esp32s31-uspace` | 同上，另加 `KERNEL_LOAD_VADDR=0xC0000000`、`PAGE_OFFSET=0x60000000`、`ax-std/uspace` | 高位内核的用户态构建 |

非 uspace 构建由 someboot `prepare_riscv32` 取 `kernel_vaddr = kernel_paddr`、
`page_offset = 0`，因此板级 ArceOS 以 `0x50000000` 恒等映射运行。
