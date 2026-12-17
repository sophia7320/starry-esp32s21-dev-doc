# axcpu

## 1. 目录与共享层

`components/axcpu/src/arch/riscv/` 为 RISC-V 族目录，`arch/mod.rs` 通过 `cfg_select!` 把
`riscv32`/`riscv64` 暴露为 `current`。

| 层 | 内容 |
|---|---|
| 共享 | `asm.rs`、`barrier.rs`、`boot.rs`、`cache.rs`、`interrupt.rs`、`local_state.rs`、`registers.rs`、`macros.rs`、`kernel_copy.S`、`user_atomic.S`、`user_copy.S` |
| riscv32 | `context.rs`、`mmu.rs`、`paging/`、`timer.rs`、`capability.rs`、`uspace.rs`、`trap.rs`、`trap.S`、`trap_tls.S`、`entry/` |
| riscv64 | 上述位宽文件 + `virtualization/`（RV32 不编译 H 扩展路径） |

共享汇编通过 `REG_L`/`REG_S` 或按位宽选择文件；`sext.w` 等 64 位指令受 `XLENB` 保护。

## 2. Sv32

`riscv32/paging/stage1.rs`：

| 项 | 值 |
|---|---|
| PTE 宽度 | 32 位 |
| 页大小 | 4 KiB |
| 层级 | 2 级，`LEVEL_BITS = [10, 10]` |
| 最大块映射层级 | 2 |
| PPN 字段 | PTE[31:10]，编码 PA[33:12]；`PPN_MASK = (1 << 22) - 1` |
| 标志位 | `V=1<<0`、`R=1<<1`、`W=1<<2`、`X=1<<3`、`U=1<<4`、`G=1<<5`、`A=1<<6`、`D=1<<7`、`NON_PRESENT_HUGE=1<<8` |

- `leaf_flags`：默认置 `A|D`；非空映射置 `V`；读或写置 `R`；写置 `W`；执行置 `X`；
- `from_parts` 只编码 PPN 与标志，不选择映射策略；对齐与保留位由调用方保证；
- `canonicalize_vaddr` 用显式掩码/`checked_shl`，避免 32 位下 `1usize << 32` 溢出。

`riscv32/mmu.rs`：

- `read_satp` 返回 `riscv::register::satp::Satp`；
- `install_page_table(mode, space)`：断言根地址 4 KiB 对齐（64 位额外断言高位为 0），
  写 `satp`（mode、ASID、根 PPN）后本地 `flush_tlb(None)`；
- 不做远端 hart 同步；表生命周期由调用方持有。

## 3. 陷阱

`TrapFrame`（`#[repr(C, align(16))]`）：

| 字段 | 含义 |
|---|---|
| `regs` | 32 个通用寄存器 |
| `sepc` | 异常返回地址 |
| `sstatus` | 进入陷阱时的状态（SPP 区分 User/Kernel） |
| `reserved: [usize; 2]` | 保持 16 字节对齐的显式填充 |

入口汇编把内核栈指针保存在 `sscratch`；`interrupted_context()` 从 `ip`、`sp`、`s0` 与
`origin()` 构造中断采样。

`handle_trap` 顺序：

1. 读 `scause`、`stval`；CLIC 模式下取低 12 位作为 cause；
2. `exception-table` 特性下，仅注册过的 nofault PC 允许 `fixup_nofault_exception` 吞掉；
3. 中断：`dispatch_irq(raw_scause, TrapOrigin::{Kernel,User}, interrupted_context)`；
4. 异常：页错误走 `handle_page_fault(READ/WRITE/EXECUTE)`，断点走 `handle_breakpoint`；
5. 未知/未注册：打印现场与 backtrace 后 panic；
6. `fp-simd` 下把当前 `sstatus.FS` 写回陷阱帧，随任务上下文保存。

## 4. 浮点上下文

`FpState`：

| 字段 | 含义 |
|---|---|
| `fp: [u32; 32]` | 32 个 32 位浮点寄存器 |
| `fcsr: u32` | 浮点控制/状态寄存器 |
| `fs: FS` | Dirty/Clean/Initial/Off |

`fp-simd` 下：

- `save`/`restore` 使用 `fsw`/`flw`/`fmv.w.x` 与 `fcsr`；
- `switch_to(next)`：
  1. 若当前 `sstatus.FS == Dirty`，保存当前状态并把 `self.fs` 置 `Clean`；
  2. 若 next 为 `Clean`/`Initial`，先置 `FS = Dirty` 再恢复寄存器（kernel 上下文可能为 `Off`）；
  3. 按 next 的 `FS` 恢复（`Initial` 清零 FP 寄存器并将 `fcsr` 复位为 0，`Off` 跳过）；
  4. 写回 `sstatus.FS`；
- FP 状态只在调度切面切换，陷阱路径不单独保存寄存器。

## 5. TLS 与用户拷贝

- 链接模板把 `.tdata`/`.tbss` 按 8 字节对齐，RV32 的 TP 相对偏移与 64 位保持一致；
- `PTHREAD_ATTR_SIZE` 由 `libc::pthread_attr_t` 实际大小决定；
- 用户拷贝/原子汇编（`user_copy.S`、`user_atomic.S`、`kernel_copy.S`）使用位宽宏选择
  `lw/sw` 或 `ld/sd`，RV32 路径不使用 `sext.w` 以外的 64 位专用指令。

## 6. lockdep

class key 与 subclass 分开存储；subclass 不再压入指针对齐低位。RV32 的 `Location`
指针只有 4 字节对齐，因此不能把 subclass 编码进低位。
