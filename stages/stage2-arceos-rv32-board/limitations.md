# 限制

- 无 UART0 驱动与 UART 中断路由；串口输出依赖 SBI console。
- CLIC 只路由 timer（5）与软件中断（1）；其他输入统一 ack 后忽略并告警。
- `flush_icache_all` 仅为 `fence.i`；未实现该 SoC 的 vendor I-cache 维护，
  用户态可执行映射的 I-cache 一致性依赖该指令的语义。
- 单 hart；SMP 不支持。RISC-V32 配置必须显式设置 `max_cpu_num = 1`；未设置（会回退到环境 `SMP` 或默认容量 16）与大于 1 均在配置校验阶段被拒绝，避免落入仅对单核成立的 64 位原子后端。
- `esp32s31-uspace` 预设只用于构建，未在板上验证高位内核路径。
- 实板验证依赖硬件、`espflash` 与串口，不进入自动化测试矩阵；
  CI 覆盖构建与 QEMU 回归，不覆盖板级中断时间线。
