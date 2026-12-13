# CLIC 中断

## axcpu

`components/axcpu/src/arch/riscv/boot.rs`（仅 riscv32）：

- `mark_clic_only()`：标记该 hart 无 `sie/sip`，可在 CLIC 窗口映射前调用；
- `init_clic(base)`：记录 S-mode 窗口，`stvec = vector | 0b11`，断言陷阱向量 64 字节对齐，
  并按影子状态使能 timer 输入；
- `clic_active() = CLIC_ONLY || CLIC_TRAP_MODE`；
- `clic_ack(input)`：向 `base + 4*input` 的 pending 字节写 0；
- `set_clic_input_enabled(input, enable)`：写 `base + 4*input + 1` 的 IE 字节；
  timer 输入的请求状态保存在影子变量中，可在窗口映射前设置；
- 常量：`CLIC_SOFT_INPUT = 1`、`CLIC_TIMER_INPUT = 5`，输入窗口大小 `0x1000 / 4`。

`riscv32/timer.rs`：`irq_enabled`/`set_irq_enabled` 在 CLIC 模式下走 CLIC 输入 IE，
不再读写 `sie`。

`riscv32/trap.rs` 与 `trap.S`/`trap_tls.S`：

- CLIC 模式下 `scause = 中断位 | (level << 16) | input`，解码用 `scause & 0x0fff`；
- 中断分支在 typed cause 转换前直接
  `dispatch_irq(scause.bits(), origin, interrupted_context)`；
- `sret` 前清除 `scause`，避免 CLIC 在返回后保留中断级别。

## someboot

`arch/riscv/riscv32/entry.rs`：FDT 中存在 `riscv,clic` 或 `esp,esp32s31-clic` 时，
在运行时定时器初始化之前调用 `mark_clic_only()`。时间基准从 `/cpus` 的
`timebase-frequency` 读取。

## somehal

`platforms/somehal/src/arch/riscv/clic.rs`：

- 用 `someboot::fdt_compatible_reg(&["riscv,clic"])` 找窗口；
- `common::ioremap` 建立整段 S-mode 窗口映射后调用 `ax_cpu::boot::init_clic`；
- `ack(input)` 转发 `ax_cpu::boot::clic_ack`。

`arch/riscv/mod.rs`：

- `begin_irq`：CLIC 激活时先 `ack(raw & 0x0fff)`；timer/software 输入继续进入共享 IRQ
  事务层；其他输入 ack 后打印 `CLIC input N is not routed` 并返回 `None`；
- `init_boot_irq_cpu`：riscv32 主 hart 先 `clic::init()`，随后调用共享 `irq::init_cpu`；
- 共享 IRQ 层在 CLIC 模式下不写 `sie`、不清 SSIP，pending 由 CLIC ack 负责；
- PLIC 与 AIA/IMSIC（riscv64）走同一 `ExternalIrqBackend` 抽象。
