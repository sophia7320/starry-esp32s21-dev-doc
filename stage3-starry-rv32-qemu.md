# 阶段 3：Starry RV32 QEMU 适配

阶段 3 让 StarryOS 内核在 RV32 单 hart 的 QEMU `virt` 上完成构建、启动并运行第一个用户态
init。当前处于本阶段。

## 1. 当前状态

| 项 | 状态 |
|---|---|
| Starry RV32 QEMU 构建 | 通过 |
| `cargo xtask starry test qemu --arch riscv32 -c rv32-initramfs` | `1/1` 用例通过 |
| 用户态 init | 静态 ELF32，进入用户态并输出 `STARRY_RV32_INIT_PASSED` |
| 实板 Starry | 属于阶段 4；板级镜像未内嵌用户态 init |

运行签名：

```text
Enter user space: ip=0x10000, sp=0x5fffff40
STARRY_RV32_INIT_PASSED
```

## 2. 内核配置与用户空间布局

`os/StarryOS/kernel/src/config/mod.rs` 增加 `target_arch = "riscv32"` 分支，选择
`config/riscv32.rs`。该文件的语义：

| 常量 | 值 | 含义 |
|---|---|---|
| `USER_SPACE_BASE` | `0x1000` | 用户空间起点 |
| `USER_SPACE_MAX_SIZE` | `0x5fff_f000` | 用户空间上限 `0x6000_0000`（1.5 GiB） |
| `USER_STACK_TOP_MAX` | `0x6000_0000` | 初始栈顶上限 |
| `USER_STACK_SIZE` | `0x80_0000` | 用户栈 8 MiB |
| `USER_HEAP_BASE` | `0x4000_0000` | brk 起点 |
| `USER_HEAP_SIZE` / `_MAX` | `0x1_0000` / `0x1000_0000` | 初始/最大堆 |
| `SIGNAL_TRAMPOLINE` | `0x5f00_0000` | 位于初始栈 VMA 之下 |
| `KERNEL_STACK_SIZE` | `0x4_0000` | 内核栈 |

内核虚拟布局由 someboot 环境选择：镜像 `0xC000_0000`、加载 `0x5000_0000`、直接映射基址
`0x6000_0000`。约束是 `PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`，避免直接映射在 32 位回绕
后与外设窗口冲突。

## 3. 32 位 ABI

### 3.1 UAPI 结构

`os/StarryOS/kernel/src/syscall/abi.rs` 按目标位宽选择 UAPI 类型：

- `AbiTimespec`：64 位用 `timespec`，32 位用 `__kernel_timespec`（time64 布局）；
- 旧编号 syscall 在 32 位上使用 time64/`*64` 结构，处理器取该位宽下最宽的表示。

`ipc/shm.rs` 的 `ShmidDs` 采用 Linux `shmid64_ds` 的 time64 形式：

- `shm_atime`/`shm_dtime`/`shm_ctime` 为 `__kernel_time64_t`；
- 32 位显式插入 `__pad1`/`__pad2` 以恢复 8 字节对齐；
- 编译期断言结构大小为 96（32 位）/ 112（64 位）字节；
- `IPC_SET` 更新 `shm_ctime` 使用 `wall_time`，`IPC_RMID` 不写时间字段。

### 3.2 入口与参数重排

`syscall/mod.rs`：

- 陷阱进入后先执行 seccomp 与 `trace_sys_enter`，再解析 syscall 号；
- 32 位新增 `dispatch_abi32_extra`，覆盖 `syscalls` 表缺失的旧编号：`io_getevents(4)`、
  `renameat(38)`、`newfstatat(79)`、`fstat(80)`、`gettimeofday(169)`、`wait4(260)`；
  命中时该结果直接作为返回值，跳过通用表分发；
- 64 位参数按寄存器对读取：`((arg2 << 32) | arg1)`、`((arg4 << 32) | arg3)`，
  用于 `llseek`、`pread64`、`pwrite64` 等带 64 位偏移/长度/地址的 syscall；
- 64 位构建保留同一函数签名的空分支（`Option<crate::StarryResult<isize>> = None`），
  ABI 差异不进入通用处理器。

### 3.3 ELF 与栈

`mm/loader.rs`：

- 使用支持 ELF32 的解析器加载用户 ELF；初始栈布局由 `app_stack_region` 生成，
  保证返回的 `sp` 16 字节对齐（必要时以降低的栈顶重建镜像，并断言 `final_sp % 16 == 0`）；
- 重定位只对 `target_arch = "riscv64"` 实现；其他架构为空实现，因此 RV32 用户程序使用静态
  `ET_EXEC`；RV32 QEMU init 与板级 init 均按该约束构建。

## 4. 原子与调度

- 内核与组件统一从 `ax_atomic` 导入原子类型与 `Ordering`：64 位目标重导出 core；RV32 的
  64 位原子由 `portable_atomic` 提供；
- RV32 构建启用单核原子后端，不启用 SMP；
- 线程容量使用 `DEFAULT_THREAD_CAPACITY = 4096`；板级小内存场景的容量配置属于阶段 4。

## 5. QEMU 预设与启动路径

### 5.1 预设

`scripts/axbuild/src/starry/config/presets/qemu_riscv32.rs`：

| 项 | 值 |
|---|---|
| 名称 | `qemu-riscv32` |
| 内核加载 | `0x8040_0000` |
| 内核虚拟地址 | `0xF000_0000` |
| 直接映射基址 | `0x6000_0000` |
| 设备 | `ax-driver/serial` |
| CPU | `max_cpu_num = 1` |

`presets/mod.rs` 将 `TARGET_RISCV32` 映射到该预设。

### 5.2 启动参数

RV32 的 direct host initramfs/cmdline 不被 `ostool` 接受。共享启动边界
`context::run_qemu_captured` 在真正启动 QEMU 前把 `boot.initramfs`/`boot.cmdline`
降为 `-initrd`/`-append`；QEMU 通过 `/chosen` 交给 someboot。Starry 测试 runner 也调用同一转换。

### 5.3 用例

`test-suit/starryos/qemu/standard/rv32-initramfs/`：

| 文件 | 语义 |
|---|---|
| `qemu-riscv32.toml` | `-machine virt -cpu rv32 -m 256M -smp 1`；失败匹配 `panic`、`STARRY_RV32_INIT_FAILED`；成功匹配 `STARRY_RV32_INIT_PASSED`；超时 60 s |
| `host-initramfs.toml` | 以 `root/` 为 initramfs 内容 |
| `root/init` | 静态 ELF32；打印 `STARRY_RV32_INIT_PASSED` 后睡眠 |

`test/normal/starry/qemu_discovery.rs` 将 `TARGET_RISCV32` 加入支持的 Starry QEMU 目标。

## 6. 验证

```bash
cargo xtask starry test qemu --arch riscv32 -c rv32-initramfs
```

结果：`1/1 case(s) passed`。启动日志显示内核完成虚拟内存、设备与中断、调度器、ramfs/proc/sysfs、
`ax-net` 初始化后进入用户态，init 输出成功标记。

## 7. 本阶段范围

- 用例覆盖：RV32 内核启动、用户态入口、基础 syscall 路径、initramfs 挂载与执行。
- 未覆盖：RV32 LTP/ABI 全量回归、RV32 SMP、RV32 ktest；这些不属于阶段 3 的验收范围。
- 板级启动（CLIC 实际中断、内嵌 initramfs、flash rootfs）属于阶段 4。
