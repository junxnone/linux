-----

| Title     | Tools Dev Sanitizer                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:49Z`                               |
| Updated @ | `2026-12-07T04:03:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/552) |

-----

# Valgrind 与 sanitizer 入门

C/C++ 程序常见的内存错误（越界、释放后使用、泄漏、未初始化、数据竞争）往往在运行很久后才表现为崩溃。**Valgrind** 与
**Sanitizer** 能在开发和测试阶段暴露它们。Valgrind 详细用法见
[valgrind](0319_Tools_valgrind.md)。

## 对比

| 项目      | Valgrind (memcheck) | AddressSanitizer (ASan) | 其他 sanitizer                    |
| ------- | ------------------- | ----------------------- | ------------------------------- |
| 原理      | 动态二进制翻译，无需重编译       | 编译期插桩 + 影子内存            | 编译期插桩                           |
| 开销      | 约 10–50 倍慢          | 约 2 倍慢，内存 ×2–3          | 视类型                             |
| 需要 `-g` | 建议                  | 建议                      | 建议                              |
| 检测      | 越界、UAF、泄漏、未初始化      | 越界、UAF、栈/全局越界、泄漏        | UBSan 未定义行为、TSan 数据竞争、MSan 未初始化 |
| 语言      | 任意二进制               | gcc/clang               | gcc/clang                       |

## Sanitizer 用法

``` bash
gcc -g -O1 -fsanitize=address -fno-omit-frame-pointer main.c -o main
./main
gcc -g -fsanitize=undefined main.c        # UBSan：整数溢出、空指针、对齐
gcc -g -fsanitize=thread main.c           # TSan：数据竞争
clang -g -fsanitize=memory main.c         # MSan（仅 clang）：未初始化读
```

ASan 输出示例（节选）：

``` text
==1234==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000014
READ of size 4 at 0x602000000014 thread T0
    #0 0x4011a6 in main main.c:8
```

环境变量：

``` bash
ASAN_OPTIONS=detect_leaks=1:abort_on_error=1:symbolize=1 ./main
UBSAN_OPTIONS=print_stacktrace=1 ./main
```

## 原理

``` mermaid
flowchart LR
    A["编译器插桩 每次内存访问前插入检查"] --> B["影子内存 记录每 8 字节是否可访问"]
    B --> C["malloc 周围放红区 redzone 释放后隔离 quarantine"]
    C --> D["访问红区或已释放内存"]
    D --> E["立即报告 并给出调用栈"]
```

图中：ASan 把真实内存的每 8 字节映射到 1 字节"影子"，标记是否可访问；越界会踩到红区、释放后使用会命中隔离区，从而被检测。

## Valgrind 快速上手

``` bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./main
valgrind --tool=helgrind ./main        # 线程问题
valgrind --tool=massif ./main          # 堆内存剖析
```

## 选择建议

  - 日常开发与 CI：**ASan + UBSan** 常开，速度可接受。
  - 无法重编译或第三方二进制：**Valgrind**。
  - 多线程：**TSan**（不能与 ASan 同用）。
  - 崩溃分析配合 [gdb](0243_Tools_gdb.md)、[AddressSanitizer
    崩溃分析](0689_Linux_Debug_ASan.md)。
  - 生产环境不要启用 sanitizer，可用 `GWP-ASan` 采样检测。

## 注意

  - ASan 与 `ulimit -v` 限制不兼容（需要大量虚拟地址空间）。
  - 不同 sanitizer 一般不能同时启用（ASan+UBSan 可以）。
  - 内存泄漏分析流程见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md)。

## Reference

  - [AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer)
  - [Valgrind 手册](https://valgrind.org/docs/manual/manual.html)
