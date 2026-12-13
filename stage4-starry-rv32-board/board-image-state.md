# 板级镜像现状

`os/StarryOS/kernel/src/entry.rs` 在完成虚拟内存、设备与中断、调度器、ramfs/proc/sysfs、
`ax-net` 初始化后查找 init 候选：

```text
/init, /sbin/init, /etc/init, /bin/init, /bin/sh
```

板级预设不提供 initramfs，也没有可用根文件系统，因此该查找失败并 panic：

```text
No working init found among candidates
```

阶段 3 的 QEMU 用例通过 `/chosen` 的 `-initrd` 提供 initramfs；板级没有等价输入。
