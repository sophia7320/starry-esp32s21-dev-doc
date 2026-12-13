# ELF 与初始栈

`os/StarryOS/kernel/src/mm/loader.rs`：

- 使用支持 ELF32 的解析器加载用户 ELF；初始栈布局由 `app_stack_region` 生成，
  保证返回的 `sp` 16 字节对齐（必要时以降低的栈顶重建镜像，并断言 `final_sp % 16 == 0`）；
- 重定位只对 `target_arch = "riscv64"` 实现；其他架构为空实现，因此 RV32 用户程序使用
  静态 `ET_EXEC`；RV32 QEMU init 与板级 init 均按该约束构建。
