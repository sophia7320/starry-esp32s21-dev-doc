# CLIC 中断

## 1. 寄存器模型

CLIC S-mode 窗口内的每个输入占 4 字节：

| 偏移 | 寄存器 | 语义 |
|---|---|---|
| `+0` | IP | pending；写 0 清除 |
| `+1` | IE | 该特权级使能位 |
| `+2` | ATTR | 触发方式/特权级属性 |
| `+3` | CTL | 级别/优先级 |

窗口大小 `0x1000`，输入数 `0x1000 / 4 = 1024`。
常量：`CLIC_SOFT_INPUT = 1`、`CLIC_TIMER_INPUT = 5`。

## 2. axcpu

`components/axcpu/src/arch/riscv/boot.rs`（仅 riscv32）：

| 接口 | 语义 |
|---|---|
| `mark_clic_only()` | 标记该 hart 无 `sie/sip`；可在窗口映射前调用 |
| `init_clic(base)` | 记录窗口、`stvec = vector \| 0b11`、断言向量 64 字节对齐、按影子状态使能 timer 输入 |
| `clic_active()` | `CLIC_ONLY \|\| CLIC_TRAP_MODE` |
| `clic_ack(input)` | 向 `base + 4*input` 写 0，清除 pending |
| `clic_input_enabled(input)` | 读 `base + 4*input + 1` 的 IE；timer 输入在窗口映射前读影子 |
| `set_clic_input_enabled(input, enable)` | 写 IE；timer 输入同时更新影子变量 |

`CLIC_TIMER_IE` 影子初值为 `true`：即使定时器使能请求发生在窗口映射之前，`init_clic`
也会在映射后落地该请求。

## 3. 陷阱

`riscv32/trap.rs`：

- `clic_active()` 时 `scause` 有 `中断位 | (level << 16) | input` 编码，cause 取低 12 位；
- 中断分支在 `try_into::<I, E>()` 之前直接
  `dispatch_irq(scause.bits(), TrapOrigin, Some(interrupted_context()))`；
- 异常分支用 `Trap::Exception(exception_code)` 构造，避免 level 位干扰；
- 末尾在 `fp-simd` 下把当前 `sstatus.FS` 写回陷阱帧。

`trap.S`/`trap_tls.S`：

- 向量基址要求 64 字节对齐（`init_clic` 断言）；
- `sret` 前若 `stvec` 低两位为 CLIC 模式（`0b11`），写 `scause = 0`，避免返回后保留中断级别。

`riscv32/timer.rs`：

- `irq_enabled`/`set_irq_enabled` 在 CLIC 模式下走 CLIC IE，不再读写 `sie`；
- 定时器到期仍经 SBI `set_timer`。

## 4. someboot 检测

`arch/riscv/riscv32/entry.rs::primary_entry`：

```rust
if crate::fdt::fdt_compatible_reg(&["riscv,clic", "esp,esp32s31-clic"]).is_some() {
    unsafe { ax_cpu::boot::mark_clic_only() };
}
```

发生在运行时定时器初始化之前，保证后续 `sie` 路径不会被使用。

## 5. somehal 接线

`platforms/somehal/src/arch/riscv/clic.rs`：

1. `fdt_compatible_reg(&["riscv,clic"])` 找窗口；
2. `common::ioremap(reg.start, reg.len())` 映射整段 S-mode 窗口；
3. `ax_cpu::boot::init_clic(mmio.as_ptr())`；
4. `ack(input)` 转发 `ax_cpu::boot::clic_ack`。

`arch/riscv/mod.rs`：

- `begin_irq(raw)`：CLIC 激活时先 `ack(raw & 0x0fff)`；
  - timer/software 输入继续进入共享 IRQ 事务层（构造 `ActiveIrq`）；
  - 其他输入 ack 后打印 `CLIC input {other} is not routed` 并返回 `None`；
- `init_boot_irq_cpu`：riscv32 主 hart 先 `clic::init()`，随后 `irq::init_cpu`；
- 共享 IRQ 层在 CLIC 模式下跳过 `sie` 编程与 `sip::clear_ssoft()`，pending 只由 CLIC ack 管理；
- PLIC 与 AIA/IMSIC（riscv64）使用同一 `ExternalIrqBackend` 抽象，CLIC 不进入该枚举。

## 6. 已验证的语义

`irq_routing` 宿主测试覆盖：

| 输入 | 结果 |
|---|---|
| `INTERRUPT_BIT \| 5` | `Timer` |
| `INTERRUPT_BIT \| (7 << 16) \| 5` | `Timer`（忽略 level） |
| `INTERRUPT_BIT \| (1 << 16) \| 32` | `UnknownInterrupt { cause: 32 }` |
| `10` | `BareSource(10)` |
