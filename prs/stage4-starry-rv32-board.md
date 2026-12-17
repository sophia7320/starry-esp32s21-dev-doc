# feat(esp32s31): boot StarryOS RV32 from an ext2 rootfs

> DRAFT：尚未提交 PR。来源分支 `feat/starry-rv32-board`，基于阶段三分支。

## 背景

阶段三的 Starry RV32 内核可在 QEMU 上运行静态与动态用户态。板级需要可更新的 rootfs、
可交互的控制台，以及满足 5 MiB `linux` 分区与 loader span 约束的镜像。

## 方案

### 内置 initramfs

- `someboot/build.rs` 增加 `SOMEBOOT_BUILTIN_INITRAMFS`，生成 `OUT_DIR/builtin_initramfs.rs`；
  构建期校验 cpio 的 newc 头、name/data 补零与 TRAILER；
- `arch/riscv/addrspace.rs` 引入该静态量；
- riscv32 入口在固件未提供 initrd 时调用 `boot_payload::publish`，区间位于 KImage 保留区内，
  在 MMU 切换前以物理地址发布；
- 板级预设指向 `scripts/esp32s31/initramfs.cpio`（静态 ELF32 init），作为 ext2 不可用时的
  回退 root。

### 分区与镜像

- `linux` 分区扩展为 5 MiB，清单移至 `0x70F000`；
- `rootfs` 移至 `0x710000`，`data` 缩为 960 KiB（`0xF10000`）；
- 分区表以 CSV + 二进制提交在 `scripts/esp32s31/`，由 `espflash` 写入 `0x8000`；
- 镜像使用 `-Copt-level=z`，产物 5,132,612 B（span `0x4e5144`），满足 5 MiB 载荷与 span 约束。

### UART0 与输入

- 板级 DTB 增加 `esp,esp32s3-uart` 节点与 `serial0` aliases；
- `some-serial` 新增 ESP32 UART 驱动语义（分数分频、影子寄存器、FIFO、中断位）；
- 板级 runtime 驱动未注册；接收由 `ax-driver` 通过 CLIC 输入 32 的 RX 中断驱动；
- CLIC 外部输入路由与软件自 IPI（输入 16）已实现。

### 控制台

- 板级无 runtime serial，`/dev/console` 无法打开，`add_stdio` 以 `Vfs(NoSuchDevice)` panic；
- 注册表为空时注册 `ttyS0`：写走 HAL console，输入由 UART RX 中断及 worker 驱动；
- 接收器首次使用时配置 8N1、RX 阈值 1、RX 采样时钟，分频沿用 loader；
- 行规程只在读操作释放满环形缓冲空间时唤醒输入泵；
- 有 runtime serial 的平台保持原行为，QEMU 用例覆盖该路径。

### 稳定性与时钟

- `someboot::systimer_tick` 与时间换算接口统一为 64 位，消除 riscv32 在
  2^32 tick（13.4 s）处的单调时钟回绕与定时器冻结；
- CLIC 窗口通过 `init_clic` 发布（即使 someboot 已标记 CLIC-only），
  外部输入 16 用作软件自 IPI；
- riscv32 记录并恢复离线内核页表根，修复退出任务地址空间回收时的零根问题；
- 软件中断 cause 解码屏蔽 CLIC level 位，避免分类 panic。

### ext2 rootfs

- 板级 DTB 增加 `espressif,esp32s31-flash`；FDT 探测读取 ESP-Hosted 共享块并校验
  `ESHM` magic、窗口几何与 ext2 superblock；
- 注册只读块设备，root 只读挂载 `rootfs` 分区；窗口缺失或校验失败回退 initramfs；
- `scripts/esp32s31/` 增加 userland 提取与 ext2 镜像生成脚本，镜像写入 `0x710000`；
- 生成的 rootfs 包含 `/init` 脚本：导出 `HOME`/`PATH` 与 `PS1='~ # '`，输出
  `STARRY_RV32_BOARD_INIT_PASSED` 后 `exec /bin/sh`；
- 实板启动动态 BusyBox `/bin/sh`；控制台输出走 HAL/SBI，输入走 UART0 RX 中断；
- 分区表二进制补齐 MD5 条目；`data` 分区写入与 UBIFS 未实现。

### 板级内存预算

- 板级 PSRAM 16 MiB，内核启动后堆约 9.16 MiB；默认 4096 线程容量会在启动末期耗尽堆；
- 实板在 `ax_net` 启动协议执行器时报 `RuntimeFailure(4)`（`NoMemory`）；
- 预设设置 `AX_TASK_THREAD_CAPACITY=256`，通过 `axruntime` 构建期常量传给
  `TaskSystemConfig::with_thread_capacity`；未设置时保持默认；
