# 构建与目标

## 架构描述

`scripts/axbuild/src/context/arch.rs` 增加 riscv32 的 `ArchSpec`：

- target：`riscv32imac-unknown-none-elf`；
- 用户态/交叉工具：`riscv32-linux-musl`、`riscv32gc-unknown-linux-musl`；
- QEMU：`qemu-system-riscv32`，machine `virt`。

`scripts/targets/{bare,std/pie}/riscv32*.json` 声明 `+m,+a,+f,+c,+zicsr,+zifencei` 与
`max-atomic-width: 32`。

## 裸机与 std 构建

- `build/bare_build.rs`：RV32 freestanding 目标走 `-Z build-std=core,alloc`；`to_bin` 识别 riscv32。
- `build/info.rs`：`BareKernelLinkMode::rustflags` 的 RISC-V 分支覆盖 rv32。
- `build/std_build.rs`：rv32 std 映射到 `riscv32gc-unknown-linux-musl` 与 `riscv32-linux-musl`
  工具前缀，生成 `std/pie` JSON 目标。
- ArceOS 预设 `qemu-riscv32`：`max_cpu_num = 1`，`log = Warn`，QEMU 配置
  `apps/arceos/helloworld/qemu-riscv32.toml`。

## QEMU 启动参数

`ostool` 0.32 拒绝 RV32 的 direct host initramfs/cmdline 交接。
`execution/qemu/boot.rs::apply_riscv32_direct_boot_args` 在启动前把：

- `boot.initramfs` → QEMU `-initrd`；
- `boot.cmdline` → QEMU `-append`。

目标按文件 stem 识别（`riscv32*`），兼容 JSON 目标路径。转换在
`context::run_qemu_captured` 执行：这是 `run_qemu`、`run_qemu_with_axtest_coverage`、
`run_prepared_qemu` 的公共出口，且位于 backtrace map 注入之后。
QEMU 通过 `/chosen` 把 initrd 与 bootargs 交给 someboot。
