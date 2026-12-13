# 验收

## 1. 通过条件

1. 串口出现 Starry 内核 banner 与初始化日志；
2. CLIC timer 中断持续工作；
3. 用户态 init 执行并输出约定标记；
4. 系统保持运行，不出现 init 查找 panic。

## 2. 失败签名

| 现象 | 原因方向 |
|---|---|
| 无 banner | Image 头/清单、DSB 或 someboot 入口 |
| `Unknown trap` | `scause` 未按 CLIC 低 12 位解码 |
| 重复 `unsupported RISC-V interrupt cause` | 中断分类未屏蔽 level 位 |
| banner 前停止 | 内置 DTB 未嵌入或 DTB 路径错误 |
| banner 后反复重入 | CLIC pending 未清除（窗口/偏移错误） |
| `No working init found` | 板级未提供 initramfs/rootfs |
| 启动期内存分配失败 | 线程容量或镜像体积超出 RAM 预算 |

## 3. 环境

- 实板验证需要硬件、`espflash` 与串口（115200 8N1）；
- 下载/写入地址、工具版本与镜像数据见 `global-data.md`；
- 当前仓库不提供自动化板测入口；CI 覆盖构建与 QEMU 回归。
