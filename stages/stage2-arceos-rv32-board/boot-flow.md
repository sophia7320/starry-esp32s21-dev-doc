# 启动流程

## 1. 厂商 loader

1. 把 `opensbi` 分区前 192 KiB 拷贝到 `0x50F00000`；
2. 读取 `linux` 分区末尾 12 字节清单 `{magic 0x455A4953, image_size, crc32}`；
3. 校验 `image_size <= part->size - 12`，按 `image_size` 读取分区到 `0x50000000`；
4. 校验 CRC32 与 `0x38` 的 `0x05435352`；
5. 校验 `u64 @ 0x10` 的 span：`image_size <= span` 且
   `0x50000000 + span <= 0x50E80000`；
6. 在 hart1 上进入 OpenSBI `fw_jump`，`FW_JUMP_ADDR = 0x50000000`。

loader 不向内核传递 DTB；`a1` 为空由 someboot 处理。

## 2. someboot RV32

1. `_head` 中的 Image 头跳板进入 `kernel_entry`；
2. `relocate::apply()` 修正 `R_RISCV_RELATIVE`，此后运行地址等于物理加载地址；
3. 清 BSS、初始化 early trap；
4. `select_boot_fdt(a1)`：`a1 != 0` 用固件 FDT，否则用内嵌 DTB；
5. SBI 控制台初始化，打印 `RISC-V32 SBI kernel entry.`；
6. `primary_init_early` 登记内核物理/链接范围；
7. 从 `/cpus/timebase-frequency` 读取 320 MHz；
8. FDT 含 `riscv,clic`/`esp,esp32s31-clic` 时标记 CLIC-only；
9. `enable_mmu(early_mmio)` 建立 early UART 页与内核映射；
10. `save_fdt()` 把当前 FDT 复制到 early RAM 并改写 `FDT_ADDR`，后续访问经
    `phys_to_virt` 转换。

## 3. ArceOS 内核

- 非 uspace 构建：`kernel_vaddr = kernel_paddr = 0x50000000`、`page_offset = 0`，
  恒等映射；内核镜像入口即 `0x50000000`。
- 物理内存图来自 DTB memory 节点 `0x50000000..0x50E78000`；
  pstore、fw-heap、OpenSBI 不在其中。
- CLIC 窗口由 somehal 在中断初始化时经 `fdt_compatible_reg` 找到并映射，
  `init_clic` 切换 `stvec` 到 CLIC 模式。
- 控制台与定时器经 SBI；初始化完成后主任务打印 `Hello, world!`。

## 4. 失败签名

| 现象 | 原因方向 |
|---|---|
| 无任何串口输出 | Image 头/清单、SBI console 路径 |
| `Unknown trap` | CLIC cause 解码未生效 |
| 重复 `unsupported RISC-V interrupt cause` | 未按 CLIC 低 12 位解码 |
| banner 前停止 | 内置 DTB 未嵌入或 `SOMEBOOT_BUILTIN_DTB` 路径错误 |
| banner 后反复重入 | CLIC pending 未清除（窗口或偏移错误） |
