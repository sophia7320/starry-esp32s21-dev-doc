# 限制

- RV32 SMP 未启用；本阶段只验证单 hart。
- SMP-only 用例在单核下跳过，未实际执行。
- 本阶段不包含 StarryOS 内核、ESP32-S31 板级与 RV32 ktest。
- `ostool` 本机服务由独立子进程持有并在后续命令间复用，不随启动它的 `tg-xtask` 命令退出；仓库未提供单独的停止子命令。
