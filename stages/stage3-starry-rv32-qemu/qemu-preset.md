# QEMU 预设与启动参数

## 预设

`scripts/axbuild/src/starry/config/presets/qemu_riscv32.rs`：

| 项 | 值 |
|---|---|
| 名称 | `qemu-riscv32` |
| 内核加载 | `0x8040_0000` |
| 内核虚拟地址 | `0xF000_0000` |
| 直接映射基址 | `0x6000_0000` |
| 设备 | `ax-driver/serial` |
| CPU | `max_cpu_num = 1` |

`presets/mod.rs` 将 `TARGET_RISCV32` 映射到该预设。

## 启动参数

RV32 的 direct host initramfs/cmdline 不被 `ostool` 接受。共享启动边界
`context::run_qemu_captured` 在真正启动 QEMU 前把 `boot.initramfs`/`boot.cmdline`
降为 `-initrd`/`-append`；QEMU 通过 `/chosen` 交给 someboot。Starry 测试 runner
也调用同一转换。
