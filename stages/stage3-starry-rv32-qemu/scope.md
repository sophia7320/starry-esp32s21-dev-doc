# 本阶段范围

## 覆盖

- RV32 内核构建与启动（Sv32、trap、调度、pseudofs、net 初始化）；
- 32 位 syscall 入口、旧编号 syscall、64 位参数寄存器对；
- `ShmidDs` time64 布局与 IPC_SET 时间语义；
- 静态 ELF32 用户程序加载与 16 字节初始栈对齐；
- `/chosen` initramfs 交接与 host initramfs 所有权转移；
- 单个 QEMU 用例 `rv32-initramfs` 的成功契约。

## 未覆盖

- RV32 LTP/ABI 全量回归；
- RV32 ktest；
- RV32 SMP 与多 hart 用例；
- 动态链接/静态 PIE（RV32 重定位未实现）；
- 板级启动、CLIC 实际中断时间线、内嵌 initramfs、flash rootfs。
