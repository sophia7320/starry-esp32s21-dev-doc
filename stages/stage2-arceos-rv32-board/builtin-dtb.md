# 内置 DTB

## 嵌入

`platforms/someboot/build.rs`：

- 读取 `SOMEBOOT_BUILTIN_DTB`，相对路径按工作区根（`CARGO_MANIFEST_DIR/../..`）解析并规范化；
- 输出 `cargo:rerun-if-env-changed` 与 `cargo:rerun-if-changed`；
- 生成 `OUT_DIR/builtin_dtb.rs`：设置时为 `include_bytes!` 的静态切片，未设置时为空切片。

静态量放在独立生成文件而不是 `defines.rs`，避免 `consts.rs` 与 `arch/riscv/addrspace.rs`
重复嵌入。`arch/riscv/addrspace.rs` 通过 `include!` 引入该生成文件。

## 选择

`platforms/someboot/src/arch/riscv/mod.rs::select_boot_fdt`：

- 固件传入 `a1 != 0` 时直接使用固件 FDT；
- 否则使用内嵌 DTB：按 `VM_LOAD_ADDRESS`/`KERNEL_LOAD_ADDRESS` 把链接地址换算为物理地址
  （重定位之后调用）。

`arch/riscv/riscv32/entry.rs` 与 `riscv64/entry.rs` 都写
`crate::fdt::FDT_ADDR = select_boot_fdt(fdt_addr)`。QEMU 保留固件 FDT 路径；
ESP32-S31 loader 的 `a1` 为空场景使用内嵌 DTB。

## 兼容区间查询

`platforms/someboot/src/fdt/mod.rs::fdt_compatible_reg(&[&str]) -> Option<Range<usize>>`：

- 用 `resource::find_enabled_node` 跳过 `status = "disabled"` 节点；
- 取第一个 `reg`，经 `translate_resource` 完成总线到 CPU 地址转换；
- 返回 `start..start + size`。

宿主测试用 `fdt_edit` 构造两个同 compatible 节点（第一个 disabled），断言返回值来自启用节点。
该接口供 somehal 定位 CLIC 窗口。
