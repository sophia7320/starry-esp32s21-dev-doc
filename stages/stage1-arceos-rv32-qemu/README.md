# 阶段 1：ArceOS RV32 QEMU 适配

阶段 1 建立板无关的 RV32 支持，并在 `qemu-system-riscv32 virt` 上让 ArceOS 单 hart 通过测试。
本阶段代码同时是后续阶段的公共底座。

## 验收

| 项 | 状态 |
|---|---|
| RV32 单核 QEMU 测试 | `6/6` 通过（SMP-only 用例显式跳过） |
| RV64 完整 QEMU 测试 | `6/6` 通过 |
| `cargo fmt --all` | 通过 |
| `cargo publish --workspace --dry-run --no-verify` | 通过 |
| `cargo xtask clippy --since origin/dev` | 未通过：被 `bitmaps@3.2.1` 未批准未来不兼容诊断阻断（非本阶段改动引入） |

```bash
cargo xtask arceos test qemu --arch riscv32 -g rust
cargo xtask arceos test qemu --arch riscv64 -g rust
cargo fmt --all
cargo publish --workspace --dry-run --no-verify
```

阶段 1 PR 记录通过的检查为上述 QEMU batch、格式检查与发布预检。定向包 clippy 与
`cargo xtask test` 未记录通过结果，不作为本阶段验收项；全量 clippy 的失败来自依赖
未来不兼容检查，不是本阶段代码的诊断。详见 `prs/stage1-arceos-rv32-qemu.md` 的“测试验证”。

## 文件

| 文件 | 内容 |
|---|---|
| [build-and-targets.md](build-and-targets.md) | axbuild 架构描述、裸机/std 构建、QEMU 直接启动参数交接 |
| [ax-atomic.md](ax-atomic.md) | 无原生 64 位原子目标的后端与特性约束 |
| [axcpu.md](axcpu.md) | RISC-V 共享层、Sv32、陷阱、浮点、TLS、lockdep |
| [someboot-somehal.md](someboot-somehal.md) | 启动镜像布局、SBI 控制台、串口/PLIC/CLINT |
| [arceos-runtime-tests.md](arceos-runtime-tests.md) | 驱动选择、测试配置、单核跳过清单 |
| [limitations.md](limitations.md) | 阶段范围与未验证项 |
