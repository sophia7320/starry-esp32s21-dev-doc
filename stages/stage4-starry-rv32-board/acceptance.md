# 验收

板级启动的可观察条件：

1. 串口出现 Starry 内核 banner 与初始化日志；
2. CLIC timer 中断持续工作，无 `Unknown trap`、无未路由输入的重复告警；
3. 用户态 init 执行并输出约定标记；
4. 系统保持运行，不出现 init 查找 panic。

实板验证需要 `espflash`、串口与硬件；当前仓库不提供自动化板测入口。
