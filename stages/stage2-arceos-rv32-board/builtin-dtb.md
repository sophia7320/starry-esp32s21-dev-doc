# 内置 DTB

## 1. 嵌入

`platforms/someboot/build.rs`：

1. `Build` 增加 `builtin_dtb: Option<PathBuf>`；
2. `prepare()` 开始时读取 `SOMEBOOT_BUILTIN_DTB`：
   - 相对路径按工作区根（`CARGO_MANIFEST_DIR/../..`）解析；
   - `fs::canonicalize`；不可读时 panic 并打印原路径；
   - 输出 `cargo:rerun-if-env-changed=SOMEBOOT_BUILTIN_DTB` 与
     `cargo:rerun-if-changed=<绝对路径>`；
3. `gen_defines` 额外生成 `OUT_DIR/builtin_dtb.rs`：
   - 设置时：`pub(crate) static BUILTIN_DTB: &[u8] = include_bytes!("<绝对路径>");`
   - 未设置时：`pub(crate) static BUILTIN_DTB: &[u8] = &[];`

静态量不放进 `defines.rs`：该文件被 `src/consts.rs` 与 `arch/riscv/addrspace.rs` 各自
`include!`，放进去会嵌入两份镜像数据。

`arch/riscv/addrspace.rs` 通过 `include!(concat!(env!("OUT_DIR"), "/builtin_dtb.rs"))`
引入该静态量。

## 2. 选择

`platforms/someboot/src/arch/riscv/mod.rs`：

```rust
pub(crate) fn select_boot_fdt(fdt_addr: usize) -> usize {
    if fdt_addr != 0 {
        return fdt_addr;
    }
    let blob = addrspace::BUILTIN_DTB;
    if blob.is_empty() {
        return 0;
    }
    blob.as_ptr() as usize
}
```

- 调用点在 `primary_head_entry`（`relocate::apply()` 之后、MMU 之前）：此时运行地址等于
  物理地址，`blob.as_ptr()` 即物理地址；
- `FDT_ADDR` 保存**物理地址**；后续 `fdt_addr()` 在使用前做 `phys_to_virt`；
- 固件传入 `a1 != 0` 时完全不触碰内置 DTB；
- 未设置 `SOMEBOOT_BUILTIN_DTB` 且固件不传 FDT 时 `FDT_ADDR = 0`，依赖 FDT 的路径返回 `None`。

`save_fdt()` 在 early RAM 中分配与源等长的 8 字节对齐缓冲，把当前 FDT 复制过去并改写
`FDT_ADDR`。固件 FDT 与内置 DTB 走同一路径；之后 FDT 不依赖固件内存或内核镜像位置。

## 3. 兼容区间查询

`platforms/someboot/src/fdt/mod.rs`：

```rust
pub fn fdt_compatible_reg(compatibles: &[&str]) -> Option<Range<usize>> {
    let fdt = fdt_base()?;
    resource::find_enabled_node(&fdt, |node, buses| {
        if !node.compatibles().any(|c| compatibles.contains(&c)) {
            return None;
        }
        let reg = node.reg()?.next()?;
        let size = usize::try_from(reg.size?).ok()?;
        let start = usize::try_from(
            resource::translate_resource(buses, reg.address, size)?
        ).ok()?;
        Some(start..start.checked_add(size)?)
    })
}
```

语义：

- 遍历启用节点（跳过 `status = "disabled"`），按 compatible 匹配；
- 取该节点的第一个 `reg`；
- 通过 `translate_resource` 完成总线地址到 CPU 地址的转换；
- 溢出/转换失败返回 `None`。

宿主测试用 `fdt_edit` 构造两个同 compatible 节点（第一个 disabled），断言返回启用节点的
`reg`，并覆盖地址转换路径。

## 4. 使用方

- `someboot` 入口：`fdt_compatible_reg(&["riscv,clic", "esp,esp32s31-clic"])` 判断
  CLIC-only hart；
- `somehal::arch::riscv::clic`：`fdt_compatible_reg(&["riscv,clic"])` 定位 S-mode 窗口后
  `ioremap`。
