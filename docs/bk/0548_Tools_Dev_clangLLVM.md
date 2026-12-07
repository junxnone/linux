-----

| Title     | Tools Dev clangLLVM                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:20Z`                               |
| Updated @ | `2026-12-07T04:03:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/548) |

-----

# clang 与 LLVM

**LLVM** 是模块化的编译器基础设施，**clang** 是它的 C/C++/Objective-C 前端，命令与 [gcc 与
make](0242_Tools_gcc.md)
基本兼容，但**错误信息更友好、静态分析与工具链更丰富**（clang-format、clang-tidy、clangd、sanitizers）。

## 架构

``` mermaid
flowchart LR
    A["C C++ 源码"] -->|clang 前端| B["LLVM IR 中间表示"]
    A2["Rust 源码"] -->|rustc| B
    B --> C["优化 passes opt"]
    C --> D["后端 llc 选择目标架构"]
    D --> E["x86 ARM RISC-V 机器码"]
    E --> F["链接 lld"]
```

图中：多种语言前端都编译到同一个 **LLVM IR**，再由通用优化器和各架构后端生成机器码；这是 clang、Rust、Swift
等共享优化与目标支持的原因。

## 常用命令

``` bash
sudo apt install clang lld clang-format clang-tidy clangd
clang -O2 -Wall main.c -o main
clang++ -std=c++20 main.cpp -o main
clang -S -emit-llvm main.c -o main.ll         # 输出可读的 LLVM IR
clang -fuse-ld=lld main.o -o main             # 使用 lld 链接，更快
clang --target=aarch64-linux-gnu --sysroot=/path -c a.c   # 交叉编译
clang -### main.c                             # 查看内部实际执行的命令
```

## 工具

| 工具                                      | 作用                                                       |
| --------------------------------------- | -------------------------------------------------------- |
| `clang-format`                          | 按 `.clang-format` 格式化代码                                  |
| `clang-tidy`                            | 静态检查与现代化重构                                               |
| `clangd`                                | 语言服务器（补全、跳转、诊断），配合 `compile_commands.json`               |
| `scan-build`                            | 静态分析                                                     |
| `llvm-objdump` `llvm-nm` `llvm-readelf` | 二进制工具，见 [readelf objdump nm](0549_Tools_Dev_Binutils.md) |
| `lldb`                                  | 调试器，对应 [gdb](0243_Tools_gdb.md)                          |
| `opt` / `llc`                           | IR 优化 / 后端                                               |
| `lld` / `mold`                          | 链接器                                                      |

生成 `compile_commands.json`：

``` bash
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON ..
bear -- make                   # 或用 bear 抓取 make 过程
```

## clang 与 gcc 对比

| 项目        | gcc                        | clang                          |
| --------- | -------------------------- | ------------------------------ |
| 诊断信息      | 较简洁                        | 更清晰，有修复建议                      |
| 编译速度      | 较慢                         | 通常更快                           |
| 优化        | 成熟，部分场景更优                  | 相当                             |
| Sanitizer | 支持                         | 起源于此，支持最完整                     |
| 许可        | GPL                        | Apache 2.0 with LLVM exception |
| 生态        | Linux 内核主要用 gcc（也支持 clang） | macOS/Android 默认               |

## 在项目中切换

``` bash
CC=clang CXX=clang++ cmake ..
make CC=clang
update-alternatives --config c++        # 见 update-alternatives
```

更多相关：[cmake](0245_Tools_cmake.md)、[Valgrind 与 sanitizer
入门](0552_Tools_Dev_Sanitizer.md)、[update-alternatives](0016_Tools_OS_updatealternatives.md)。

## Reference

  - [LLVM](https://llvm.org/)
  - [Clang 文档](https://clang.llvm.org/docs/)
