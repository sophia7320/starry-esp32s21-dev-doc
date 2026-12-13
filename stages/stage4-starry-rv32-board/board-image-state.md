# 板级镜像现状

## 1. 启动路径

1. loader 校验 `Image` 与清单后把镜像拷贝到 `0x50000000`；
2. someboot 使用内嵌 DTB，初始化 SBI console，标记 CLIC-only，开启 MMU；
3. Starry 内核初始化虚拟内存、设备与中断、调度器；
4. `entry::init_candidates` 安装诊断、trap handler、cgroup、tracepoint；
5. 挂载 pseudofs（ramfs、proc、sysfs、debugfs、devtmpfs、mqueue 等）；
6. 启动 epoll worker、alarm task、reclaimer、usbfs pump；
7. 初始化 `ax-net` 与 `lo`；
8. 按顺序查找 init 候选。

## 2. init 查找

```text
/init, /sbin/init, /etc/init, /bin/init, /bin/sh
```

每个候选：解析路径 → 构建用户地址空间 → `load_user_app`；失败继续下一个。

## 3. 失败条件

板级预设 `fit_its = None`，没有 initramfs，也没有可用根文件系统：

- `/chosen/linux,initrd-start/end` 不存在 → `someboot::boot_payload` 无归档；
- `somehal::host_initramfs` 无所有权可接管；
- 根目录为空，全部候选 `resolve` 或 `load_user_app` 失败；
- `entry.rs` panic：`No working init found among candidates`。

QEMU 的 `rv32-initramfs` 通过 `-initrd` 提供归档，因此可运行 init；板级缺少等价输入。
