-----

| Title     | Tools Trace ltrace                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:00Z`                               |
| Updated @ | `2026-11-29T17:35:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/344) |

-----

# ltrace

`ltrace` 追踪程序对**动态库函数**的调用（如
`malloc`、`strcpy`、`printf`、`fopen`），并可同时追踪系统调用。[strace](0343_Tools_Trace_strace.md)
看到的是进程与**内核**的交互，`ltrace`
看到的是进程与**共享库**的交互——适合没有源码、想知道"程序调了哪些库函数、参数是什么、返回什么"的场合。

## 与 strace 的区别

``` mermaid
flowchart LR
    A["应用代码"] -->|"库函数调用 malloc printf strcmp"| B["动态库 libc libssl ..."]
    B -->|"系统调用 write read"| C["内核"]
    L["ltrace 追踪这一层"] -.-> B
    S["strace 追踪这一层"] -.-> C
```

图中：

  - 应用调用库函数（如 `printf`），库函数内部再发起系统调用（如 `write`）。`ltrace`
    观察的是应用与库的边界，`strace` 观察的是库与内核的边界。
  - 同一个"打印一行"，在 ltrace 里是 `printf("hello\n")`，在 strace 里是 `write(1,
    "hello\n", 6)`；前者**语义更接近源码**，后者更接近系统行为。
  - 关键结论：想知道程序**逻辑上做了什么**（字符串比较、内存分配、加解密调用）用 ltrace；想知道**与系统交互**用
    strace。

## 基本用法

``` bash
sudo apt install ltrace
ltrace ./myprog                          # 追踪库函数调用
ltrace -o out.txt ./myprog               # 输出到文件
sudo ltrace -p 1234                      # 附加到进程
ltrace -f ./myprog                       # 跟踪子进程
ltrace -S ./myprog                       # 同时显示系统调用（相当于 ltrace + strace）
ltrace -c ./myprog                       # 统计汇总
ltrace -tt -T ./myprog                   # 时间戳与每次调用耗时
ltrace -s 100 ./myprog                   # 字符串显示长度
ltrace -e malloc+free ./myprog           # 只追踪指定函数
ltrace -e 'strcmp+strncmp' ./myprog      # 多个函数
ltrace -e '@libssl.so*' ./myprog         # 只追踪某个库的函数
ltrace -n 2 ./myprog                     # 缩进显示嵌套调用
```

## 读懂输出

``` text
__libc_start_main(0x401136, 1, 0x7ffe..., ...) = 0
strlen("hello")                                  = 5
malloc(6)                                        = 0x1e8a2a0
strcpy(0x1e8a2a0, "hello")                       = 0x1e8a2a0
strcmp("hello", "secret")                        = -1
puts("Access denied")                            = 14
free(0x1e8a2a0)                                  = <void>
+++ exited (status 1) +++
```

格式：`函数名(参数...) = 返回值`。常用来观察：

| 场景     | 观察点                                                                   |
| ------ | --------------------------------------------------------------------- |
| 密码校验程序 | `strcmp("input","expected")`，从参数能直接看到比较的内容（常用于 CTF/逆向学习）              |
| 内存问题   | `malloc` 与 `free` 是否成对；`free` 被调用多次同一地址（重复释放）                         |
| 字符串操作  | `strcpy`/`sprintf` 的目标缓冲区与长度，发现潜在溢出                                   |
| 加解密库   | `EVP_*`、`SSL_*` 的参数与顺序，了解使用的算法                                        |
| 配置读取   | `getenv("XXX")` 查看程序读取了哪些环境变量，见 [环境变量与 PATH](0202_Tools_Shell_Env.md) |
| 数据库客户端 | `mysql_query`、`PQexec` 的 SQL 字符串                                      |

## 统计汇总

``` bash
ltrace -c ./myprog
```

``` text
% time     seconds  usecs/call     calls      function
 45.10    0.120000          12     10000      malloc
 30.20    0.080000           8     10000      free
 10.00    0.026000           2     13000      strlen
```

次数过多的库调用（如循环里反复 `strlen`、`malloc`/`free`）是优化点；与 [perf record 与
report](0338_Tools_Perf_perfrecord.md) 的采样结果对照更可靠。

## 局限

| 局限              | 说明                                                                                        |
| --------------- | ----------------------------------------------------------------------------------------- |
| 只能追踪**动态链接**库函数 | 静态链接的程序、程序自己的函数、内联调用都追踪不到                                                                 |
| 需要知道函数原型        | 对于未知的函数，参数显示为原始整数/指针；可通过配置文件 `/etc/ltrace.conf` 添加原型                                      |
| 现代程序支持有限        | 对 PIE、Go/Rust 程序、使用 `dlopen`/PLT 之外绑定（`-z now`/`BIND_NOW`）的情况，效果不稳定；Go/Rust 通常不通过 libc 调用 |
| 开销大             | 与 strace 一样基于 ptrace + 断点，会严重拖慢程序                                                         |
| 多线程支持较弱         | `-f` 对线程的支持不如 strace，可能有遗漏                                                                |
| 维护活跃度低          | 新系统上有时无法正常工作                                                                              |

因此在较新的环境里，更推荐用 **eBPF uprobe** 追踪库函数，开销低且不改变程序：

``` bash
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:malloc { @[comm] = count(); }'
sudo bpftrace -e 'uprobe:/lib/x86_64-linux-gnu/libc.so.6:strcmp { printf("%s vs %s\n", str(arg0), str(arg1)); }'
sudo ltrace-like: trace-bpfcc 'r:c:malloc "%d", retval'            # BCC 的 trace 工具
```

见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)、[eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)、[BCC
工具集](0348_Tools_Trace_BCC.md)。

## 查看依赖的库

在使用 ltrace 之前，先确认程序用了哪些动态库：

``` bash
ldd ./myprog                    # 见 ldd 文章
readelf -d ./myprog | grep NEEDED
nm -D ./myprog | head           # 导入/导出的动态符号
objdump -T /lib/x86_64-linux-gnu/libc.so.6 | grep -w malloc
```

用法见 [ldd](0124_Tools_ldd.md)。

## 与 gdb 的配合

``` bash
ltrace ./myprog 2>&1 | head -50           # 先用 ltrace 粗看
gdb ./myprog                              # 在可疑库函数设断点：break strcmp，见 gdb 文章
```

## 常见问题

1.  **没有输出或只有很少输出**：程序静态链接、或使用了 `BIND_NOW`/特殊加载方式；尝试 `ltrace -S` 或改用
    strace、eBPF。
2.  **`Couldn't find .dynsym or .dynstr in
    "/proc/PID/exe"`**：目标不是动态链接可执行文件（可能是静态或
    stripped 特殊文件）。
3.  **参数显示为十六进制**：缺少函数原型；用 `-F`/配置文件或直接读 man 手册，见
    [帮助系统](0201_Tools_Shell_Help.md)。
4.  **程序崩溃**：ltrace 对复杂程序可能不稳定；缩小范围 `-e`，或使用 eBPF。
5.  **想追踪 Python/Java 的函数**：使用语言自身的 profiler/trace 工具，ltrace
    看到的是解释器内部的库调用。

## 相关文章

  - [strace](0343_Tools_Trace_strace.md)
  - [ldd](0124_Tools_ldd.md)
  - [gdb](0243_Tools_gdb.md)
  - [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)
