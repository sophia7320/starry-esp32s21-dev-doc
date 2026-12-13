# ELF 与初始栈

## 1. 加载

`os/StarryOS/kernel/src/mm/loader.rs`：

- `new_user_image_builder` 建立空用户地址空间并共享内核根项；
- 解析 ELF（支持 ELF32），按 `PT_LOAD` 建立映射：
  `USER` 恒置；`PF_R` → `READ`；`PF_W` → `WRITE|READ`；`PF_X` → `EXECUTE`；
- 段间空洞按页填充，段起点按页对齐；
- `map_trampoline` 把信号跳板映射到 `SIGNAL_TRAMPOLINE`。

## 2. 重定位

- 重定位仅对 `target_arch = "riscv64"` 实现；
- 其他架构 `apply_relocations` 为空桩；
- 因此 RV32 用户程序必须是静态 `ET_EXEC`，不依赖 PIE 重定位；
- QEMU init 与阶段 4 的板级 init 都按该约束构建。

## 3. 初始栈

`app_stack_region(args, envs, auxv, sp)`：

1. `app_stack_image` 从栈顶向下写入字符串、`argv`、`envp`、`auxv` 与指针数组；
   返回数据块与最终 `sp`；
2. 若 `final_sp % 16 != 0`，以 `sp - rem` 为栈顶重新生成一次；
3. 断言最终 `sp % 16 == 0`。

映射与写入：

- 栈区 `ustack_start..ustack_top` 映射 `READ|WRITE|USER`；
- `populate_area(user_sp_aligned..ustack_top)` 补齐已写页；
- `uspace.write(user_sp, stack_data)` 写入构造好的栈镜像；
- 堆从 `USER_HEAP_BASE` 映射，初始 `USER_HEAP_SIZE`，可按 `USER_HEAP_SIZE_MAX` 扩展。

QEMU `rv32-initramfs` 的实测入口：`ip = 0x10000`，`sp = 0x5fffff40`。

## 4. 不变量

- 用户栈顶不超过 `USER_STACK_TOP_MAX`；
- 初始 `sp` 16 字节对齐（RV32 的 ABI 要求）；
- 用户可执行映射与信号跳板不重叠；
- 静态 `ET_EXEC` 的入口地址由 ELF 头给出，加载时不重定位。
