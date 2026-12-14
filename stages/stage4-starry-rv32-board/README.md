# 阶段 4：Starry RV32 ESP32-S31 板级适配

阶段 4 让阶段 3 的 Starry RV32 内核在 ESP32-S31 实板上完成启动并运行用户态 init。
本阶段进行中：initramfs 解包与板级内存预算已修复，待实板复验。

## 当前状态

| 项 | 状态 |
|---|---|
| Starry 板级预设构建 | 通过；产出 `target/esp32s31-starry/{Image,linux.size}`（4,976,964 B） |
| 板级镜像内嵌用户态 init | 已实现（静态 ELF32 init，cpio，构建期校验） |
| 实板 Starry 启动 | 通过：ext2 rootfs 上启动交互 BusyBox `/bin/sh` |
| 板级内存预算 | 内核启动后堆 9.16 MiB；`AX_TASK_THREAD_CAPACITY=512` |
| 板级低内存 QEMU 回归 | `rv32-lowmem` 通过（32 MiB 内存，8.71 MiB 堆） |
| 板级控制台 | `ttyS0` 回退；输出走 HAL/SBI，输入来自 UART0 RX 轮询 |
| ext2 rootfs | 实板验证：flash 窗口只读挂载 ext2，启动动态 BusyBox `/bin/sh`（`~ #`） |
| 控制台输入 | 内核轮询任务每 10 ms 检查 RX，有数据即唤醒 tty poll 源 |
| flash rootfs | 未实现 |

阶段 3 的内核已在 QEMU 上运行用户态 init；板级差异集中在中断、内存预算、用户态镜像来源与
flash 布局。

## 文件

| 文件 | 内容 |
|---|---|
| [scaffold.md](scaffold.md) | 现有板级预设、地址布局与复用行为 |
| [board-image-state.md](board-image-state.md) | 板级镜像现状与 init 查找失败路径 |
| [required-changes.md](required-changes.md) | 待实现的语义变更 |
| [acceptance.md](acceptance.md) | 板级验收条件 |
