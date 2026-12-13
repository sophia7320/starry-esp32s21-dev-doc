# 阶段 4：Starry RV32 ESP32-S31 板级适配

阶段 4 让阶段 3 的 Starry RV32 内核在 ESP32-S31 实板上完成启动并运行用户态 init。
本阶段未开始。

## 1. 当前状态

| 项 | 状态 |
|---|---|
| Starry 板级预设构建 | 通过（`cargo xtask starry build --preset esp32s31`） |
| 板级镜像内嵌用户态 init | 未实现 |
| 实板 Starry 启动 | 未验证 |
| flash rootfs | 未实现 |

阶段 3 的内核已在 QEMU 上运行用户态 init；板级差异集中在中断、内存预算、用户态镜像来源与
flash 布局。

## 2. 已有板级脚手架

`scripts/axbuild/src/starry/config/presets/esp32s31.rs` 提供：

| 项 | 值 |
|---|---|
| 名称 | `esp32s31` |
| 内核加载 | `0x5000_0000` |
| 内核虚拟地址 | `0xC000_0000` |
| 直接映射基址 | `0x6000_0000` |
| 设备 | `max_cpu_num = 1`、`log = Info` |
| 代码尺寸 | `-Copt-level=z`（默认 `opt-level=3` 超出 4 MiB `linux` 分区） |
| DTB | 内嵌 `esp32s31.dtb` |
| initramfs | 无（`fit_its: None`） |

由此得到的板级布局：

| 区域 | 虚拟地址 | 映射 |
|---|---|---|
| 直接映射 | `0xB000_0000..0xB0E7_8000` | `0x6000_0000 + PA`，RAM `0x5000_0000..0x50E7_8000` |
| 内核镜像 | `0xC000_0000` | `0x5000_0000` |
| 用户空间 | `0x0000_1000..0x6000_0000` | 1.5 GiB |

阶段 1、2 的 someboot/somehal/axcpu 行为直接复用：内嵌 DTB、CLIC 输入 ack、SBI 控制台、
CLIC timer，以及 `PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS` 的约束。

## 3. 板级镜像的现状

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

## 4. 需要实现的语义变更

1. 板级用户态镜像
   - 在板级镜像中内嵌 RV32 initramfs（静态 ELF32 `/init`），并在启动时把其位置传给内核
     （内嵌到内核镜像或由 someboot 写入 FDT `/chosen` 的 initrd 属性）。
   - 用户 ELF 约束不变：RV32 重定位未实现，init 必须是静态 `ET_EXEC`。
2. 内存预算
   - 板级可用 RAM 约 14.5 MiB；`DEFAULT_THREAD_CAPACITY = 4096` 是全局默认值，板级没有覆盖。
   - 需要在板级配置中给出线程容量/栈预算，避免启动期堆耗尽。
3. 中断与控制台
   - 维持阶段 2 的约束：SBI DBCN 控制台、CLIC timer（输入 5）、软件中断（输入 1），
     其他 CLIC 输入 ack 后忽略；UART0 驱动与 UART 中断路由未实现。
   - I-cache 维护仍为 `fence.i`；不修改该行为则用户态代码加载依赖该指令的语义。
4. Flash rootfs（可延后）
   - 读取 `rootfs`（squashfs）与 `data`（UBIFS）需要 hart0 mailbox（ESP-Hosted shm flash）与
     MTD/文件系统支持；当前未实现。
   - 首版板级启动以 initramfs 为目标，不写 `rootfs`/`data` 分区。
5. 打包与烧写
   - 按 README 的 loader 契约生成 Image 与清单：内核写 `0x210000`，清单写 `0x60F000`（最后写）。
   - 仓库内没有 tgoskits 侧的板级打包脚本；`demo/pack.py` 可作为清单格式与偏移的参考实现。

## 5. 验收

板级启动的可观察条件：

1. 串口出现 Starry 内核 banner 与初始化日志；
2. CLIC timer 中断持续工作，无 `Unknown trap`、无未路由输入的重复告警；
3. 用户态 init 执行并输出约定标记；
4. 系统保持运行，不出现 init 查找 panic。

实板验证需要 `espflash`、串口与硬件；当前仓库不提供自动化板测入口。
