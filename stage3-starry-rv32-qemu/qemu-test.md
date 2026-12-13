# QEMU 用例与验证

## 用例

`test-suit/starryos/qemu/standard/rv32-initramfs/`：

| 文件 | 语义 |
|---|---|
| `qemu-riscv32.toml` | `-machine virt -cpu rv32 -m 256M -smp 1`；失败匹配 `panic`、`STARRY_RV32_INIT_FAILED`；成功匹配 `STARRY_RV32_INIT_PASSED`；超时 60 s |
| `host-initramfs.toml` | 以 `root/` 为 initramfs 内容 |
| `root/init` | 静态 ELF32；打印 `STARRY_RV32_INIT_PASSED` 后睡眠 |

`test/normal/starry/qemu_discovery.rs` 将 `TARGET_RISCV32` 加入支持的 Starry QEMU 目标。

## 验证

```bash
cargo xtask starry test qemu --arch riscv32 -c rv32-initramfs
```

结果：`1/1 case(s) passed`。启动日志显示内核完成虚拟内存、设备与中断、调度器、
ramfs/proc/sysfs、`ax-net` 初始化后进入用户态，init 输出成功标记。