- rv32 内核栈降为 128 KiB，为动态加载器与 ext2 留出堆空间；
- 新增 `rv32-lowmem` QEMU 用例，在 8.71 MiB 堆下验证启动到用户态 init。

### 构建后打包

- 预设环境 `AXBUILD_POST_BUILD=scripts/esp32s31/pack.py`；
- 构建后自动生成 `target/esp32s31-starry/Image` 与 `linux.size`，校验镜像头、span、
  5 MiB 分区容量与清单 CRC32；
- 写入位置：内核 `0x210000`，清单 `0x70F000`（最后写入）。

### 板级自动化验证

- `scripts/esp32s31/board-test.py` 在任何烧写前校验串口可打开、波特率可解析、
  `espflash` 可执行与日志路径可写，并校验 `Image` 的 RISC-V 头 magic/span/5 MiB
  载荷上限以及 `linux.size` 恰好 4096 字节、magic、镜像大小与 CRC32；全部通过后才按顺序
  烧写可选分区表、可选 rootfs、`Image` 与清单；
- 通过 CP210x DTR/RTS 复位进入正常启动，捕获 115200 8N1 串口日志并写入
  `target/esp32s31-starry/board-test.log`；
- 验收项：StarryOS RV32 banner、内核初始化日志、内置 initramfs、ext2 只读根挂载、
  用户 init 标记、串口 shell、循环采样 `/proc/uptime` 直至跨过 13.42 s 32 位 tick 回绕
  （显式断言首采样 `< 13.42 s`、末采样 `> 13.42 s`，带超时）、回绕后 `uname -a`
  动态执行与稳定标记；扫描 panic、未知 trap、未路由 CLIC 输入、init 查找失败与
  `RuntimeFailure(4)`。

## 验证

```bash
cargo fmt --all -- --check                             # 通过
cargo xtask starry build --preset esp32s31            # 通过；Image 5,132,612 B，linux.size 4096 B，span 0x4e5144
cargo xtask arceos build --preset esp32s31            # 通过；Image 1,294,584 B
cargo xtask arceos test qemu --arch riscv32 -g rust   # 6/6
cargo xtask arceos test qemu --arch riscv64 -g rust   # 6/6
cargo xtask starry test qemu --arch riscv32           # 4/4（含 rv32-lowmem）
cargo xtask starry test qemu --arch riscv64 -c pid1    # 1/1
cargo xtask test --since dev                          # 62 packages 通过
python3 scripts/esp32s31/board-test.py --rootfs out/rootfs.ext2  # 实板 PASS
```

定向 clippy 检查：13 packages / 281 checks 全部通过。

首次从厂商分区布局切换时需额外烧写分区表（本次实板验证未走该分支，沿用板上已有分区表）：

```bash
python3 scripts/esp32s31/board-test.py \
    --partition-table scripts/esp32s31/partition-table.bin \
    --rootfs out/rootfs.ext2
```

实板串口关键输出：

```text
STARRY_RV32_BOARD_INIT_PASSED
/bin/sh: can't access tty; job control turned off
~ # 
Linux starry 10.0.0 10.0.0 riscv32 GNU/Linux
```

`board-test.py` 结果：banner、initramfs、ext2 root、init marker OK；`echo` OK；
uptime 首采样 `9.31 s`，循环采样至 `22.21 s`（1 次重采样）跨 13.42 s tick 回绕；
回绕后 `uname -a` OK；shell 持续响应，无失败签名。日志
`target/esp32s31-starry/board-test.log` 大小 21,583 B。

## 范围与限制

- 实板验证：ext2 rootfs 只读挂载、`/init` 标记与动态 BusyBox `/bin/sh`、交互命令执行
  （单键回显约 0.13 s，`echo` 内置命令往返约 0.4 s）。
- 控制台输出走 HAL/SBI；UART runtime 关闭（UART0 TX 与 hart0 冲突），输入使用
  CLIC 输入 32 的 UART RX 中断；外部命令启动/退出仍耗时秒级（`cat /proc/uptime` 约 7 s，
  `uname -a` 约 13 s）。
- rootfs 只读；`data` 分区写入与 UBIFS 未实现。
- BusyBox 无 job control（`can't access tty`）。
- 分区表变更需要重新烧写分区表，并把 rootfs 写入 `0x710000`；生成 rootfs 需使用更新后的
  脚本以包含 `/init`。
- 已实现但未实板验证的分支：ext2 flash 窗口缺失或校验失败时回退内置 initramfs root；
  `board-test.py --partition-table` 首次分区表烧写分支（本次沿用板上已写入的分区表）。
