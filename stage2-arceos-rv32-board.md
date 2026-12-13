# 阶段 2：ArceOS RV32 ESP32-S31 板级适配

阶段 2 在阶段 1 的板无关 RV32 之上增加 ESP32-S31 板级身份、内置 DTB、CLIC 中断、
SBI 控制台与可烧写镜像的构建/打包契约。板级内核以恒等映射运行。

## 1. 验收与当前结果

| 项 | 状态 |
|---|---|
| `cargo xtask arceos build --preset esp32s31` | 通过 |
| 产物 | ELF32，入口 `0x50000000`，`arceos-helloworld` |
| `cargo xtask clippy --package someboot --package somehal --package ax-driver` | 通过 |
| 实板运行 | 需要硬件与串口；未在自动化环境执行 |

实板可观察启动签名（按代码路径排列）：SBI 控制台早期日志、`Mapping early memory regions...`、
PSRAM `50000000` 映射、`Enabling MMU`、ArceOS banner、`Hello, world!`，之后进入 idle；
不出现 `Unknown trap`，不出现重复的 `unsupported RISC-V interrupt cause`。

## 2. 板级身份与预设

### 2.1 ax-config

- `components/ax-config/src/boards/esp32s31.rs`：`Board { id: "esp32s31", target: TARGET_RISCV32 }`。
- `boards/mod.rs` 注册 `ESP32S31`。
- `components/ax-config/src/boards/esp32s31.dts` 与其编译产物 `esp32s31.dtb`：
  - memory：`0x50000000..0x50E78000`；
  - `/cpus`：`timebase-frequency = 320000000`，单 CPU 节点 `reg = <1>`；
  - CLIC：`compatible = "riscv,clic"`，`reg = <0x10A01000 0x1000>`。

pstore、fw-heap、OpenSBI 位于 memory 节点之外，不进入内核内存图。

### 2.2 axbuild 预设

`scripts/axbuild/src/arceos/config/presets/esp32s31.rs`：

| 预设 | 关键环境 | 用途 |
|---|---|---|
| `esp32s31` | `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR=0x50000000`、`SOMEBOOT_BUILTIN_DTB=components/ax-config/src/boards/esp32s31.dtb` | ArceOS hello，无 uspace |
| `esp32s31-uspace` | 同上，另加 `KERNEL_LOAD_VADDR=0xC0000000`、`PAGE_OFFSET=0x60000000`、`ax-std/uspace` | 高位内核的用户态构建 |

非 uspace 构建由 someboot `prepare_riscv32` 取 `kernel_vaddr = kernel_paddr`、`page_offset = 0`，
因此板级 ArceOS 以 `0x50000000` 恒等映射运行。

## 3. 内置 DTB

### 3.1 嵌入

`platforms/someboot/build.rs`：

- 读取 `SOMEBOOT_BUILTIN_DTB`，相对路径按工作区根（`CARGO_MANIFEST_DIR/../..`）解析并规范化；
- 输出 `cargo:rerun-if-env-changed` 与 `cargo:rerun-if-changed`；
- 生成 `OUT_DIR/builtin_dtb.rs`：设置时为 `include_bytes!` 的静态切片，未设置时为空切片。

静态量放在独立生成文件而不是 `defines.rs`，避免 `consts.rs` 与 `arch/riscv/addrspace.rs` 重复嵌入。
`arch/riscv/addrspace.rs` 通过 `include!` 引入该生成文件。

### 3.2 选择

`platforms/someboot/src/arch/riscv/mod.rs::select_boot_fdt`：

- 固件传入 `a1 != 0` 时直接使用固件 FDT；
- 否则使用内嵌 DTB：按 `VM_LOAD_ADDRESS`/`KERNEL_LOAD_ADDRESS` 把链接地址换算为物理地址（重定位之后调用）。

`arch/riscv/riscv32/entry.rs` 与 `riscv64/entry.rs` 都写 `crate::fdt::FDT_ADDR = select_boot_fdt(fdt_addr)`。
QEMU 保留固件 FDT 路径；ESP32-S31 loader 的 `a1` 为空场景使用内嵌 DTB。

### 3.3 兼容区间查询

`platforms/someboot/src/fdt/mod.rs::fdt_compatible_reg(&[&str]) -> Option<Range<usize>>`：

- 用 `resource::find_enabled_node` 跳过 `status = "disabled"` 节点；
- 取第一个 `reg`，经 `translate_resource` 完成总线到 CPU 地址转换；
- 返回 `start..start + size`。

宿主测试用 `fdt_edit` 构造两个同 compatible 节点（第一个 disabled），断言返回值来自启用节点。
该接口供 somehal 定位 CLIC 窗口。

## 4. CLIC 中断

### 4.1 axcpu

`components/axcpu/src/arch/riscv/boot.rs`（仅 riscv32）：

