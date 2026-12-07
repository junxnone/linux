-----

| Title     | Tools Dev Binutils                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:27Z`                               |
| Updated @ | `2026-12-07T04:03:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/549) |

-----

# readelf objdump nm

GNU **binutils** 提供一组分析二进制文件的工具：`readelf` 读 ELF 结构，`objdump` 反汇编，`nm`
列符号，`strings` 提字符串，`size` 看段大小，`strip`
去符号。排查"符号找不到"、"链接错误"、"程序依赖哪些库"时必不可少。

## ELF 结构

``` mermaid
flowchart TD
    A["ELF 文件"] --> B["ELF Header 类型 架构 入口地址"]
    A --> C["Program Headers 段 loader 使用 LOAD INTERP DYNAMIC"]
    A --> D["Sections 链接使用 .text .data .bss .rodata .symtab .dynsym"]
    A --> E["Section Headers"]
```

图中：\*\*Program
Header（段）\*\*描述加载时如何映射内存，\*\*Section（节）\*\*描述链接时的内容划分；同一个文件有两种视角。

## readelf

``` bash
readelf -h a.out            # ELF 头：类型、架构、入口
readelf -l a.out            # 程序头（段）、解释器 /lib64/ld-linux-x86-64.so.2
readelf -S a.out            # 节表
readelf -s a.out            # 符号表
readelf -d a.out            # 动态段：NEEDED 依赖库、RPATH
readelf -r a.out            # 重定位
readelf -n a.out            # notes，如 Build ID
readelf -p .comment a.out   # 查看编译器版本字符串
```

## objdump

``` bash
objdump -d a.out | less             # 反汇编代码段
objdump -d -S -l a.out              # 混合源码与行号（需 -g 编译）
objdump -M intel -d a.out           # Intel 语法
objdump -t a.out                    # 符号表
objdump -x lib.so | grep NEEDED
objdump -s -j .rodata a.out         # 十六进制查看某节
```

## nm

``` bash
nm a.out                      # 符号及类型
nm -C a.out                   # C++ 符号反修饰（demangle）
nm -D libfoo.so               # 动态符号
nm -u a.out                   # 未定义符号（需要外部提供）
nm --size-sort -S a.out | tail # 按大小排序
```

| 类型字母      | 含义                |
| --------- | ----------------- |
| `T` / `t` | .text 中的全局 / 局部函数 |
| `D` / `d` | 已初始化数据            |
| `B` / `b` | .bss 未初始化数据       |
| `R` / `r` | 只读数据              |
| `U`       | 未定义（需外部提供）        |
| `W`       | 弱符号               |

## 其他

``` bash
strings -n 8 a.out | grep -i version
size a.out                    # text data bss 大小
strip a.out                   # 去掉调试符号，缩小体积
file a.out                    # 文件类型、架构
ldd a.out                     # 依赖的动态库，见 ldd
addr2line -e a.out -f -C 0x401136     # 地址转函数与行号
c++filt _ZN3foo3barEv
```

`ldd` 见 [ldd](0124_Tools_ldd.md)；崩溃地址解析与 [gdb](0243_Tools_gdb.md) 配合。

## 常见场景

| 问题                           | 方法                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------ |
| `undefined reference to foo` | `nm -C libx.a \| grep foo` 找哪个库定义了它                                                        |
| 运行时找不到库                      | `readelf -d a.out \| grep NEEDED` 再看 [动态库与 LD\_LIBRARY\_PATH](0551_Tools_Dev_SharedLib.md) |
| 体积太大                         | `size`、`nm --size-sort` 找大符号，`strip`                                                       |
| 想看某函数汇编                      | `objdump -d --disassemble=main a.out`                                                      |

## Reference

  - [binutils 文档](https://sourceware.org/binutils/docs/)
