# feat(esp32s31): boot StarryOS RV32 from a built-in initramfs

> DRAFT：尚未提交 PR。来源分支 `feat/starry-rv32-board`，基于阶段三分支。

## 背景

阶段三的 Starry RV32 内核可在 QEMU 上运行静态与动态用户态，但板级镜像没有 initramfs，
内核启动后在 init 查找处 panic。板级需要自带用户态镜像，并解决内核体积与 4 MiB
`linux` 分区的冲突。

## 方案

### 内置 initramfs

- `someboot/build.rs` 增加 `SOMEBOOT_BUILTIN_INITRAMFS`，生成 `OUT_DIR/builtin_initramfs.rs`；
  构建期校验 cpio 的 newc 头、name/data 补零与 TRAILER；
- `arch/riscv/addrspace.rs` 引入该静态量；
- riscv32 入口在固件未提供 initrd 时调用 `boot_payload::publish`，区间位于 KImage 保留区内，
  在 MMU 切换前以物理地址发布；
- 板级预设指向 `scripts/esp32s31/initramfs.cpio`（静态 ELF32 init）。

### 分区与镜像

- `linux` 分区扩展为 5 MiB，清单移至 `0x70F000`；
- `rootfs` 移至 `0x710000`，`data` 缩为 960 KiB（`0xF10000`）；
- 分区表以 CSV + 二进制提交在 `scripts/esp32s31/`，由 `espflash` 写入 `0x8000`；
- 镜像使用 `-Copt-level=z`，产物 4,972,868 B，满足 5 MiB 载荷与 span 约束。

### UART0 与输入

- 板级 DTB 增加 `esp,esp32s3-uart` 节点与 `serial0` aliases；
- `some-serial` 新增 ESP32 UART 驱动（分数分频、影子寄存器、FIFO、中断位）；
- 当前以轮询方式读取接收 FIFO，提供 `ttyS0` 与 stdin；CLIC 外部中断路由待实现。

### 控制台

- 板级无 runtime serial，`/dev/console` 无法打开，`add_stdio` 以 `Vfs(NoSuchDevice)` panic；
- 注册表为空时注册输出-only `ttyS0`：写走 HAL console，输入为永不就绪的 poll 源；
- 有 runtime serial 的平台保持原行为，QEMU 用例覆盖该路径。

### ext2 rootfs

- 板级 DTB 增加 `espressif,esp32s31-flash`；FDT 探测读取 ESP-Hosted 共享块并校验
  `ESHM` magic、窗口几何与 ext2 superblock；
- 注册只读块设备，root 只读挂载 `rootfs` 分区；窗口缺失或校验失败回退 initramfs；
- `scripts/esp32s31/` 增加 userland 提取与 ext2 镜像生成脚本，镜像写入 `0x710000`；
- 实板启动动态 BusyBox `/bin/sh`；控制台输出走 HAL/SBI，UART RX 输入待拆分；
- 分区表二进制补齐 MD5 条目；`data` 分区写入与 UBIFS 未实现。

### 板级内存预算

- 板级 SRAM 16 MiB，内核启动后堆约 9.16 MiB；默认 4096 线程容量会在启动末期耗尽堆；
- 实板在 `ax_net` 启动协议执行器时报 `RuntimeFailure(4)`（`NoMemory`）；
- 预设新增 `AX_TASK_THREAD_CAPACITY=512`，通过 `axruntime` 构建期常量传给
  `TaskSystemConfig::with_thread_capacity`；未设置时保持默认；
- 新增 `rv32-lowmem` QEMU 用例，在 8.71 MiB 堆下验证启动到用户态 init。

### 构建后打包

- 预设环境 `AXBUILD_POST_BUILD=scripts/esp32s31/pack.py`；
- 构建后自动生成 `target/esp32s31-starry/Image` 与 `linux.size`，校验镜像头、span、
  5 MiB 分区容量与清单 CRC32；
- 写入位置：内核 `0x210000`，清单 `0x70F000`（最后写入）。

## 验证

```bash
cargo xtask starry build --preset esp32s31      # 通过；产出 Image 4,972,868 B + linux.size
cargo xtask arceos build --preset esp32s31      # 通过（someboot 空内嵌）
cargo xtask arceos test qemu --arch riscv32 -g rust   # 6/6
cargo xtask arceos test qemu --arch riscv64 -g rust   # 6/6
cargo xtask starry test qemu --arch riscv32           # 3/3（含 rv32-lowmem）
cargo xtask starry test qemu --arch riscv64 -c pid1    # 1/1
cargo xtask test --since HEAD~1                        # 554 个 std 测试通过
```

## 范围与限制

- 实板启动未验证（无硬件与串口）。
- 板级使用静态 init；动态 musl `/bin/sh` 在板级尚未打包。
- 线程容量仍为默认 4096，板级内存预算未收口。
- flash rootfs（squashfs/UBIFS）未实现。
- 分区表变更需要重新烧写分区表并把厂商 rootfs 移动到 `0x710000`。
