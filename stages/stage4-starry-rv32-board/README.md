# 阶段 4：Starry RV32 ESP32-S31 板级适配

阶段 4 让阶段 3 的 Starry RV32 内核在 ESP32-S31 实板上完成启动并运行用户态 init。
本阶段未开始。

## 当前状态

| 项 | 状态 |
|---|---|
| Starry 板级预设构建 | 通过（含内置 initramfs，镜像 4,972,868 B） |
| 板级镜像内嵌用户态 init | 已实现（静态 ELF32 init，cpio） |
| 实板 Starry 启动 | 未验证（无硬件） |
| flash rootfs | 未实现 |

阶段 3 的内核已在 QEMU 上运行用户态 init；板级差异集中在中断、内存预算、用户态镜像来源与
flash 布局。

## 文件

| 文件 | 内容 |
|---|---|
| [scaffold.md](scaffold.md) | 现有板级预设、地址布局与复用行为 |
| [board-image-state.md](board-image-state.md) | 板级镜像现状与 init 查找失败路径 |
| [required-changes.md](required-changes.md) | 待实现的语义变更 |
| [acceptance.md](acceptance.md) | 板级验收条件 |
