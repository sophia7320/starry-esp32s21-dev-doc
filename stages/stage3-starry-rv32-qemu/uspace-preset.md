# 板级 uspace 预设（阶段 3 试验）

为 StarryOS 32 位适配验证高位内核布局，阶段 3 引入 someboot 可配置的高半区参数与
ArceOS `esp32s31-uspace` 预设。该预设只做构建验证，未在板上运行。

## 1. someboot 高位布局

`platforms/someboot/build.rs::prepare_riscv32`：

| 环境 | 默认 | 语义 |
|---|---|---|
| `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR` | `0x8040_0000` | 物理加载地址 |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` | `0xC000_0000` | uspace/hv 构建的链接地址 |
| `SOMEBOOT_RISCV32_PAGE_OFFSET` | `0xC000_0000` | uspace/hv 构建的直接映射基址 |

- 只有 `uspace`/`hv` 构建读取 VADDR 与 PAGE_OFFSET；
- 非 uspace 构建仍取 `kernel_vaddr = kernel_paddr`、`page_offset = 0`；
- 生成的 `defines.rs` 暴露 `VM_LOAD_ADDRESS`、`KERNEL_LOAD_ADDRESS`、
  `KERNEL_PAGE_OFFSET`。

## 2. `esp32s31-uspace` 预设

`scripts/axbuild/src/arceos/config/presets/esp32s31.rs`：

| 字段 | 值 |
|---|---|
| `name` | `esp32s31-uspace` |
| `features` | `ax-std/uspace` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR` | `0x50000000` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` | `0xC0000000` |
| `SOMEBOOT_RISCV32_PAGE_OFFSET` | `0x60000000` |
| `SOMEBOOT_BUILTIN_DTB` | `components/ax-config/src/boards/esp32s31.dtb` |

约束：`PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`；板级 RAM 终点 `0x50E78000`，
直接映射终点 `0xB0E78000`，低于内核镜像 `0xC0000000`。

## 3. StarryOS 使用的高位参数

Starry 预设与本试验共用同一 someboot 参数：

| 构建 | VADDR | PAGE_OFFSET |
|---|---|---|
| Starry QEMU | `0xF0000000` | `0x60000000` |
| Starry 板级 | `0xC0000000` | `0x60000000` |

## 4. 验证状态

- `cargo xtask arceos build --preset esp32s31-uspace` 可构建；
- 未在实板运行；Starry 板级启动属于阶段 4。
