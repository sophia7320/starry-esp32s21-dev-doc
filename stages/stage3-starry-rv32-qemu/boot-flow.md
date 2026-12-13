# 启动流程

## 1. QEMU 与 someboot

1. `axbuild` 把内核与 host initramfs 交给 QEMU：内核 `-kernel`，initrd `-initrd`，
   cmdline `-append`；
2. QEMU 在 `/chosen` 写入 `linux,initrd-start`/`linux,initrd-end` 与 bootargs；
3. someboot RV32 入口选择 FDT（固件 FDT 或内嵌 DTB）、初始化 SBI console；
4. `init_memory_map` 读取 memory 节点与保留区，并把
   `/chosen/linux,initrd-start..end` 标为 Reserved，发布到 `boot_payload`；
5. 开启 MMU，进入内核。

## 2. 内核接管 initramfs

- `somehal::host_initramfs::initialize()` 在 primary CPU、开中断前调用
  `someboot::take_boot_initramfs()`，取得归档的唯一所有权；
- 归档字节经 `phys_to_virt` 访问；`initramfs_range()` 供挂载层查询；
- 归档页可在消费完成后经 `InitramfsReclaim` 归还分配器。

## 3. Starry 初始化

`os/StarryOS/kernel/src/entry.rs::init_candidates`：

1. 安装任务诊断、trap handler、cgroup、tracepoint（rv32 跳过 static key、eBPF、perf、
   kmod、DRM）；
2. 挂载 pseudofs（ramfs、proc、sysfs、debugfs、devtmpfs 等）；
3. 启动 epoll notify worker、alarm task、reclaimer、usbfs pump；
4. 注册 page cache 回收；
5. 按候选顺序 `/init`、`/sbin/init`、`/etc/init`、`/bin/init`、`/bin/sh` 解析并加载；
6. 全部失败时 panic `No working init found among candidates`；
7. 首个成功加载的 init 建立用户任务并进入用户态。

## 4. RV32 用户态入口

`rv32-initramfs` 用例：

- initramfs 中 `/init` 是静态 ELF32；
- 内核把初始栈压到 `USER_STACK_TOP_MAX` 之下，16 字节对齐；
- 用户入口 `ip = 0x10000`，初始 `sp = 0x5fffff40`；
- init 打印 `STARRY_RV32_INIT_PASSED` 后睡眠，测试成功契约匹配该字符串。

`rv32-dynamic-shell` 用例：

- `/init` 是 `#!/bin/sh` 脚本，shebang 解析为动态 `/bin/sh`（BusyBox 1.38.0）；
- 内核读取 `/bin/sh` 的 `PT_INTERP`，把 musl 链接器映射到主程序之后的独立基址；
- auxv 提供 `AT_PHDR`/`AT_PHENT`/`AT_PHNUM`/`AT_ENTRY`/`AT_BASE`，由 musl 完成重定位；
- shell 执行脚本并输出 `STARRY_RV32_DYNAMIC_SH_PASSED`。
