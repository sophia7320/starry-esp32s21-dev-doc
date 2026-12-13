# ax-atomic

新增 `components/ax-atomic`，为无原生 64 位原子的目标提供统一后端：

- `target_has_atomic = "64"`：整体重导出 `core::sync::atomic::*`，零成本。
- RV32：重导出 core 的 ≤32 位原子类型与 `Ordering`，64 位原子取
  `portable_atomic::{AtomicU64, AtomicI64}`。
- 特性互斥：`single-core`、`smp`、`fallback` 只能选一，编译期 `compile_error!`。
- `AtomicExt::try_update`：把统一更新接口映射到原生 `try_update` 或 portable 的 `fetch_update`。

使用面：ax-block、axfs-ng-vfs、ax-fs-ng、axfs-ramfs、axfs-backends、ax-net、ax-alloc、axlibc、
virtio-gpu、ArceOS 测试套件、StarryOS 内核。同一文件不混用 `core`/`std`/`ax_atomic` 三套原子。
