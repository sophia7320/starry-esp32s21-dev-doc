# 原子与调度

- 内核与组件统一从 `ax_atomic` 导入原子类型与 `Ordering`：64 位目标重导出 core；
  RV32 的 64 位原子由 `portable_atomic` 提供；
- RV32 构建启用单核原子后端，不启用 SMP；
- 线程容量使用 `DEFAULT_THREAD_CAPACITY = 4096`；板级小内存场景的容量配置属于阶段 4。
