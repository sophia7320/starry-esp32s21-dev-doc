# 控制台与定时器

- 无 UART0 驱动；控制台经 OpenSBI DBCN（`ArchConsoleOps` 的 SBI 输出路径），MMU 切换期间
  保持 `Relocating` 状态并在切换后完成重映射。
- 定时器：`time`/`timeh` 组合读取 64 位计数（320 MHz）；`set_timer` 经 SBI TIME 扩展，
  64 位参数在 RV32 拆成寄存器对。
- CLIC timer 输入 5 由内核在定时器初始化时使能；IPI 使用 S 软件中断输入 1。
