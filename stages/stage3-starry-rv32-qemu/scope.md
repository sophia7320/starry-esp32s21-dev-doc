# 本阶段范围

- 用例覆盖：RV32 内核启动、用户态入口、基础 syscall 路径、initramfs 挂载与执行。
- 未覆盖：RV32 LTP/ABI 全量回归、RV32 SMP、RV32 ktest；这些不属于阶段 3 的验收范围。
- 板级启动（CLIC 实际中断、内嵌 initramfs、flash rootfs）属于阶段 4。
