# 阶段 1：ArceOS RV32 QEMU 适配

阶段 1 建立板无关的 RV32 支持，并在 `qemu-system-riscv32 virt` 上让 ArceOS 单 hart 通过测试。
本阶段代码同时是后续所有阶段的公共底座。

## 1. 验收与当前结果

| 项 | 状态 |
|---|---|
| RV32 单核 QEMU 测试 | `6/6` 通过 |
| RV64 完整 QEMU 测试 | `6/6` 通过 |
| 宿主 std 测试 | 97 个包全部通过 |
| 受影响包 clippy | 通过 |

验收命令：

```bash
cargo xtask arceos test qemu --arch riscv32 -g rust
cargo xtask arceos test qemu --arch riscv64 -g rust
cargo xtask test
```

## 2. 构建与目标

### 2.1 架构描述

`scripts/axbuild/src/context/arch.rs` 增加 riscv32 的 `ArchSpec`：

- target：`riscv32imac-unknown-none-elf`；
- 用户态/交叉工具：`riscv32-linux-musl`、`riscv32gc-unknown-linux-musl`；
- QEMU：`qemu-system-riscv32`，machine `virt`。

`scripts/targets/{bare,std/pie}/riscv32*.json` 声明 `+m,+a,+f,+c,+zicsr,+zifencei` 与 `max-atomic-width: 32`。

### 2.2 裸机与 std 构建

- `build/bare_build.rs`：RV32 freestanding 目标走 `-Z build-std=core,alloc`；`to_bin` 识别 riscv32。
- `build/info.rs`：`BareKernelLinkMode::rustflags` 的 RISC-V 分支覆盖 rv32。
- `build/std_build.rs`：rv32 std 映射到 `riscv32gc-unknown-linux-musl` 与 `riscv32-linux-musl` 工具前缀，生成 `std/pie` JSON 目标。
- ArceOS 预设 `qemu-riscv32`：`max_cpu_num = 1`，QEMU 配置 `apps/arceos/helloworld/qemu-riscv32.toml`。

### 2.3 QEMU 启动参数

`ostool` 0.32 拒绝 RV32 的 direct host initramfs/cmdline 交接。`execution/qemu/boot.rs::apply_riscv32_direct_boot_args` 在启动前把：

- `boot.initramfs` → QEMU `-initrd`；
- `boot.cmdline` → QEMU `-append`；

目标按文件 stem 识别（`riscv32*`），兼容 JSON 目标路径。转换在 `context::run_qemu_captured` 执行：这是 `run_qemu`、`run_qemu_with_axtest_coverage`、`run_prepared_qemu` 的公共出口，且位于 backtrace map 注入之后。QEMU 通过 `/chosen` 把 initrd 与 bootargs 交给 someboot。

## 3. ax-atomic

新增 `components/ax-atomic`，为无原生 64 位原子的目标提供统一后端：

- `target_has_atomic = "64"`：整体重导出 `core::sync::atomic::*`，零成本。
- RV32：重导出 core 的 ≤32 位原子类型与 `Ordering`，64 位原子取 `portable_atomic::{AtomicU64, AtomicI64}`。
- 特性互斥：`single-core`、`smp`、`fallback` 只能选一，编译期 `compile_error!`。
- `AtomicExt::try_update`：把统一的更新接口映射到原生 `try_update` 或 portable 的 `fetch_update`。

使用面：ax-block、axfs-ng-vfs、ax-fs-ng、axfs-ramfs、axfs-backends、ax-net、ax-alloc、axlibc、virtio-gpu、ArceOS 测试套件、StarryOS 内核。同一文件不混用 `core`/`std`/`ax_atomic` 三套原子。

## 4. axcpu

### 4.1 目录与共享层

`components/axcpu/src/arch/riscv/` 为 RISC-V 族目录，`current` 按位宽选择 `riscv32`/`riscv64`。共享：`asm.rs`、`barrier.rs`、`boot.rs`、`cache.rs`、`interrupt.rs`、`local_state.rs`、`registers.rs`、`macros.rs`、`kernel_copy.S`、`user_atomic.S`、`user_copy.S`。位宽专用：`context.rs`、`mmu.rs`、`paging/`、`timer.rs`、`capability.rs`、`uspace.rs`、`trap.rs`、`trap.S`、`trap_tls.S`、`entry/`；`riscv64/virtualization/` 不参与 RV32。

