# 构建与目标

## 1. 架构描述

`scripts/axbuild/src/context/arch.rs` 的 `ARCH_SPECS` 增加 riscv32 条目：

| 字段 | 值 |
|---|---|
| `arch` | `riscv32` |
| `target` | `riscv32imac-unknown-none-elf` |
| `llvm_target` | `riscv32-linux-musl` |
| `rust_musl_target` | `riscv32gc-unknown-linux-musl` |
| `qemu_user_binaries` | `qemu-riscv32-static`、`qemu-riscv32` |
| `linux_qemu.binary` | `qemu-system-riscv32` |
| `linux_qemu.machine` | `virt` |

`validate_supported_target` 与 `--arch` 取值列表同步包含 riscv32。

## 2. 目标规格

| 目标 | 用途 | 关键字段 |
|---|---|---|
| `scripts/targets/bare/riscv32imac-unknown-none-elf.json` | 裸机内核 | `features = "+m,+a,+f,+c,+zicsr,+zifencei"`，`max-atomic-width = 32` |
| `scripts/targets/std/pie/riscv32gc-unknown-linux-musl.json` | ArceOS/Starry std 构建 | 同上，`os = linux`，PIE |

`+f` 使浮点寄存器可用；`max-atomic-width = 32` 决定 `target_has_atomic`，是 `ax-atomic` 与
各 crate 原子导入分支的依据。

## 3. 裸机与 std 构建

| 组件 | 行为 |
|---|---|
| `build/bare_build.rs` | RV32 freestanding 目标走 `-Z build-std=core,alloc`；`bare_target_requires_bin` 识别 riscv32 |
| `build/info.rs` | `target.starts_with("riscv64")` 的分支与 `BareKernelLinkMode::rustflags` 扩展到 rv32；栈大小等构建产物环境由该层落地 |
| `build/std_build.rs` | `riscv32*` 映射到 `riscv32gc-unknown-linux-musl` 与 `riscv32-linux-musl` 工具前缀，返回 JSON 目标路径 |
| `context/arch.rs` | 交叉编译规格与 QEMU 规格选择 |

RV32 内核不在宿主安装 std target；`build-std` 用 `rust-src` 组件按目标 JSON 编译。

## 4. 预设

| 预设 | 关键参数 |
|---|---|
| ArceOS `qemu-riscv32` | `max_cpu_num = 1`、`log = Warn`、`package = arceos-helloworld`、`freestanding = true`、`to_bin = false` |
| Starry `qemu-riscv32` | `KERNEL_LOAD_PADDR = 0x80400000`、`KERNEL_LOAD_VADDR = 0xF0000000`、`PAGE_OFFSET = 0x60000000`、`ax-driver/serial`、`max_cpu_num = 1` |

ArceOS 应用配置 `apps/arceos/helloworld/qemu-riscv32.toml`：
`-machine virt -cpu rv32 -m 256M -smp 1 -nographic -serial mon:stdio`，成功匹配 `Hello, world!`。

## 5. QEMU 启动参数降级

`ostool` 0.32 拒绝 RV32 的 direct host initramfs/cmdline 交接。处理流程：

```mermaid
flowchart LR
  A[载入 QemuConfig] --> B[注入 backtrace map]
  B --> C[run_qemu_captured]
  C --> D{target stem 以 riscv32 开头?}
  D -- 是 --> E[boot.initramfs → -initrd<br/>boot.cmdline → -append]
  D -- 否 --> F[保持字段]
  E --> G[ostool run_qemu]
  F --> G
```

实现要点：

- `execution/qemu/boot.rs::apply_riscv32_direct_boot_args(qemu, target)`：用
  `Path::file_stem` 取目标名，兼容 `riscv32imac-unknown-none-elf` 与
  `.../riscv32gc-unknown-linux-musl.json` 两种形式；
- 转换使用 `Option::take()`，重复调用无副作用；
- 调用点位于 `context::run_qemu_captured`：`run_qemu`、`run_qemu_with_axtest_coverage`、
  `run_prepared_qemu` 的共同出口，且在 backtrace map 注入之后（map 注入可能创建 initramfs，
  必须先注入再降级）；
- QEMU 把 `-initrd`/`-append` 写入 `/chosen`，someboot 从
  `/chosen/linux,initrd-start` 与 `linux,initrd-end` 读取归档范围。

## 6. 不变量

- 任一 QEMU 启动路径最多执行一次有效降级；空字段不生成参数。
- 非 riscv32 目标完全不受影响。
- 降级发生在 `to_bin`、ELF 产物准备与 symbol map 生成之后，不改变构建产物。
