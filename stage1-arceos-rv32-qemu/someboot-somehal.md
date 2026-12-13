# someboot 与 somehal

## someboot

`platforms/someboot/src/arch/riscv/` 上移公共语义：启动记录、SBI、trap、console、页表、
重定位、链接模板；`riscv32/`、`riscv64/` 只保留 `entry.rs` 的寄存器宽度差异。

- RV32 布局参数：`SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR`、
  `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR`、`SOMEBOOT_RISCV32_PAGE_OFFSET`；
  非 uspace 构建取 `kernel_vaddr = kernel_paddr`、`page_offset = 0`。
- `ArchConsoleOps` 的 SBI 控制台：MMU 切换前进入 `Relocating`，切换后完成重映射；
  early UART 页从普通 RAM 映射中排除并单独建立设备映射。
- RV32 入口生成标准 RISC-V Image 头（`RISCV`、`RSC\x05`、`text_offset`、`image_size`）。

## somehal

`platforms/somehal/src/arch/riscv/` 合并 RV32/RV64：

- `irq.rs` 提供外部中断后端抽象（PLIC；AIA/IMSIC 仅 riscv64）与 trap 事务：
  claim → active token → complete；
- `irq_routing.rs` 统一 `classify_riscv_trap`、CPU-local IRQ 与 PLIC 源转换；
- QEMU RV32 使用 FDT、16550、PLIC/CLINT 与标准 `sie/sip`；
- 所有 S-mode MMIO 通过 `common::ioremap` 建立显式映射。
