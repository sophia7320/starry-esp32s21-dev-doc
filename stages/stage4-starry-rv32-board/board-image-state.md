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

## 3. 板级 initramfs

板级预设通过 `SOMEBOOT_BUILTIN_INITRAMFS` 内嵌 `scripts/esp32s31/initramfs.cpio`：

- `someboot/build.rs` 把 cpio 编入镜像，生成 `OUT_DIR/builtin_initramfs.rs`；
- riscv32 入口在固件未提供 initrd 时调用 `boot_payload::publish`，区间位于 KImage 保留区内；
- `somehal::host_initramfs` 接管后，内核从 cpio 挂载根并查找 `/init`；
- cpio 中的 `init` 为静态 ELF32，打印标记后保持阻塞。

构建产物已验证：镜像含 cpio、大小 4,972,868 B、span 满足 loader 约束。实板运行未验证；
若归档未被接管，仍会走到 `No working init found among candidates`。此外，`fit_its = None`。
