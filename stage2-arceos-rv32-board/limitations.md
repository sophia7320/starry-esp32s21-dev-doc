# 限制

- 无 UART0 驱动与 UART 中断路由；串口输出依赖 SBI console。
- CLIC 只路由 timer（5）与软件中断（1）；其他输入统一 ack 后忽略。
- `flush_icache_all` 仅为 `fence.i`；未实现该 SoC 的 vendor I-cache 维护。
- 单 hart；SMP 不支持。
- 实板验证依赖硬件、`espflash` 与串口，不进入自动化测试矩阵。
