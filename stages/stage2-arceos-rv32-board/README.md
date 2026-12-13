# 阶段 2：ArceOS RV32 ESP32-S31 板级适配

阶段 2 在阶段 1 的板无关 RV32 之上增加 ESP32-S31 板级身份、内置 DTB、CLIC 中断、
SBI 控制台与可烧写镜像的构建/打包契约。板级内核以恒等映射运行。

## 验收

| 项 | 状态 |
|---|---|
| `cargo xtask arceos build --preset esp32s31` | 通过 |
| 产物 | ELF32，入口 `0x50000000`，`arceos-helloworld` |
| `cargo xtask clippy --package someboot --package somehal --package ax-driver` | 通过 |
| 实板运行 | 需要硬件与串口；未在自动化环境执行 |

实板可观察启动签名（按代码路径排列）：SBI 控制台早期日志、`Mapping early memory regions...`、
PSRAM `50000000` 映射、`Enabling MMU`、ArceOS banner、`Hello, world!`，之后进入 idle；
不出现 `Unknown trap`，不出现重复的 `unsupported RISC-V interrupt cause`。

## 文件

| 文件 | 内容 |
|---|---|
| [boot-flow.md](boot-flow.md) | loader → OpenSBI → someboot → ArceOS 的逐步流程与检查 |
| [board-identity-presets.md](board-identity-presets.md) | 板级身份、DTB 资产、ArceOS 预设与地址参数 |
| [builtin-dtb.md](builtin-dtb.md) | 内置 DTB 的嵌入、选择、保存与兼容区间查询 |
| [clic.md](clic.md) | CLIC 窗口、ack、输入使能、陷阱解码与板级接线 |
| [console-timer.md](console-timer.md) | SBI 控制台、定时器、CLIC 输入路由 |
| [image-flash.md](image-flash.md) | Image 头、清单、烧写偏移与约束 |
| [limitations.md](limitations.md) | 板级未实现项与验证边界 |
