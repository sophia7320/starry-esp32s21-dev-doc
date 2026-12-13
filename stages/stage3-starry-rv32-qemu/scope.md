# 本阶段范围

阶段三按早期 A-6 验收：QEMU RV32 上跑通静态测试程序与动态 musl `/bin/sh`。

## 已完成

- RV32 内核构建与启动（Sv32、trap、调度、pseudofs、net 初始化）；
- 32 位 syscall 入口、旧编号 syscall、64 位参数寄存器对；
- `ShmidDs` time64 布局与 IPC_SET 时间语义；
- 静态 ELF32 用户程序加载与 16 字节初始栈对齐；
- `/chosen` initramfs 交接与 host initramfs 所有权转移；
- 单个 QEMU 用例 `rv32-initramfs` 的成功契约。

## 未完成

### 动态 musl `/bin/sh`

1. RV32 重定位
   - `os/StarryOS/kernel/src/mm/loader.rs::apply_relocations` 仅对
     `target_arch = "riscv64"` 实现，其他架构为空桩；
   - 需要支持 ELF32 的 `R_RISCV_RELATIVE`、`R_RISCV_JUMP_SLOT` 与 32 位指针写入；
   - 需要按 ELF32 程序头/动态段读取 `PT_DYNAMIC`、`DT_RELA`、`DT_JMPREL`。
2. 动态用户态镜像
   - 需要 rv32 musl 动态链接器与 busybox/`/bin/sh`；
   - 需要 rv32 rootfs 或 initramfs 内容与对应的 QEMU 用例；
   - 当前无 rv32 rootfs 镜像、无动态 `/bin/sh` 测试。
3. 用例
   - 在 QEMU `rv32-initramfs` 之外增加动态用户态用例，验证动态链接器启动与
     `/bin/sh` 命令执行。

## 其他未覆盖

- RV32 LTP/ABI 全量回归；
- RV32 ktest；
- RV32 SMP 与多 hart 用例；
- 板级启动、CLIC 实际中断时间线、内嵌 initramfs、flash rootfs（阶段四）。
