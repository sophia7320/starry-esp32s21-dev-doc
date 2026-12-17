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

## 5. QEMU 直接启动参数交接

`ostool 0.33.1` 原生支持 RV32 的 direct host initramfs/cmdline handoff。处理流程：

```mermaid
flowchart LR
  A[载入 QemuConfig] --> B[注入 backtrace map]
  B --> C[run_qemu_captured]
  C --> D[boot.initramfs / boot.cmdline 保留在 QemuConfig]
  D --> E[ostool run_qemu]
  E --> F[QEMU -initrd / -append]
  F --> G[QEMU /chosen 交给 someboot]
```

实现要点：

- 依赖 crates.io `ostool 0.33.1`，不 vendor、不 patch。
- `axbuild` 不按目标架构改写 `boot.initramfs` 或 `boot.cmdline`，也不向 `qemu.args`
  注入对应的 `-initrd`/`-append`。
- `context::run_qemu_captured`（`run_qemu` 与 `run_qemu_with_axtest_coverage` 的共同出口）
  和 `run_prepared_qemu` 将 `QemuConfig` 直接交给 `ostool::run::qemu::run_qemu`；ostool 为
  direct 内核加载路径生成 QEMU 的 `-initrd` 与 `-append` 参数。
- backtrace map 注入在调用 ostool 之前完成；map 注入创建的 initramfs 继续通过
  `boot.initramfs` 传递。
- QEMU 把 `-initrd`/`-append` 写入 `/chosen`，someboot 从
  `/chosen/linux,initrd-start` 与 `linux,initrd-end` 读取归档范围。

### ostool 本机服务

- `ostool 0.33.1` 的 QEMU、U-Boot 和开发板 runner 依赖每用户本机服务。
- `axbuild` 在 QEMU、本地 U-Boot 和 local board endpoint 运行前检查本机服务；远程 http(s)
  board endpoint 不启动本机服务。
- 已有可用服务时直接复用；否则派生独立的 `tg-xtask` 服务子进程（内部环境标记进入
  `ostool_service::lifecycle::run()`），其生命周期独立于启动它的命令，并发命令共享同一服务。
- 宿主机不需要安装 `ostool` CLI。
- `tg-xtask` 入口统一监听 SIGINT：终止当前命令并以 130 退出，当前命令 future 被丢弃以关闭
  runner 连接；服务子进程在独立进程组中运行并自行处理 SIGINT。

## 6. 不变量

- 所有架构的 QEMU 直接启动参数走同一条 ostool 原生交接路径，不存在按架构分支的降级逻辑。
- 空的 `boot.initramfs` 或 `boot.cmdline` 不生成 QEMU 参数。
- 参数交接发生在 `to_bin`、ELF 产物准备与 symbol map 生成之后，不改变构建产物。
