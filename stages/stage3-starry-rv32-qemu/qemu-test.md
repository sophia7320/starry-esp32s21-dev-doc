# QEMU 用例与验证

## 1. 用例资产

`test-suit/starryos/qemu/standard/rv32-initramfs/`：

| 文件 | 内容 |
|---|---|
| `qemu-riscv32.toml` | QEMU 参数、成功/失败匹配、超时 |
| `host-initramfs.toml` | `source = "test-suit/starryos/qemu/standard/rv32-initramfs/root"` |
| `root/init` | 静态 ELF32 用户程序 |

`qemu-riscv32.toml`：

| 项 | 值 |
|---|---|
| 机器 | `-machine virt -cpu rv32 -m 256M -smp 1` |
| 控制台 | `-nographic -serial mon:stdio` |
| 失败匹配 | `(?i)\bpanic(?:ked)?\b`、`STARRY_RV32_INIT_FAILED` |
| 成功匹配 | `STARRY_RV32_INIT_PASSED` |
| 超时 | 60 s |

## 2. init 程序

- 静态 ELF32，不依赖动态链接与 rv32 重定位；
- 启动后打印 `STARRY_RV32_INIT_PASSED`，随后睡眠保持进程存活；
- 若加载/执行失败，失败字符串或 panic 触发测试失败。

## 3. 运行路径

1. `parse_test_target` 接受 `riscv32`，选择 `TARGET_RISCV32` 与 `qemu-riscv32` 预设；
2. 构建目标为 `scripts/targets/bare/riscv32imac-unknown-none-elf.json`；
3. 准备 host initramfs，调用 `apply_riscv32_direct_boot_args` 降级启动参数；
4. 启动 QEMU，按 success/fail 正则判定；
5. 释放临时 test-group rootfs。

## 4. 动态用件

`test-suit/starryos/qemu/standard/rv32-dynamic-shell/`：

| 文件 | 内容 |
|---|---|
| `qemu-riscv32.toml` | 成功匹配 `STARRY_RV32_DYNAMIC_SH_PASSED`，失败匹配 panic/`..._FAILED`，超时 60 s |
| `host-initramfs.toml` | 以 `root/` 为 initramfs |
| `root/init` | `#!/bin/sh` 脚本：打印成功标记后阻塞在 `read` |
| `root/bin/sh`、`root/bin/busybox` | BusyBox 1.38.0，ELF32 PIE，动态链接 |
| `root/lib/ld-musl-riscv32-sf.so.1` | musl riscv32-sf 链接器 |

运行路径：内核解析脚本 shebang → 加载动态 `/bin/sh` 与 `PT_INTERP` 解释器 →
auxv 提供 `AT_PHDR`/`AT_ENTRY`/`AT_BASE` → musl 完成重定位并执行脚本。

## 5. 验证结果

```bash
cargo xtask starry test qemu --arch riscv32
```

```text
qemu
└── qemu
    ├── rv32-dynamic-shell
    └── rv32-initramfs
...
Enter user space: ip=0x10000, sp=0x5fffff40
STARRY_RV32_INIT_PASSED
...
STARRY_RV32_DYNAMIC_SH_PASSED
result: 2/2 case(s) passed
```

## 5. 启动日志要点

- 虚拟内存管理、MMU 与 aspace 初始化完成；
- 设备与中断、调度器初始化完成；
- ramfs/proc/sysfs/debugfs/devtmpfs/mqueue 挂载完成；
- `ax-net` 初始化并创建 `lo`；
- alarm task 初始化；
- 进入用户态 `ip=0x10000`、`sp=0x5fffff40`；
- init 输出成功标记。
