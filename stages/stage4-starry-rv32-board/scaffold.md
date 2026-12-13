# 现有板级脚手架

`scripts/axbuild/src/starry/config/presets/esp32s31.rs` 提供：

| 项 | 值 |
|---|---|
| 名称 | `esp32s31` |
| 内核加载 | `0x5000_0000` |
| 内核虚拟地址 | `0xC000_0000` |
| 直接映射基址 | `0x6000_0000` |
| 设备 | `max_cpu_num = 1`、`log = Info` |
| 代码尺寸 | `-Copt-level=z`（默认 `opt-level=3` 超出 4 MiB `linux` 分区） |
| DTB | 内嵌 `esp32s31.dtb` |
| initramfs | 无（`fit_its: None`） |

由此得到的板级布局：

| 区域 | 虚拟地址 | 映射 |
|---|---|---|
| 直接映射 | `0xB000_0000..0xB0E7_8000` | `0x6000_0000 + PA`，RAM `0x5000_0000..0x50E7_8000` |
| 内核镜像 | `0xC000_0000` | `0x5000_0000` |
| 用户空间 | `0x0000_1000..0x6000_0000` | 1.5 GiB |

阶段 1、2 的 someboot/somehal/axcpu 行为直接复用：内嵌 DTB、CLIC 输入 ack、SBI 控制台、
CLIC timer，以及 `PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS` 的约束。
