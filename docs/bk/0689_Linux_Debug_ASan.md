-----

| Title     | Linux Debug ASan                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:52Z`                               |
| Updated @ | `2026-12-06T03:32:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/689) |

-----

# AddressSanitizer 崩溃分析

[AddressSanitizer（ASan）](0552_Tools_Dev_Sanitizer.md)
在检测到内存错误时立即终止程序并打印**详细报告**：错误类型、访问地址、发生栈、分配栈、释放栈。学会读这份报告，就能快速定位堆溢出、释放后使用等问题。

## 报告结构

``` text
==1234==ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000010 at pc 0x4011d6 bp 0x7ffc... sp 0x7ffc...
READ of size 4 at 0x602000000010 thread T0
    #0 0x4011d5 in use_buf /src/a.c:12
    #1 0x4012a0 in main /src/a.c:20

0x602000000010 is located 0 bytes inside of 16-byte region [0x602000000010,0x602000000020)
freed by thread T0 here:
    #0 0x7f... in free
    #1 0x401196 in release /src/a.c:8
previously allocated by thread T0 here:
    #0 0x7f... in malloc
    #1 0x401170 in make_buf /src/a.c:4

SUMMARY: AddressSanitizer: heap-use-after-free /src/a.c:12 in use_buf
Shadow bytes around the buggy address: ...
```

| 段落                                           | 含义                                  |
| -------------------------------------------- | ----------------------------------- |
| 第一行                                          | **错误类型**与出错地址                       |
| `READ/WRITE of size N at ...` + 栈            | **出错的访问**发生在哪                       |
| `is located N bytes inside of M-byte region` | 访问的地址相对**哪块已分配/已释放内存**的偏移           |
| `freed by thread ...`                        | **谁释放的**（UAF 类）                     |
| `previously allocated by ...`                | **谁分配的**                            |
| `Shadow bytes`                               | 影子内存图，`fa` 堆红区、`fd` 已释放、`f1~f3` 栈红区 |

## 错误类型速查

| 类型                                 | 含义               | 常见原因                          |
| ---------------------------------- | ---------------- | ----------------------------- |
| `heap-buffer-overflow`             | 堆越界              | 数组下标、`memcpy` 长度错误、off-by-one |
| `stack-buffer-overflow`            | 栈越界              | 局部数组越界                        |
| `global-buffer-overflow`           | 全局/静态数据越界        |                               |
| `heap-use-after-free`              | 释放后使用            | 悬空指针、回调生命周期                   |
| `stack-use-after-return` / `scope` | 返回/作用域后使用局部变量    | 返回局部地址                        |
| `double-free` / `bad-free`         | 重复释放/释放非法指针      | 所有权不清                         |
| `alloc-dealloc-mismatch`           | `new`/`free` 混用  |                               |
| `memory-leaks`                     | LeakSanitizer 泄漏 | 程序结束仍未释放                      |
| `SEGV on unknown address`          | 空指针/野指针          |                               |

## 分析方法

``` mermaid
flowchart TD
    A["读第一行 错误类型"] --> B["出错栈 第一个自己的帧 就是错误点"]
    B --> C{"UAF 或 越界"}
    C -->|UAF| D["看 freed by 与 allocated by 检查生命周期"]
    C -->|越界| E["看 located N bytes 判断 越界方向 与 大小 对应数组长度"]
    D --> F["修复所有权 引用计数 或 复制"]
    E --> F
```

图中：从"错误类型"决定看哪些信息；UAF 关注**谁释放、谁分配**，越界关注**偏移与区域大小**，对照源码确认长度与下标计算。

## 提升报告质量

``` bash
gcc -g -O1 -fsanitize=address -fno-omit-frame-pointer a.c
ASAN_OPTIONS=symbolize=1:print_stacktrace=1:detect_stack_use_after_return=1:strict_string_checks=1 ./a.out
export ASAN_SYMBOLIZER_PATH=$(which llvm-symbolizer)       # 符号化栈（行号）
ASAN_OPTIONS=halt_on_error=0 ./a.out                       # 配合 -fsanitize-recover=address 继续运行
ASAN_OPTIONS=log_path=/tmp/asan ./a.out                    # 日志写文件
```

## 与核心转储配合

``` bash
ASAN_OPTIONS=abort_on_error=1:disable_coredump=0 ./a.out    # 出错时 abort，生成 core
coredumpctl gdb                                              # 见 [coredumpctl](0688_Linux_Debug_coredumpctl.md)
```

其他：`LD_PRELOAD=libasan.so`（对未编译 ASan
的主程序）、`ASAN_OPTIONS=detect_leaks=1`（LSan）。泄漏分析见
[内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。

## 常见坑

  - **误报**：自定义分配器或 `memcpy` 重叠；可用
    `__attribute__((no_sanitize("address")))` 与
    `__asan_poison_memory_region` 标注。
  - 堆栈符号化失败（只有地址）：缺 `llvm-symbolizer` 或没 `-g`。
  - ASan 与某些 `ulimit -v` 冲突，见 [valgrind](0319_Tools_valgrind.md) 对比。
  - 内核态使用 KASAN，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)。

## Reference

  - [ASan
    算法](https://github.com/google/sanitizers/wiki/AddressSanitizerAlgorithm)
  - [ASan 文档](https://clang.llvm.org/docs/AddressSanitizer.html)
