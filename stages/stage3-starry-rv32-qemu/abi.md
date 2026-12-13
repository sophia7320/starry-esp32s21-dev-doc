# 32 位 ABI

## 1. UAPI 类型选择

`os/StarryOS/kernel/src/syscall/abi.rs`：

| 目标 | `AbiTimespec` |
|---|---|
| 64 位 | `linux_raw_sys::general::timespec` |
| 32 位 | `linux_raw_sys::general::__kernel_timespec`（time64） |

旧编号 syscall 在 32 位上使用 time64/`*64` 结构；处理器按该位宽取最宽表示。

## 2. ShmidDs

`os/StarryOS/kernel/src/ipc/shm.rs` 采用 Linux `shmid64_ds` 的 time64 形式：

| 字段 | 类型 |
|---|---|
| `shm_perm` | `IpcPerm` |
| `shm_segsz` | `__kernel_size_t` |
| `__pad1` | 仅 32 位：`u32`（对齐 time64） |
| `shm_atime` / `shm_dtime` / `shm_ctime` | `__kernel_time64_t` |
| `shm_cpid` / `shm_lpid` | `__kernel_pid_t` |
| `shm_nattch` | `__kernel_ulong_t` |
| `__unused4` / `__unused5` | `__kernel_ulong_t` |
| `__pad2` | 仅 32 位：`u32` |

- 编译期断言：32 位 96 字节，64 位 112 字节；
- `IPC_SET` 用 `wall_time().as_secs()` 更新 `shm_ctime`；
- `IPC_RMID` 不写时间字段。

## 3. syscall 入口

`os/StarryOS/kernel/src/syscall/mod.rs::handle_syscall` 顺序：

1. 读取 syscall 号与参数；
2. seccomp 决策；命中拒绝时直接设置返回值并返回；
3. `trace_sys_enter`（无消费者时为内联检查）；
4. 32 位：`dispatch_abi32_extra`；
5. 通用 `Sysno` 表分发。

`dispatch_abi32_extra` 覆盖 `syscalls` 表缺失的旧编号：

| 编号 | 名称 | 处理器 |
|---|---|---|
| 4 | `io_getevents` | `sys_io_getevents` |
| 38 | `renameat` | `sys_renameat` |
| 79 | `newfstatat` | `sys_fstatat` |
| 80 | `fstat` | `sys_fstat` |
| 169 | `gettimeofday` | `sys_gettimeofday` |
| 260 | `wait4` | `sys_waitpid` |

命中时结果直接作为返回值，跳过通用表分发；未命中返回 `None`。

## 4. 64 位参数

32 位上 64 位参数以寄存器对传递，入口按小端拼接：

```text
arg2:arg1 → ((arg2 as u64) << 32) | arg1 as u64
arg4:arg3 → ((arg4 as u64) << 32) | arg3 as u64
```

使用点包括 `llseek`、`pread64`、`pwrite64` 等的偏移/长度参数。

## 5. 信号与重启

- `SyscallRestart::Allowed` 与 `RestartableInterruption` 区分普通错误与可重启中断；
- `SA_RESTART` 处理沿用统一 syscall 返回路径；
- 64 位构建保留同一函数签名的空分支（`Option<crate::StarryResult<isize>> = None`），
  32 位差异不进入通用处理器。
