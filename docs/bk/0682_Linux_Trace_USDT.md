-----

| Title     | Linux Trace USDT                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:03Z`                               |
| Updated @ | `2026-12-06T03:32:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/682) |

-----

# USDT 探针

**USDT（User Statically-Defined Tracing）**
是程序在源码中**预埋的静态追踪点**：未启用时几乎零开销（一条
`nop`），启用后可被 `bpftrace`、`perf`、SystemTap、LTTng
等动态附加，读取**有语义的参数**。MySQL、PostgreSQL、Python、Node.js、JVM、glibc
都内置了 USDT 点。

## 原理

``` mermaid
flowchart LR
    A["源码 DTRACE_PROBE 宏 或 sdt.h"] --> B["编译 生成 nop 指令 与 .note.stapsdt 节"]
    B --> C["探针元数据 地址 参数描述"]
    C --> D["工具 uprobe 把 nop 替换为 断点 触发时读参数"]
```

图中：编译器在探针位置插入 `nop`，并在 ELF 的 `.note.stapsdt` 节记录参数位置；附加时内核用 uprobe
临时替换，所以**未使用时无成本**。

## 查看与使用

``` bash
sudo apt install systemtap-sdt-dev bpftrace linux-tools-common
readelf -n /usr/sbin/mysqld | grep -A3 stapsdt          # 列出探针
sudo bpftrace -l 'usdt:/usr/sbin/mysqld:*'
sudo perf list | grep sdt
sudo perf probe sdt_libc:setjmp
# bpftrace：MySQL 查询
sudo bpftrace -e 'usdt:/usr/sbin/mysqld:mysql:query__start { printf("%s\n", str(arg0)); }'
# Python（--enable-dtrace 编译）
sudo bpftrace -e 'usdt:/usr/bin/python3:python:function__entry { printf("%s:%s\n", str(arg0), str(arg1)); }'
# BCC：tplist、trace
tplist -l /usr/lib/x86_64-linux-gnu/libc.so.6
trace -p <PID> 'u:c:malloc "size=%d", arg1'
```

## 在自己的程序里加探针

``` c
#include <sys/sdt.h>
void handle(int fd, int len) {
    DTRACE_PROBE2(myapp, request_start, fd, len);        // provider, name, 参数
    /* ... */
    DTRACE_PROBE1(myapp, request_done, fd);
}
```

``` bash
gcc -O2 app.c -o app
readelf -n app | grep -A2 myapp
sudo bpftrace -e 'usdt:./app:myapp:request_start { @sz = hist(arg1); }'
```

## 与其他探针对比

| 类型                | 稳定性                                                 | 开销    |
| ----------------- | --------------------------------------------------- | ----- |
| **USDT**          | **稳定**（作者维护的 ABI）                                   | 未用≈0  |
| uprobe            | 绑定函数名/地址，**版本变化就失效**                                | 触发时较高 |
| kprobe/tracepoint | 内核探针，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md) |       |

## 使用场景

  - 数据库慢查询、锁等待、事务提交延迟（不用改配置重启）。
  - 语言运行时：GC 开始/结束、函数进入/退出。
  - 网络库、TLS 握手耗时。
  - 结合 [bpftrace 剖析实战](0679_Linux_Perf_bpftraceCases.md) 做延迟直方图。

## 注意

  - 发行版二进制是否启用 USDT（需编译时 `--enable-dtrace` 或 `-DENABLE_DTRACE`）。
  - 参数类型要看探针文档（`readelf -n` 中的参数描述）。
  - 容器内进程需要在宿主指定二进制路径或使用 `-p PID`。

## Reference

  - [Brendan Gregg:
    USDT](https://www.brendangregg.com/blog/2015-07-03/hacking-linux-usdt-ftrace.html)
