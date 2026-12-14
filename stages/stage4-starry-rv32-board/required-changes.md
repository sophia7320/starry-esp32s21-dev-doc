# 需要实现的语义变更

## 1. 板级用户态镜像（已实现静态 init）

目标：板级镜像自带 rootfs 与 `/init`，内核启动后能选中并执行。

可选实现路径：

1. 内核镜像内嵌 cpio
   - 在 someboot/链接布局中放入 initramfs 段，记录起止地址；
   - 在 FDT `/chosen` 写入 `linux,initrd-start`/`linux,initrd-end`（必须是物理地址且位于
     memory 节点范围内）；
   - `fdt/memory.rs::initramfs_from_fdt` 会把该区间标记为 Reserved 并发布到
     `boot_payload`；
   - `somehal::host_initramfs::initialize` 接管后，Starry 挂载层读取归档。
2. 独立 flash 分区
   - 需要读取 `rootfs`（squashfs）或 `data`（UBIFS），依赖 hart0 mailbox/MTD，见第 4 项；
   - 首版板级启动以方案 1 为目标。

用户 ELF 约束：RV32 未实现重定位，`/init` 必须是静态 `ET_EXEC`（ELF32）。

## 2. 内存预算

- 板级可用 RAM 约 14.5 MiB（`0x50000000..0x50E78000` 扣除内核镜像与保留区）；
- `DEFAULT_THREAD_CAPACITY = 4096`；`RuntimeConfig::with_thread_capacity` 提供覆盖入口，
  但当前没有调用方；
- 需要在板级构建/启动路径选择较小容量并验证启动期堆不耗尽；
- 内核栈 `KERNEL_STACK_SIZE = 0x40000`、用户栈 8 MiB 都是上限值，实际使用按需分配。

## 3. 中断与控制台

- 维持阶段 2 约束：SBI DBCN 控制台、CLIC timer（5）；软件自 IPI 使用外部输入 16
  （本地输入 1 在该版本不仲裁）；
- CLIC 外部输入路由已实现：矩阵源 9 → 输入 32（UART0 RX，S-mode level）；
  UART runtime 驱动仍未注册，FDT `interrupts` 属性未接入通用 IRQ 路由；
- 控制台输出保持 HAL/SBI，避免 UART0 TX 与 hart0 冲突；输入走独立 RX 中断路径；
- 时钟域为 64 位；riscv32 离线内核根已记录并恢复；
- `flush_icache_all` 仅为 `fence.i`；若用户态代码加载需要 vendor I-cache 维护，需新增
  对应调用。

## 4. Flash rootfs

- rootfs 读取：ESP-Hosted flash 窗口 + 只读 ext2（已实现）；
- `data`（UBIFS）与写/擦除仍需 hart0 flash 邮箱，MTD 层未实现；
- 首版板级启动不写 `rootfs`/`data` 分区。

## 5. 打包与烧写

- 按 `global-data.md` 的契约生成 Image 与清单：内核 `0x210000`，清单 `0x70F000`（最后写）；
- `linux` 分区 5 MiB（`scripts/esp32s31/partition-table.csv`），镜像必须满足大小与 span 约束；
- 预设已启用 `AXBUILD_POST_BUILD=scripts/esp32s31/pack.py`：构建后自动生成 `Image` 与 `linux.size`；
- 烧写使用 `espflash`（参数见 `global-data.md`）。
