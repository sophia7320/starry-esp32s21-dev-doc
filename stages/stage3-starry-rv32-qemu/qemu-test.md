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
3. 准备 host initramfs，将 `QemuConfig` 的 `boot.initramfs`/`boot.cmdline` 交给 ostool 原生转换为 QEMU 启动参数；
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

## 5. ABI 回归用件

`test-suit/starryos/qemu/standard/rv32-abi/`：

| 文件 | 内容 |
|---|---|
| `src/main.c` | 无 libc 的 RV32 静态探针源码 |
| `linker.ld` | 固定 `0x10000` 布局，ELF 头与 `.text` 位于同一 `PT_LOAD` |
| `root/init` | 由 `clang --target=riscv32-unknown-elf` 构建的静态 ELF32 |
| `qemu-riscv32.toml` | 成功匹配 `STARRY_RV32_ABI_PASSED`，失败匹配 panic/`STARRY_RV32_ABI_FAILED` |
| `host-initramfs.toml` | 以 `root/` 为 initramfs |

探针依次验证：

- `clock_settime64(CLOCK_REALTIME)` 设置 6e9 / 6.5e9 / 7e9 秒后，
  `shmget`/`shmat`/`shmdt` 分别令 `shm_ctime`/`shm_atime`/`shm_dtime`
  记录对应 wall-clock 秒；
- `shmctl(IPC_STAT)` 与 `shmctl(SHM_STAT)` 按 84 字节 `shmid64_ds` 布局填写字段，
  且 84..96 字节哨兵未被改写；
- 原始 syscall `4`、`38`、`79`、`80`、`169`、`260` 均返回 `-ENOSYS`；
- 失败时输出 `ABI_CHECK_FAILED: <条件>` 与 `STARRY_RV32_ABI_FAILED`。

## 6. 持续集成

`.github/ci/checks/starry.toml` 注册 `test-starry-riscv32-qemu`：

| 项 | 值 |
|---|---|
| `impact_targets` | `["starry:riscv32"]` |
| `suite` | `kind = "starry-qemu"`、`arch = "riscv32"` |
| `command` | `target/debug/tg-xtask starry test qemu --arch riscv32` |

容器镜像 `container/Dockerfile` 的 QEMU `--target-list` 包含 `riscv32-softmmu`；
`container/check-env.sh` 与 `.github/workflows/reusable-check-matrix.yml` 的
`Preflight container` 校验 `qemu-system-riscv32`，`check-env.sh` 同时校验
`rust-src`。RV32 构建使用自定义 JSON target 与 `-Z build-std`，不额外安装 rustup target。

`scripts/test/ci_impact.py::ARCH_TARGETS` 增加
`riscv32 = "riscv32imac-unknown-none-elf"`；`CI_IMPACT_ARCHES` 按 OS 实际检查声明划分
影响目标（Starry 含 riscv32，ArceOS 与 AxVisor 不含），`scripts/test/ci_plan.py` 的
`SUPPORTED_IMPACT_TARGETS` 由它派生。`scripts/test/ci_suite.py` 对未注册架构
（如 ArceOS 的 riscv32 测试路径）回退到该 OS 已注册的 QEMU 检查，并按路径架构过滤
板级消费者。Starry 根包或 `test-suit/starryos` 的 RV32 改动会选中该 qemu 任务，
命令失败直接使任务结论失败。容器镜像的重新构建与发布由容器发布流程执行，本地未执行镜像构建。

## 7. 验证结果

```bash
cargo xtask starry test qemu --arch riscv32
```

```text
qemu
└── qemu
    ├── rv32-abi
    ├── rv32-dynamic-shell
    └── rv32-initramfs
...
Enter user space: ip=0x10000, sp=0x5fffff40
STARRY_RV32_INIT_PASSED
...
STARRY_RV32_DYNAMIC_SH_PASSED
...
STARRY_RV32_ABI_PASSED
result: 3/3 case(s) passed
```

## 8. 启动日志要点

- 虚拟内存管理、MMU 与 aspace 初始化完成；
- 设备与中断、调度器初始化完成；
- ramfs/proc/sysfs/debugfs/devtmpfs/mqueue 挂载完成；
- `ax-net` 初始化并创建 `lo`；
- alarm task 初始化；
- 进入用户态 `ip=0x10000`、`sp=0x5fffff40`；
- init 输出成功标记。
