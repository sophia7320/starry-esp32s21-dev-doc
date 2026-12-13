# 需要实现的语义变更

1. 板级用户态镜像
   - 在板级镜像中内嵌 RV32 initramfs（静态 ELF32 `/init`），并在启动时把其位置传给内核
     （内嵌到内核镜像或由 someboot 写入 FDT `/chosen` 的 initrd 属性）。
   - 用户 ELF 约束不变：RV32 重定位未实现，init 必须是静态 `ET_EXEC`。
2. 内存预算
   - 板级可用 RAM 约 14.5 MiB；`DEFAULT_THREAD_CAPACITY = 4096` 是全局默认值，板级没有覆盖。
   - 需要在板级配置中给出线程容量/栈预算，避免启动期堆耗尽。
3. 中断与控制台
   - 维持阶段 2 的约束：SBI DBCN 控制台、CLIC timer（输入 5）、软件中断（输入 1），
     其他 CLIC 输入 ack 后忽略；UART0 驱动与 UART 中断路由未实现。
   - I-cache 维护仍为 `fence.i`；不修改该行为则用户态代码加载依赖该指令的语义。
4. Flash rootfs（可延后）
   - 读取 `rootfs`（squashfs）与 `data`（UBIFS）需要 hart0 mailbox（ESP-Hosted shm flash）
     与 MTD/文件系统支持；当前未实现。
   - 首版板级启动以 initramfs 为目标，不写 `rootfs`/`data` 分区。
5. 打包与烧写
   - 按 README 的 loader 契约生成 Image 与清单：内核写 `0x210000`，清单写 `0x60F000`
     （最后写）。
   - 仓库内没有 tgoskits 侧的板级打包脚本；`demo/pack.py` 可作为清单格式与偏移的参考实现。