- `mark_clic_only()`：标记该 hart 无 `sie/sip`，可在 CLIC 窗口映射前调用；
- `init_clic(base)`：记录 S-mode 窗口，`stvec = vector | 0b11`，断言陷阱向量 64 字节对齐，并按影子状态使能 timer 输入；
- `clic_active() = CLIC_ONLY || CLIC_TRAP_MODE`；
- `clic_ack(input)`：向 `base + 4*input` 的 pending 字节写 0；
- `set_clic_input_enabled(input, enable)`：写 `base + 4*input + 1` 的 IE 字节；timer 输入的请求状态保存在影子变量中，可在窗口映射前设置；
- 常量：`CLIC_SOFT_INPUT = 1`、`CLIC_TIMER_INPUT = 5`，输入窗口大小 `0x1000 / 4`。

`riscv32/timer.rs`：`irq_enabled`/`set_irq_enabled` 在 CLIC 模式下走 CLIC 输入 IE，不再读写 `sie`。

`riscv32/trap.rs` 与 `trap.S`/`trap_tls.S`：

- CLIC 模式下 `scause = 中断位 | (level << 16) | input`，解码用 `scause & 0x0fff`；
- 中断分支在 typed cause 转换前直接 `dispatch_irq(scause.bits(), origin, interrupted_context)`；
- `sret` 前清除 `scause`，避免 CLIC 在返回后保留中断级别。

### 4.2 someboot

`arch/riscv/riscv32/entry.rs`：FDT 中存在 `riscv,clic` 或 `esp,esp32s31-clic` 时，
在运行时定时器初始化之前调用 `mark_clic_only()`。时间基准从 `/cpus` 的 `timebase-frequency` 读取。

### 4.3 somehal

`platforms/somehal/src/arch/riscv/clic.rs`：

- 用 `someboot::fdt_compatible_reg(&["riscv,clic"])` 找窗口；
- `common::ioremap` 建立整段 S-mode 窗口映射后调用 `ax_cpu::boot::init_clic`；
- `ack(input)` 转发 `ax_cpu::boot::clic_ack`。

`arch/riscv/mod.rs`：

- `begin_irq`：CLIC 激活时先 `ack(raw & 0x0fff)`；timer/software 输入继续进入共享 IRQ 事务层；
  其他输入 ack 后打印 `CLIC input N is not routed` 并返回 `None`；
- `init_boot_irq_cpu`：riscv32 主 hart 先 `clic::init()`，随后调用共享 `irq::init_cpu`；
- 共享 IRQ 层在 CLIC 模式下不写 `sie`、不清 SSIP，pending 由 CLIC ack 负责；
- PLIC 与 AIA/IMSIC（riscv64）走同一 `ExternalIrqBackend` 抽象。

## 5. 控制台与定时器

- 无 UART0 驱动；控制台经 OpenSBI DBCN（`ArchConsoleOps` 的 SBI 输出路径），MMU 切换期间保持
  `Relocating` 状态并在切换后完成重映射。
- 定时器：`time`/`timeh` 组合读取 64 位计数（320 MHz）；`set_timer` 经 SBI TIME 扩展，
  64 位参数在 RV32 拆成寄存器对。
- CLIC timer 输入 5 由内核在定时器初始化时使能；IPI 使用 S 软件中断输入 1。

## 6. 镜像与烧写契约

内核产物的 RISC-V Image 头由 someboot 链接/入口布置提供；烧写要求：

| 项 | 值 |
|---|---|
| 内核写入地址 | flash `0x210000`（4 MiB `linux` 分区） |
| 清单写入地址 | flash `0x60F000`（分区末 4 KiB，末 12 字节为清单） |
| 清单 | `{magic 0x455A4953, image_size, crc32}`，CRC32 覆盖 `image_size` 字节，初值 0 |
| 头校验 | `0x38 = 0x05435352`；`u64 @ 0x10` 为内存跨度 |
| 写入顺序 | 先写 Image，最后写清单 |

```bash
espflash write-bin -c esp32s31 -p PORT -B 921600 0x210000 Image
espflash write-bin -c esp32s31 -p PORT -B 921600 0x60F000 linux.size
```

仓库内 `demo/pack.py` 生成 demo 的 `Image` 与 `linux.size`（同一清单格式与偏移）；
`tgoskits` 侧不提供独立的打包脚本，板级镜像由构建产物按上述契约封装。

## 7. 限制

- 无 UART0 驱动与 UART 中断路由；串口输出依赖 SBI console。
- CLIC 只路由 timer（5）与软件中断（1）；其他输入统一 ack 后忽略。
- `flush_icache_all` 仅为 `fence.i`；未实现该 SoC 的 vendor I-cache 维护。
- 单 hart；SMP 不支持。
- 实板验证依赖硬件、`espflash` 与串口，不进入自动化测试矩阵。
