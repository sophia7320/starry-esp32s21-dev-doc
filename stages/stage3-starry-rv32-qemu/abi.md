# 32 位 ABI

## 1. UAPI 类型选择

`os/StarryOS/kernel/src/syscall/abi.rs`：

| 目标 | `AbiTimespec` |
|---|---|
| 64 位 | `linux_raw_sys::general::timespec` |
| 32 位 | `linux_raw_sys::general::__kernel_timespec`（time64） |

32 位 time64 结构由 `*64` 入口使用；处理器按该位宽取最宽表示。

## 2. IPC 权限与 ShmidDs

`os/StarryOS/kernel/src/ipc/permission.rs` 的 `IpcPerm` 按 Linux `ipc64_perm` 布局：

| 字段 | 32 位偏移/宽度 | 64 位偏移/宽度 |
|---|---|---|
| `key` / `uid` / `gid` / `cuid` / `cgid` / `mode` | `0..24`（各 4 字节） | `0..24`（各 4 字节） |
| `seq` / `pad` | `24` / `26`（各 2 字节） | `24` / `26`（各 2 字节） |
| `alignment_pad` | 无 | `28`（4 字节） |
| `unused0` / `unused1` | `28` / `32`（各 4 字节） | `32` / `40`（各 8 字节） |
| 总大小 | 36 字节 | 48 字节 |

`os/StarryOS/kernel/src/ipc/shm.rs` 的 `ShmidDs` 按 Linux `shmid64_ds` 布局：

| 字段 | 32 位偏移 | 64 位偏移 | 说明 |
|---|---|---|---|
| `shm_perm` | `0` | `0` | `IpcPerm`，36 / 48 字节 |
| `shm_segsz` | `36` | `48` | `__kernel_size_t` |
| `shm_atime` | `40` | `56` | 32 位为小端 low/high 两个 `unsigned long` |
| `shm_dtime` | `48` | `64` | 同上 |
| `shm_ctime` | `56` | `72` | 同上 |
| `shm_cpid` / `shm_lpid` | `64` / `68` | `80` / `84` | `__kernel_pid_t` |
| `shm_nattch` | `72` | `88` | `__kernel_ulong_t` |
| `__unused4` / `__unused5` | `76` / `80` | `96` / `104` | `__kernel_ulong_t` |
| 总大小 | 84 字节 | 112 字节 | `IPC_STAT` / `SHM_STAT` 写出边界 |

- `IpcPerm` 与 `ShmidDs` 均有编译期字段偏移与大小断言；32 位时间字段由
  `shmid_time_from_secs` 拆分为 low/high 字，不使用 8 字节对齐填充；
- `shm_atime`、`shm_dtime`、`shm_ctime` 统一保存 wall-clock 秒
  （`wall_time().as_secs()`）：`shmget` 写入 `shm_ctime`，`shmat` 更新 `shm_atime`，
  `shmdt` 与进程退出 detach 更新 `shm_dtime`，`IPC_SET` 更新 `shm_ctime`；
- `IPC_RMID` 不写时间字段。

## 3. syscall 入口

`os/StarryOS/kernel/src/syscall/mod.rs::handle_syscall` 顺序：

1. 读取 syscall 号与参数；
2. seccomp 决策；命中拒绝时直接设置返回值并返回；
3. `trace_sys_enter`（无消费者时为内联检查）；
4. 通过 `Sysno::new(raw_sysno)` 查 RISC-V32 Linux syscall 表；未声明编号返回 `ENOSYS`；
5. 按 `Sysno` 分发处理。

`syscalls 0.8.1` 的 RISC-V32 syscall 表（Linux v6.18 基线）不声明旧编号 `io_getevents/4`、`renameat/38`、
`newfstatat/79`、`fstat/80`、`gettimeofday/169`、`wait4/260`，这些编号在 32 位上
直接走 `Sysno::new` 失败路径返回 `ENOSYS`，不转换为其他系统调用。64 位目标保留
这些 `Sysno` 变体及其分发分支。等待族重启判断在 32 位仅匹配 `waitid`，在 64 位匹配
`wait4`/`waitid`。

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
- 等待族重启判断按位宽选择：32 位匹配 `Sysno::waitid`，64 位匹配 `Sysno::wait4`/`Sysno::waitid`；
  两者共用同一分发与返回路径。
