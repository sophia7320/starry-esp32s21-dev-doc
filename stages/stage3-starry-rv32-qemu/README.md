# 阶段 3：Starry RV32 QEMU 适配

阶段 3 让 StarryOS 内核在 RV32 单 hart 的 QEMU `virt` 上完成构建、启动并运行第一个用户态
init。当前处于本阶段。

## A-6 验收

阶段三的验收标准采用早期 A-6 定义：QEMU RV32 上跑通静态测试程序与动态 musl `/bin/sh`。

| 项 | 状态 |
|---|---|
| 静态测试程序（静态 ELF32 init） | 完成：`rv32-initramfs` 1/1 |
| 32 位 ABI 回归（共享内存布局/时钟/ENOSYS） | 完成：`rv32-abi` 1/1 |
| 动态 musl `/bin/sh` | 完成：`rv32-dynamic-shell` 1/1（BusyBox 1.38.0 + musl riscv32-sf） |
| 内核侧 ELF32 重定位 | 未实现；动态用户态由 `PT_INTERP` 指定的 musl 链接器自行重定位，不依赖该路径 |
| 动态用例资产 | 取自社区 Linux v0.11.0 rootfs，版本与哈希见用例 README |

## 当前状态

| 项 | 状态 |
|---|---|
| Starry RV32 QEMU 构建 | 通过 |
| `cargo xtask starry test qemu --arch riscv32` | `3/3` 用例通过 |
| RV32 持续集成检查 | `test-starry-riscv32-qemu`（`starry:riscv32`） |
| 用户态 init（静态） | 静态 ELF32，输出 `STARRY_RV32_INIT_PASSED` |
| 用户态 shell（动态） | 动态 musl `/bin/sh` 执行脚本，输出 `STARRY_RV32_DYNAMIC_SH_PASSED` |
| 用户态 ABI 探针（静态） | `shmid64_ds` 84 字节布局、wall-clock 时间戳、未声明 syscall 返回 `ENOSYS`，输出 `STARRY_RV32_ABI_PASSED` |
| 实板 Starry | 属于阶段 4；板级镜像未内嵌用户态 init |

运行签名：

```text
Enter user space: ip=0x10000, sp=0x5fffff40
STARRY_RV32_INIT_PASSED
```

## 文件

| 文件 | 内容 |
|---|---|
| [boot-flow.md](boot-flow.md) | QEMU/someboot → Starry 内核 → init 的启动路径 |
| [uspace-preset.md](uspace-preset.md) | 板级高位布局参数与 `esp32s31-uspace` 试验预设 |
| [user-memory-layout.md](user-memory-layout.md) | 内核配置选择与 1.5 GiB 用户空间布局 |
| [abi.md](abi.md) | time64/`*64` UAPI、syscall 表与 `ENOSYS`、寄存器对参数、IpcPerm/ShmidDs |
| [elf-and-stack.md](elf-and-stack.md) | ELF32 加载、重定位范围、初始栈 16 字节对齐 |
| [atomics-scheduling.md](atomics-scheduling.md) | ax_atomic 使用、线程容量与单核调度 |
| [qemu-preset.md](qemu-preset.md) | `qemu-riscv32` 预设与直接启动参数交接 |
| [qemu-test.md](qemu-test.md) | 三个 RV32 QEMU 用例、ABI 探针、持续集成与验证结果 |
| [scope.md](scope.md) | 本阶段覆盖范围与未覆盖项 |
