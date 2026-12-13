# ax-atomic

`components/ax-atomic` 为无原生 64 位原子的目标提供统一原子后端，并在有原生 64 位原子的
目标上保持零成本。

## 1. 类型映射

| 目标 | 32 位及以下类型 | 64 位类型 | `Ordering` |
|---|---|---|---|
| `target_has_atomic = "64"` | `core::sync::atomic::*` | `core::sync::atomic::*` | core |
| 无原生 64 位原子 | core（`AtomicBool`、`AtomicU8/16/32`、`AtomicUsize`、有符号对应类型） | `portable_atomic::{AtomicU64, AtomicI64}` | core |

`target_has_atomic = "64"` 时整个 `core::sync::atomic::*` 原样重导出；RV32 只重导出
≤32 位类型，64 位类型来自 `portable-atomic`。

## 2. 特性

| 特性 | portable-atomic 配置 | 语义 |
|---|---|---|
| `single-core` | `unsafe-assume-single-core` + `s-mode` | 单 hart 下无需跨核原子指令 |
| `smp` | `unsafe-assume-privileged` + `s-mode` | 多 hart 时用全局锁 + 关中断 |
| `fallback` | `fallback` | 通用回退实现（宿主测试等） |

约束：

- `single-core`、`smp`、`fallback` 在 `not(target_has_atomic = "64")` 下必须恰好启用一个，
  否则编译期 `compile_error!`；
- `single-core` 与 `smp` 互斥；
- 所有特性都启用 `portable-atomic/s-mode`，禁止 M-mode 假设。

## 3. AtomicExt

原生 core 原子提供 `try_update`，portable-atomic 提供 `fetch_update`。`AtomicExt` 统一为：

```rust
fn try_update<F>(&self, success: Ordering, failure: Ordering, f: F)
    -> Result<Self::Value, Self::Value>
```

- core 原子：直接调用固有 `try_update`；
- portable 64 位原子：映射到 `fetch_update`。

调用方只从 `ax_atomic` 导入类型与 `Ordering`；需要 `try_update` 的文件按位宽导入
`AtomicExt`。同一文件不混用 `core::sync::atomic`、`std::sync::atomic` 与 `ax_atomic`。

## 4. 依赖接线

- workspace 依赖声明 `version = "0.1.0"` 与 `path`，发布时保留版本要求；
- 按 target 增加依赖：非 host 且无原生 64 位原子的目标启用 `single-core`（SMP 构建改
  `smp`）；
- 使用方：ax-block、axfs-ng-vfs、ax-fs-ng、axfs-ramfs、axfs-backends、ax-net、ax-alloc、
  axlibc、virtio-gpu、ArceOS 测试套件、StarryOS 内核。

## 5. 不变量

- 64 位目标上 `ax-atomic` 是纯重导出，不引入额外状态或间接层。
- RV32 的 64 位原子保持与原生类型相同的 API 形状；调用点不按位宽降级或拆分字段。
- 单核与 SMP 的假设由 Cargo 特性显式选择，不依赖运行期判断。
