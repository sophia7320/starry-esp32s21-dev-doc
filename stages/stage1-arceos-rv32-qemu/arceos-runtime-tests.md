# ArceOS 运行时与测试套件

- RV32 禁用 ACPI/PCIe 探测，走 FDT；QEMU 使用 virtio-mmio（`virtio-gpu-device`、
  `virtio-net-device`），不使用 `virtio-gpu-pci`。
- 测试配置 `test-suit/arceos/rust/build-riscv32imac-unknown-none-elf.toml`：
  `max_cpu_num = 1`、`task_stack_size = 0x40000`、`scheduler_tick_ms = 10`。
- 单核下显式跳过 SMP-only 用例并记为 pass：`mem-stage1-transition`、
  `task-fair-idle-pull`、`task-fair-wake-idle-sibling`、`task-ipi`、`task-pi-mutex`、
  `task-rt-policy`、`task-scheduler-irq-window`、`task-cpu-lifecycle`。
- 测试中的 `timespec` 构造与分配大小按 32 位安全取值；task-yield 的 raw-lock 竞争检查仅在
  SMP 配置执行。
