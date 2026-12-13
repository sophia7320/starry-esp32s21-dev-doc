# 用户空间布局

`os/StarryOS/kernel/src/config/mod.rs` 增加 `target_arch = "riscv32"` 分支，选择
`config/riscv32.rs`。该文件的语义：

| 常量 | 值 | 含义 |
|---|---|---|
| `USER_SPACE_BASE` | `0x1000` | 用户空间起点 |
| `USER_SPACE_MAX_SIZE` | `0x5fff_f000` | 用户空间上限 `0x6000_0000`（1.5 GiB） |
| `USER_STACK_TOP_MAX` | `0x6000_0000` | 初始栈顶上限 |
| `USER_STACK_SIZE` | `0x80_0000` | 用户栈 8 MiB |
| `USER_HEAP_BASE` | `0x4000_0000` | brk 起点 |
| `USER_HEAP_SIZE` / `_MAX` | `0x1_0000` / `0x1000_0000` | 初始/最大堆 |
| `SIGNAL_TRAMPOLINE` | `0x5f00_0000` | 位于初始栈 VMA 之下 |
| `KERNEL_STACK_SIZE` | `0x4_0000` | 内核栈 |

内核虚拟布局由 someboot 环境选择：镜像 `0xC000_0000`、加载 `0x5000_0000`、直接映射基址
`0x6000_0000`。约束是 `PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`，避免直接映射在 32 位回绕
后与外设窗口冲突。
