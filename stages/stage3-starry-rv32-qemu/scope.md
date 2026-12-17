# 本阶段范围

阶段三按早期 A-6 验收：QEMU RV32 上跑通静态测试程序与动态 musl `/bin/sh`。

## 已完成

- RV32 内核构建与启动（Sv32、trap、调度、pseudofs、net 初始化）；
- 32 位 syscall 入口、RISC-V32 Linux syscall 表（未声明编号返回 `ENOSYS`）、64 位参数寄存器对；
- `IpcPerm`（36/48 字节）与 `ShmidDs`（84/112 字节）Linux 布局断言，`shm_atime`/`shm_dtime`/`shm_ctime` 使用 wall-clock 秒；
- 静态 ELF32 用户程序加载与 16 字节初始栈对齐；
- `/chosen` initramfs 交接与 host initramfs 所有权转移；
- 静态用例 `rv32-initramfs`：静态 ELF32 init 输出成功标记；
- 动态用例 `rv32-dynamic-shell`：`#!/bin/sh` 脚本经动态 BusyBox（musl riscv32-sf）
  执行并输出成功标记；
- ABI 用例 `rv32-abi`：静态 ELF32 探针验证共享内存状态布局、wall-clock 时间戳
  与原始 syscall `ENOSYS`；
- 持续集成：`.github/ci/checks/starry.toml` 注册 `starry:riscv32` QEMU 任务；容器构建
  `riscv32-softmmu` 并在 preflight/`check-env` 校验 `qemu-system-riscv32`；未注册架构
  路径回退到已注册 OS QEMU 检查，影响目标按 OS 实际检查声明划分。

## 动态用户态机制

- 内核按 `PT_INTERP` 解析 `/lib/ld-musl-riscv32-sf.so.1`，映射主程序与解释器，
  通过 auxv 提供 `AT_PHDR`/`AT_PHENT`/`AT_PHNUM`/`AT_ENTRY`/`AT_BASE`；
- 主程序与解释器的相对/跳转重定位由 musl 链接器完成；
- 内核侧 `apply_relocations` 仅用于无解释器的静态 PIE，目前只实现 riscv64；
  ELF32 动态用例不依赖该路径。

## 未完成 / 未覆盖

- ELF32 静态 PIE（无 `PT_INTERP`）的内核侧重定位未实现；A-6 不要求。
- RV32 LTP/ABI 全量回归。
- RV32 ktest。
- RV32 SMP 与多 hart 用例。
- 板级启动、CLIC 实际中断时间线、内嵌 initramfs、flash rootfs（阶段四）。
