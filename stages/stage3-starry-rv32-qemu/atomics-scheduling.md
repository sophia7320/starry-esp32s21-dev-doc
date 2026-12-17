# 原子与调度

## 1. 原子

- 内核与组件统一从 `ax_atomic` 导入原子类型与 `Ordering`；
- 64 位目标 `ax_atomic` 重导出 core，零成本；
- RV32 的 64 位原子由 `portable_atomic` 提供；
- RV32 构建启用 `single-core` 原子后端，不启用 SMP；
- 同一文件不混用 `core`/`std`/`ax_atomic` 三套原子。

## 2. 线程容量

| 项 | 值 |
|---|---|
| `DEFAULT_THREAD_CAPACITY` | `4096` |
| `RuntimeConfig::with_thread_capacity` | 提供覆盖入口 |
| 阶段 3 调用方 | 无；QEMU 预设未设置 `AX_TASK_THREAD_CAPACITY`，使用默认 `4096` |

调度器按容量预分配线程键/成员表。阶段 4 板级预设设置 `AX_TASK_THREAD_CAPACITY=256`
覆盖默认容量（见 `../stage4-starry-rv32-board/board-image-state.md`）；本阶段的 QEMU 构建
仍使用默认 `4096`。

## 3. 单核配置

- QEMU 预设 `max_cpu_num = 1`；
- 测试 QEMU 参数 `-smp 1`；
- 单核下持有者关闭抢占后不可被抢占，因此 raw-lock 竞争检查只在 SMP 配置执行；
- 原子后端与调度容量都假定单 hart；`smp` 特性未启用。

## 4. 抢占与等待

- 线程阻塞/唤醒经 ax-task 的 park/wake 协议；RV32 与 RV64 共用实现；
- 调度器 IPI 在 RV32 走 S 软件中断（QEMU 标准 `sip`，板级 CLIC 输入 1）；
- 定时器 tick 走 SBI `set_timer`。
