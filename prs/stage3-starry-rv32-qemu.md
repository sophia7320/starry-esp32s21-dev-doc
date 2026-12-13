# feat(starry): bring up StarryOS RV32 on QEMU

- PR：https://github.com/rcore-os/tgoskits/pull/3375
- 目标分支：`dev`
- 来源分支：`feat/starry-rv32-qemu`
- 状态：`OPEN`、`MERGEABLE`
- 权威来源：GitHub PR 描述（本文件与其同步）

---

> 堆叠关系：基于 #3318（阶段一）与 #3368（阶段二）。合并顺序 #3318 → #3368 → 本 PR；前两者合并后本 PR 的 diff 只包含阶段三改动。

## 背景

阶段一提供板无关 RV32 支持，阶段二完成 ESP32-S31 板级 ArceOS 适配。StarryOS 需要：

- 32 位内核配置与用户空间布局；
- 32 位 syscall ABI（time64/`*64`、旧编号 syscall、寄存器对参数）；
- ELF32 用户程序加载与 16 字节初始栈对齐；
- 可配置的高位内核布局（QEMU 与板级地址不同）；
- StarryOOS 的 RV32 QEMU 预设与最小 initramfs 测试。

## 方案

### 内核 32 位适配

- `config/mod.rs` 选择 `config/riscv32.rs`：用户空间 1.5 GiB、用户栈 8 MiB、
  信号跳板 `0x5F000000`、内核栈 `0x40000`。
- `syscall/abi.rs` 按位宽选择 `AbiTimespec`；`syscall/mod.rs` 增加
  `dispatch_abi32_extra`（`io_getevents`、`renameat`、`newfstatat`、`fstat`、
  `gettimeofday`、`wait4`）与 64 位参数的寄存器对拼接。
- `ipc/shm.rs` 采用 time64 `ShmidDs`：32 位 96 字节、64 位 112 字节，32 位显式 padding；
  `IPC_SET` 使用 wall time。
- `mm/loader.rs`：ELF32 加载、静态 `ET_EXEC`、初始栈 16 字节对齐；RV32 不做重定位。
- 内核原子统一使用 `ax_atomic`，RV32 启用单核后端。

### 高位布局与 uspace 试验

- someboot 增加 `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` 与
  `SOMEBOOT_RISCV32_PAGE_OFFSET`，只在 uspace/hv 构建生效。
- ArceOS `esp32s31-uspace` 预设：`vaddr = 0xC0000000`、`PAGE_OFFSET = 0x60000000`、
  `ax-std/uspace`；只做构建验证。

### Starry QEMU

- 预设 `qemu-riscv32`：加载 `0x80400000`、镜像 `0xF0000000`、直接映射 `0x60000000`、
  `ax-driver/serial`、单 hart。
- `parse_test_target` 接受 `riscv32`；QEMU 启动前把 initramfs/cmdline 降为
  `-initrd`/`-append`。
- 用例 `rv32-initramfs`：静态 ELF32 init，成功输出 `STARRY_RV32_INIT_PASSED`。
- 用例 `rv32-dynamic-shell`：`#!/bin/sh` 脚本经动态 BusyBox 1.38.0（musl riscv32-sf）
  执行，成功输出 `STARRY_RV32_DYNAMIC_SH_PASSED`；解释器由 `PT_INTERP` 映射，
  auxv 提供 `AT_PHDR`/`AT_ENTRY`/`AT_BASE`。

## 验证

```bash
cargo xtask starry test qemu --arch riscv32   # 2/2
cargo xtask arceos build --preset esp32s31    # 通过（阶段二回归）
```

QEMU 日志：内核完成虚拟内存、设备与中断、调度器、pseudofs 与 `ax-net` 初始化后进入用户态；
静态 init 输出成功标记；动态 shell 经 musl 重定位后输出成功标记。

## 范围与限制

- 只覆盖单个 QEMU initramfs 用例；RV32 LTP/ABI 全量回归与 RV32 ktest 未覆盖。
- 单 hart；RV32 SMP 未启用。
- RV32 重定位未实现，用户程序必须是静态 `ET_EXEC`。
- 板级 Starry 启动（内嵌 initramfs、CLIC 时间线、flash rootfs）属于阶段四。

