# 板级身份与预设

## 1. ax-config

`components/ax-config/src/boards/esp32s31.rs`：

```rust
pub static ESP32S31: Board = Board {
    id: "esp32s31",
    target: TARGET_RISCV32,
};
```

`Board` 只描述身份与目标三元组；`boards/mod.rs` 注册 `mod esp32s31;` 与
`pub use esp32s31::ESP32S31;`。

## 2. DTB 资产

`components/ax-config/src/boards/esp32s31.dts`：

| 节点 | 内容 |
|---|---|
| `/` | `model = "ESP32-S31"`，`compatible = "espressif,esp32s31"`，`#address-cells = 1`、`#size-cells = 1` |
| `/cpus` | `#address-cells = 1`、`#size-cells = 0`、`timebase-frequency = 320000000` |
| `/cpus/cpu@1` | `device_type = "cpu"`、`reg = <1>`、`status = "okay"`、`compatible = "riscv"` |
| `/memory@50000000` | `device_type = "memory"`、`reg = <0x50000000 0x00e78000>` |
| `/interrupt-controller@10a01000` | `compatible = "riscv,clic"`、`reg = <0x10a01000 0x1000>`、`interrupt-controller`、`#interrupt-cells = 1` |

- 只有 hart1 一个 CPU 节点；`timebase-frequency` 从 `/cpus` 读取；
- memory 结束于 pstore 起点 `0x50E78000`；
- 无 UART 节点，控制台走 SBI；
- 无 PLIC 节点，中断只有 CLIC。

DTB 编译：

```bash
dtc -I dts -O dtb \
  -o components/ax-config/src/boards/esp32s31.dtb \
  components/ax-config/src/boards/esp32s31.dts
```

`.dtb` 与 `.dts` 一并提交；修改 DTS 后必须重新生成 DTB。

## 3. ArceOS 预设

`scripts/axbuild/src/arceos/config/presets/esp32s31.rs`：

| 字段 | `esp32s31` | `esp32s31-uspace` |
|---|---|---|
| `name` | `esp32s31` | `esp32s31-uspace` |
| `common` | `ESP32S31`、`log = Info`、`max_cpu_num = 1` | 同左 |
| `features` | 默认 | `ax-std/uspace` |
| `package` | `arceos-helloworld` | `arceos-helloworld` |
| `to_bin` | `false` | `false` |
| `freestanding` | `true` | `true` |
| `app_c` | `None` | `None` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR` | `0x50000000` | `0x50000000` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` | — | `0xC0000000` |
| `SOMEBOOT_RISCV32_PAGE_OFFSET` | — | `0x60000000` |
| `SOMEBOOT_BUILTIN_DTB` | `components/ax-config/src/boards/esp32s31.dtb` | 同左 |

预设经 `presets/mod.rs` 注册到 ArceOS 预设表；`--preset esp32s31` 选择第一个。

非 uspace 构建在 `someboot/build.rs::prepare_riscv32` 中取
`kernel_vaddr = kernel_paddr`、`page_offset = 0`，因此板级 ArceOS 是恒等映射；
`esp32s31-uspace` 用于需要高位内核的用户态构建。

## 4. 环境传递

- 预设的 `with_env` 键值进入 `Cargo.env`，由 `axbuild` 导出给构建脚本；
- `SOMEBOOT_BUILTIN_DTB` 由 `someboot/build.rs` 读取并按工作区根解析；
- `SOMEBOOT_RISCV32_*` 只在 `uspace`/`hv` 构建读取 VADDR/PAGE_OFFSET，其余构建忽略。
