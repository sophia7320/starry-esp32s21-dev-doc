# QEMU 预设与启动参数

## 1. 预设

`scripts/axbuild/src/starry/config/presets/qemu_riscv32.rs`：

| 字段 | 值 |
|---|---|
| `name` | `qemu-riscv32` |
| `common` | `QEMU_RISCV32` board、`log = Info`、`max_cpu_num = 1` |
| `features` | `ax-driver/serial` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR` | `0x8040_0000` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` | `0xF000_0000` |
| `SOMEBOOT_RISCV32_PAGE_OFFSET` | `0x6000_0000` |
| `fit_its` | `None` |

`presets/mod.rs` 把 `TARGET_RISCV32` 映射到该预设，`parse_test_target` 把
`riscv32` 加入支持的 Starry QEMU 目标。

## 2. 地址选择

- QEMU RAM `0x8000_0000..0x9000_0000`（256 MiB）；
- 直接映射 `0x6000_0000 + PA` → `0xE000_0000..0xF000_0000`；
- 内核镜像 `0xF000_0000`，与直接映射终点相邻；
- 满足 `PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`，32 位不发生回绕；
- 若直接映射基址取 `0xC000_0000`，256 MiB RAM 会覆盖内核镜像地址，不可用。

## 3. 启动参数

RV32 的 direct host initramfs/cmdline 不被 `ostool` 接受。共享启动边界
`context::run_qemu_captured` 在 QEMU 启动前把 `boot.initramfs`/`boot.cmdline`
降为 `-initrd`/`-append`；QEMU 通过 `/chosen` 提供给 someboot。

Starry 测试 runner 也在 `qemu_run.rs` 中调用 `apply_riscv32_direct_boot_args`；
转换使用 `Option::take()`，与共享边界的调用不冲突。

## 4. 与板级预设的差异

| 项 | QEMU | 板级 |
|---|---|---|
| 加载地址 | `0x8040_0000` | `0x5000_0000` |
| 内核虚拟地址 | `0xF000_0000` | `0xC000_0000` |
| 设备 | `ax-driver/serial` | 无 UART 驱动，SBI console |
| 中断 | PLIC/CLINT、标准 `sie/sip` | CLIC、无 `sie/sip` 依赖 |
| initramfs | `-initrd` → `/chosen` | 未提供 |
