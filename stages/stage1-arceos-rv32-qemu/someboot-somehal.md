# someboot 与 somehal

## 1. someboot 目录

`platforms/someboot/src/arch/riscv/` 上移公共语义：启动记录、SBI、trap、console、页表、
重定位、链接模板；`riscv32/`、`riscv64/` 只保留 `entry.rs` 的寄存器宽度差异。

## 2. RV32 Image 头

`riscv32/entry.rs::_head` 位于 `.head.text`，前 8 字节为 `auipc`/`jalr` 跳板，随后：

| 偏移 | 字段 | 值 |
|---|---|---|
| `0x08` | `text_offset` | `0` |
| `0x10` | `image_size` | `__kernel_load_end - _head` |
| `0x18` | `flags` | `0` |
| `0x20` | `version` | `0x0000_0002` |
| `0x24` | reserved | `0` |
| `0x28` | reserved | `0` |
| `0x30` | `magic` | `0x0056_4353_4952`（"RISCV\0\0"） |
| `0x38` | `magic2` | `0x0543_5352` |
| `0x3c` | reserved | `0` |

## 3. RV32 入口流程

`kernel_entry(a0=hart_id, a1=fdt)`：

1. 设置 `gp`，在当前 CPU 栈上构造启动记录（ABI magic/version、record size、hart id、
   early trap 字段），写 `sscratch`，清 `tp`；
2. 跳 `primary_head_entry`，执行 `relocate::apply()`；
3. `primary_entry`：清 BSS、初始化 early trap、`FDT_ADDR = select_boot_fdt(fdt)`；
4. `ArchConsoleOps::init()` 选择并启动 SBI 控制台，打印 `RISC-V32 SBI kernel entry.`；
5. `primary_init_early`：登记内核物理/链接范围；
6. `initialize_timebase()`：从 `/cpus/timebase-frequency` 取频率；
7. FDT 存在 `riscv,clic` 或 `esp,esp32s31-clic` 时 `mark_clic_only()`；
8. `enable_mmu(early_mmio())`：建立 early UART 设备映射与内核映射，切换后重新设置 `gp`
   并进入 `mmu_entry_rust`。

布局参数（`platforms/someboot/build.rs::prepare_riscv32`）：

| 环境 | 默认 | 用途 |
|---|---|---|
| `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR` | `0x8040_0000` | 物理加载地址 |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` | `0xC000_0000` | uspace/hv 构建的链接地址 |
| `SOMEBOOT_RISCV32_PAGE_OFFSET` | `0xC000_0000` | uspace/hv 构建的直接映射基址 |

非 uspace 构建取 `kernel_vaddr = kernel_paddr`、`page_offset = 0`。
链接模板写 `VM_LOAD_ADDRESS`、`KERNEL_LOAD_ADDRESS`、`KERNEL_PAGE_OFFSET` 常量。

## 4. SBI 控制台

- `ArchConsoleOps` 的 SBI 路径使用 `BootConsole::SBI` 变体，经 console 状态机输出；
- MMU 切换前进入 `Relocating`，early UART 页单独映射；切换完成后完成重映射状态迁移；
- 无 UART 节点时回退到该 SBI 输出路径。

## 5. somehal

`platforms/somehal/src/arch/riscv/` 合并 RV32/RV64：

| 模块 | 职责 |
|---|---|
| `irq.rs` | 外部中断后端抽象与 trap 事务：claim → active token → complete |
| `plic.rs` | PLIC 探测（FDT compatible、context 解析）、source/context 管理、claim/complete |
| `aia/` | APLIC + IMSIC（仅 riscv64） |
| `irq_routing.rs` | `classify_riscv_trap`、CPU-local IRQ、PLIC 源转换、外部后端安装 |
| `clic.rs` | CLIC-only 平台（riscv32）的窗口发现与 ack |

PLIC 探测：

- compatible：`riscv,plic0`、`sifive,plic-1.0.0`、`starfive,jh7110-plic`；
- 解析 supervisor context；machine-only PLIC 直接返回；
- 通过 `common::ioremap` 映射 MMIO；
- 外部后端只允许安装一个；重复安装返回 `OnProbeError::Unsupported`。

QEMU RV32 使用 PLIC/CLINT 与标准 `sie/sip`；SPI 中断经 PLIC claim/complete，
timer/软件中断走 CPU-local 路径，IPI 经 SBI `send_ipi`。
