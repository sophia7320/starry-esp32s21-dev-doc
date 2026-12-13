# 用户空间布局

## 1. 配置选择

`os/StarryOS/kernel/src/config/mod.rs` 按目标选择：

```rust
cfg_select! {
    target_arch = "riscv32" => { mod riscv32; pub use riscv32::*; }
    ...
}
```

## 2. 用户地址空间

`os/StarryOS/kernel/src/config/riscv32.rs`：

| 常量 | 值 | 语义 |
|---|---|---|
| `KERNEL_STACK_SIZE` | `0x4_0000` | 内核栈 256 KiB |
| `USER_SPACE_BASE` | `0x1000` | 用户空间起点 |
| `USER_SPACE_MAX_SIZE` | `0x5fff_f000` | 用户空间上限 `0x6000_0000`（1.5 GiB） |
| `USER_STACK_TOP_MAX` | `0x6000_0000` | 初始栈顶上限 |
| `USER_STACK_SIZE` | `0x80_0000` | 用户栈 8 MiB |
| `USER_HEAP_BASE` | `0x4000_0000` | brk 起点 |
| `USER_HEAP_SIZE` | `0x1_0000` | 初始堆 |
| `USER_HEAP_SIZE_MAX` | `0x1000_0000` | 最大堆 |
| `SIGNAL_TRAMPOLINE` | `0x5f00_0000` | 信号跳板，位于初始栈 VMA 之下 |

## 3. 内核地址空间

由 someboot 环境选择（Starry 预设）：

| 区域 | 地址 | 映射 |
|---|---|---|
| 内核镜像 | `0xF000_0000`（QEMU）/ `0xC000_0000`（板级） | 物理加载 `0x8040_0000` / `0x5000_0000` |
| 直接映射基址 | `0x6000_0000` | `PAGE_OFFSET + PA` |
| 内核 aspace | `PAGE_OFFSET..0xFFFF_FFFF` | 共享内核半区 |

约束：`PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`。

| 构建 | PAGE_OFFSET | RAM 范围 | 直接映射终点 | VM_LOAD | 结果 |
|---|---|---|---|---|---|
| QEMU | `0x6000_0000` | `0x8000_0000..0x9000_0000`（256 MiB） | `0x7000_0000` | `0xF000_0000` | 不回绕 |
| 板级 | `0x6000_0000` | `0x5000_0000..0x50E7_8000` | `0xB0E7_8000` | `0xC000_0000` | 不回绕 |

若 `PAGE_OFFSET = VM_LOAD_ADDRESS = 0xC000_0000`，板级直接映射回绕到 `0x1000_0000` 并与
外设窗口冲突，因此板级直接映射基址固定为 `0x6000_0000`。

## 4. 布局不变量

- 用户 VA 上限低于内核直接映射起点；
- 内核镜像与直接映射互不重叠；
- `phys_to_virt` 先按 `>= VM_LOAD_ADDRESS` 判定镜像，再按 `>= PAGE_OFFSET` 判定直接映射；
- 用户栈、堆、信号跳板都位于 `USER_SPACE_MAX_SIZE` 以内。
