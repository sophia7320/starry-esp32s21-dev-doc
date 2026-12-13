# feat(riscv32): bring up single-core ArceOS QEMU test path

- PR：<https://github.com/rcore-os/tgoskits/pull/3318>
- 目标分支：`rcore-os/tgoskits` `dev`
- 来源分支：`feat/riscv32-qemu-bringup`
- 状态：`OPEN`、`MERGEABLE`、`BLOCKED`（等待审查）
- 基线：已并入上游 `dev` `e6d8b09a1`

## 背景

ESP32-S31 是 32 位 RISC-V SoC。板级移植需要一条板无关的 RV32 验证路径：
在 QEMU `virt` 单 hart 上让 ArceOS 完整启动并通过测试批次。

## 方案

### 构建与目标

- `axbuild` 增加 riscv32 `ArchSpec`、bare/std 目标与交叉编译规格。
- 裸机目标使用 `riscv32imac-unknown-none-elf` + `-Z build-std=core,alloc`；
  std 目标使用 `riscv32gc-unknown-linux-musl` JSON。
- RV32 的 direct host initramfs/cmdline 在共享 QEMU 启动出口降为 `-initrd`/`-append`。

### ax-atomic

新增 `components/ax-atomic`：64 位目标重导出 core；RV32 的 64 位原子由
`portable-atomic` 提供，按 `single-core`/`smp`/`fallback` 选择实现。

### axcpu

- RISC-V 后端统一到 `arch/riscv/`，公共汇编与寄存器层共享，位宽语义留在子目录。
- Sv32 页表、satp 安装、TLB 刷新。
- RV32 浮点上下文保存/恢复（`FpState`、`fsw`/`flw`/`fmv.w.x`）。
- 陷阱帧、页错误、断点与 IRQ 分发；用户拷贝汇编按位宽选择。
- TLS `.tdata`/`.tbss` 8 字节对齐；lockdep class/subclass 分开存储。

### someboot / somehal

- someboot 上移 RISC-V 公共语义，RV32 入口生成标准 Image 头并使用固件 FDT。
- SBI 控制台经 `ArchConsoleOps` 状态机输出，MMU 切换期间保持 `Relocating`。
- somehal 合并 RV32/RV64：FDT、16550、PLIC/CLINT、SBI timer、外部中断后端抽象。

### 测试套件

- RV32 批次使用 `-smp 1`、`max_cpu_num = 1`。
- SMP-only 用例在运行时按 CPU 数判断并打印跳过原因，单核批次记为 pass。
- 32 位安全的 `timespec` 构造与分配大小。

## 验证

```bash
cargo xtask arceos test qemu --arch riscv32 -g rust   # 6/6
cargo xtask arceos test qemu --arch riscv64 -g rust   # 6/6
cargo xtask test                                      # 97 个包全部通过
cargo xtask clippy --package somehal --package ax-driver --package ax-task \
  --package axfs-ng-vfs --package someboot --package axbuild --jobs 2   # 99 项检查通过
cargo fmt --all                                       # 通过
```

## 范围与限制

- 只支持单 hart；RV32 SMP 未启用。
- SMP-only 用例在单核下跳过，未实际执行。
- 不包含 StarryOS 内核、ESP32-S31 板级与 RV32 ktest。
- RV32 不启用 PCI/ACPI；QEMU 使用 virtio-mmio。