### 4.2 Sv32 与陷阱

- Sv32：`Sv32Pte(u32)`，两级页表，`LEVEL_BITS = [10, 10]`，satp 为 32 位 PPN/ASID 编码。
- `canonicalize_vaddr` 使用显式掩码/`checked_shl`，避免 32 位下 `1usize << 32` 溢出。
- `flush_batch`/TLB 刷新按位宽选择实现。
- 陷阱：`trap.S`、`trap_tls.S` 按位宽提供寄存器宽度；`handle_trap` 统一经 `TrapOrigin` 分发。
- 用户拷贝汇编用 `REG_L/REG_S`；`sext.w` 等 64 位指令受 `XLENB` 保护。
- SBI 封装 `sbi_call(eid, fid, [usize; 6])`，64 位参数在 RV32 拆成寄存器对。

### 4.3 浮点与 TLS

- RV32 实现 `FpState`（32 位寄存器 + `fcsr`），保存/恢复使用 `fsw`/`flw`/`fmv.w.x`，移除 `fp-simd is not implemented yet` 限制。
- someboot 链接模板把 RISC-V `.tdata`/`.tbss` 按 8 字节对齐，保证 RV32 TP 相对偏移一致；`PTHREAD_ATTR_SIZE` 按 `libc::pthread_attr_t` 实际大小计算，不再假定 64 位宽度。

### 4.4 lockdep

class key 与 subclass 分开存储，不再把 subclass 压入指针对齐低位；RV32 的 `Location` 指针只有 4 字节对齐。

## 5. someboot 与 somehal

### 5.1 someboot

`platforms/someboot/src/arch/riscv/` 上移公共语义：启动记录、SBI、trap、console、页表、重定位、链接模板；`riscv32/`、`riscv64/` 只保留 `entry.rs` 的寄存器宽度差异。

- RV32 布局参数：`SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR`、`SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR`、`SOMEBOOT_RISCV32_PAGE_OFFSET`；非 uspace 构建取 `kernel_vaddr = kernel_paddr`、`page_offset = 0`。
- `ArchConsoleOps` 的 SBI 控制台：MMU 切换前进入 `Relocating`，切换后完成重映射；early UART 页从普通 RAM 映射中排除并单独建立设备映射。
- RV32 入口生成标准 RISC-V Image 头（`RISCV`、`RSC\x05`、`text_offset`、`image_size`）。

### 5.2 somehal

`platforms/somehal/src/arch/riscv/` 合并 RV32/RV64：

- `irq.rs` 提供外部中断后端抽象（PLIC；AIA/IMSIC 仅 riscv64）与 trap 事务：claim → active token → complete；
- `irq_routing.rs` 统一 `classify_riscv_trap`、CPU-local IRQ 与 PLIC 源转换；
- QEMU RV32 使用 FDT、16550、PLIC/CLINT 与标准 `sie/sip`；
- 所有 S-mode MMIO 通过 `common::ioremap` 建立显式映射。

## 6. ArceOS 运行时与测试套件

- RV32 禁用 ACPI/PCIe 探测，走 FDT；QEMU 使用 virtio-mmio（`virtio-gpu-device`、`virtio-net-device`），不使用 `virtio-gpu-pci`。
- 测试配置 `test-suit/arceos/rust/build-riscv32imac-unknown-none-elf.toml`：`max_cpu_num = 1`、`task_stack_size = 0x40000`、`scheduler_tick_ms = 10`。
- 单核下显式跳过 SMP-only 用例并记为 pass：`mem-stage1-transition`、`task-fair-idle-pull`、`task-fair-wake-idle-sibling`、`task-ipi`、`task-pi-mutex`、`task-rt-policy`、`task-scheduler-irq-window`、`task-cpu-lifecycle`。
- 测试中的 `timespec` 构造与分配大小按 32 位安全取值；task-yield 的 raw-lock 竞争检查仅在 SMP 配置执行。

## 7. 限制

- RV32 SMP 未启用；本阶段只验证单 hart。
- SMP-only 用例在单核下跳过，未实际执行。
- 本阶段不包含 StarryOS 内核、ESP32-S31 板级与 RV32 ktest。
