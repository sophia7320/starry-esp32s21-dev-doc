# 32 位 ABI

## UAPI 结构

`os/StarryOS/kernel/src/syscall/abi.rs` 按目标位宽选择 UAPI 类型：

- `AbiTimespec`：64 位用 `timespec`，32 位用 `__kernel_timespec`（time64 布局）；
- 旧编号 syscall 在 32 位上使用 time64/`*64` 结构，处理器取该位宽下最宽的表示。

`ipc/shm.rs` 的 `ShmidDs` 采用 Linux `shmid64_ds` 的 time64 形式：

- `shm_atime`/`shm_dtime`/`shm_ctime` 为 `__kernel_time64_t`；
- 32 位显式插入 `__pad1`/`__pad2` 以恢复 8 字节对齐；
- 编译期断言结构大小为 96（32 位）/ 112（64 位）字节；
- `IPC_SET` 更新 `shm_ctime` 使用 `wall_time`，`IPC_RMID` 不写时间字段。

## 入口与参数重排

`syscall/mod.rs`：

- 陷阱进入后先执行 seccomp 与 `trace_sys_enter`，再解析 syscall 号；
- 32 位新增 `dispatch_abi32_extra`，覆盖 `syscalls` 表缺失的旧编号：
  `io_getevents(4)`、`renameat(38)`、`newfstatat(79)`、`fstat(80)`、
  `gettimeofday(169)`、`wait4(260)`；命中时该结果直接作为返回值，跳过通用表分发；
- 64 位参数按寄存器对读取：`((arg2 << 32) | arg1)`、`((arg4 << 32) | arg3)`，
  用于 `llseek`、`pread64`、`pwrite64` 等带 64 位偏移/长度/地址的 syscall；
- 64 位构建保留同一函数签名的空分支（`Option<crate::StarryResult<isize>> = None`），
  ABI 差异不进入通用处理器。
