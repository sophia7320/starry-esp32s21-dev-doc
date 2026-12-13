# 阶段 PR 文档

本目录存放每个阶段的 PR 文案，每个阶段一份，与对应代码状态实时同步。

## 约定

- 文件按阶段命名：`stage<N>-<topic>.md`。
- 文案结构：标题、目标、方案（按组件）、验证、范围与限制。
- 已提交的 PR 文案以 GitHub PR 描述为权威来源，本地文件与 GitHub 描述保持逐字一致；
  代码状态变化时先更新 PR 描述，再同步本地文件。
- 未提交的 PR 文案在文件头标注 `DRAFT`；已提交的 PR 文案记录 PR 链接与当前状态。

## 索引

| 文件 | 阶段 | 状态 |
|---|---|---|
| [stage1-arceos-rv32-qemu.md](stage1-arceos-rv32-qemu.md) | ArceOS RV32 QEMU | 已提交，[rcore-os#3318](https://github.com/rcore-os/tgoskits/pull/3318) |
| [stage2-arceos-rv32-board.md](stage2-arceos-rv32-board.md) | ArceOS RV32 ESP32-S31 板级 | 已提交，[rcore-os#3368](https://github.com/rcore-os/tgoskits/pull/3368) |
| [stage3-starry-rv32-qemu.md](stage3-starry-rv32-qemu.md) | Starry RV32 QEMU | 已提交，[rcore-os#3375](https://github.com/rcore-os/tgoskits/pull/3375) |
| [stage4-starry-rv32-board.md](stage4-starry-rv32-board.md) | Starry RV32 ESP32-S31 板级 | DRAFT，未提交 |
