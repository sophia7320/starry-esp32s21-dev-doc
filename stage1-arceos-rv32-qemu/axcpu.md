# axcpu

## 目录与共享层

`components/axcpu/src/arch/riscv/` 为 RISC-V 族目录，`current` 按位宽选择
`riscv32`/`riscv64`。共享：`asm.rs`、`barrier.rs`、`boot.rs`、`cache.rs`、`interrupt.rs`、
`local_state.rs`、`registers.rs`、`macros.rs`、`kernel_copy.S`、`user_atomic.S`、
`user_copy.S`。位宽专用：`context.rs`、`mmu.rs`、`paging/`、`timer.rs`、`capability.rs`、
`uspace.rs`、`trap.rs`、`trap.S`、`trap_tls.S`、`entry/`；`riscv64/virtualization/`
不参与 RV32。

## Sv32 与陷阱

- Sv32：`Sv32Pte(u32)`，两级页表，`LEVEL_BITS = [10, 10]`，satp 为 32 位 PPN/ASID 编码。
- `canonicalize_vaddr` 使用显式掩码/`checked_shl`，避免 32 位下 `1usize << 32` 溢出。
- `flush_batch`/TLB 刷新按位宽选择实现。
- 陷阱：`trap.S`、`trap_tls.S` 按位宽提供寄存器宽度；`handle_trap` 统一经 `TrapOrigin` 分发。
- 用户拷贝汇编用 `REG_L/REG_S`；`sext.w` 等 64 位指令受 `XLENB` 保护。
- SBI 封装 `sbi_call(eid, fid, [usize; 6])`，64 位参数在 RV32 拆成寄存器对。

## 浮点与 TLS

- RV32 实现 `FpState`（32 位寄存器 + `fcsr`），保存/恢复使用 `fsw`/`flw`/`fmv.w.x`，
  移除 `fp-simd is not implemented yet` 限制。
- someboot 链接模板把 RISC-V `.tdata`/`.tbss` 按 8 字节对齐，保证 RV32 TP 相对偏移一致；
  `PTHREAD_ATTR_SIZE` 按 `libc::pthread_attr_t` 实际大小计算，不再假定 64 位宽度。

## lockdep

class key 与 subclass 分开存储，不再把 subclass 压入指针对齐低位；RV32 的 `Location`
指针只有 4 字节对齐。
