# 控制台与定时器

## 1. 控制台

- 无 UART0 驱动；`ArchConsoleOps` 选择 SBI 输出路径（OpenSBI DBCN）；
- 启动页表把 early UART 页从普通 RAM 映射中排除，单独建立设备映射；
- console 状态机：

| 状态 | 触发 | 行为 |
|---|---|---|
| 正常 | 内核运行 | 经 SBI 输出 |
| `Relocating` | MMU 切换前 | 记录状态，不依赖旧映射 |
| 完成 | MMU 切换后 | 完成重映射状态迁移，继续输出 |

固件提供 UART 节点时仍可由 early console 使用 MMIO；ESP32-S31 的 DTB 不含 UART 节点，
因此固定走 SBI。

## 2. 定时器

| 项 | 实现 |
|---|---|
| 计数读取 | RV32 用 `timeh`/`time`/`timeh` 循环重读，拼成 64 位 |
| 频率 | `/cpus/timebase-frequency` = 320 MHz |
| 到期设置 | SBI TIME `set_timer(stime_value: u64)`，RV32 参数拆寄存器对 |
| 本地使能 | CLIC 模式：timer 输入 5 的 IE；非 CLIC：`sie.STIE` |
| 重启时的屏蔽 | 启动早期 `set_timer(u64::MAX)`，避免固件遗留 timer 触发 |

`timeh` 存在，读取不需要软件回绕跟踪；循环保证高低 32 位一致。

## 3. 中断输入

| 输入 | 用途 |
|---|---|
| CLIC 5 | S 定时器 |
| CLIC 1 | S 软件中断（IPI） |
| 其他 | `begin_irq` 中 ack 后打印未路由告警并返回 `None` |

IPI 经 SBI `send_ipi`；发送前执行 `ax_cpu::barrier::data_fence()`，保证共享内存发布先于
doorbell 可见。CLIC 模式下不写 `sip`，pending 由 CLIC ack 清除。
