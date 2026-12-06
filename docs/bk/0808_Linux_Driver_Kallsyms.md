-----

| Title     | Linux Driver Kallsyms                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:35Z`                               |
| Updated @ | `2026-12-06T04:08:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/808) |

-----

# 内核符号 kallsyms

**kallsyms** 把内核（及模块）中所有函数、变量的**符号名与地址**编进内核镜像，使 oops 调用栈能打印函数名、kprobe
能按名字探测、`perf` 能符号化。它是调试、追踪的基础。

## 查看

``` bash
sudo head /proc/kallsyms                          # 地址 类型 符号名 [模块]
sudo grep ' do_sys_openat2$' /proc/kallsyms
sudo grep -E ' (T|t) ' /proc/kallsyms | wc -l
cat /proc/sys/kernel/kptr_restrict                # 非 0 时对非特权用户隐藏地址（显示 0），见 [KASLR 与 CFI](0772_Linux_Kernel_KASLRCFI.md)
nm -n /boot/System.map-$(uname -r) | head         # System.map 是编译时生成的静态符号表（不含模块，不随 KASLR 偏移）
sudo cat /sys/kernel/tracing/available_filter_functions | head       # ftrace 可追踪函数
```

符号类型（同 `nm`）：`T/t` 代码（全局/局部）、`D/d` 数据、`B/b` bss、`R/r` 只读数据、`U` 未定义。

## 实现

``` mermaid
flowchart LR
    A["链接内核 vmlinux 第一遍"] --> B["scripts/kallsyms 读取符号表 压缩符号名"]
    B --> C["生成 kallsyms.S 包含 地址偏移表 压缩名字表 token 表"]
    C --> D["再次链接 把表放入内核镜像"]
    D --> E["运行时 kallsyms_lookup 二分查找 地址 到 符号 名字解压"]
```

图中：编译时由 `scripts/kallsyms` 扫描符号，用**前缀/令牌压缩**存储名字，嵌入内核；运行时
`kallsyms_lookup`（地址→名字）和
`kallsyms_lookup_name`（名字→地址）查询，**模块符号**则由模块加载器额外维护。

## 内核 API

``` c
#include <linux/kallsyms.h>
char buf[KSYM_SYMBOL_LEN];
sprint_symbol(buf, addr);                        // "do_sys_openat2+0x10/0x180"
pr_info("%pS\n", (void *)addr);                  // 常用：%pS 打印 符号+偏移；%pB 用于回溯栈
pr_info("%ps\n", fn);                            // 仅符号名
unsigned long a = kallsyms_lookup_name("some_func");   // ★ 5.7 起不再导出给模块（防滥用）
```

`%pS`/`%pB`、`dump_stack()`、`WARN()` 都依赖 kallsyms。想拿到未导出符号的地址，现在通常用
**kprobe 注册后取 `kp.addr`**
技巧（常被非正规用法）；正规做法是推动**导出符号**（`EXPORT_SYMBOL_GPL`），见
[模块依赖与导出符号](0427_Driver_Module_Symbol.md)。

## 与 EXPORT\_SYMBOL 的区别

| 项目   | kallsyms                  | EXPORT\_SYMBOL                                                             |
| ---- | ------------------------- | -------------------------------------------------------------------------- |
| 含义   | **所有**符号的名称地址表（调试/追踪用）    | 允许**模块链接/使用**的符号                                                           |
| 范围   | 包含静态（`static`）函数          | 仅被显式导出的                                                                    |
| 链接作用 | 无（模块不能因在 kallsyms 里而直接链接） | 有（模块加载时按 `__ksymtab` 解析）                                                   |
| 查看   | `/proc/kallsyms`          | `/proc/kallsyms` 中 `__ksymtab_xxx`；`modinfo`/`modprobe --dump-modversions` |

## 配置与开销

``` bash
grep -E 'CONFIG_KALLSYMS(_ALL|_BASE_RELATIVE)?' /boot/config-$(uname -r)
```

| 选项                              | 说明                                        |
| ------------------------------- | ----------------------------------------- |
| `CONFIG_KALLSYMS`               | 启用（多数发行版默认开）                              |
| `CONFIG_KALLSYMS_ALL`           | 包含数据符号（不仅函数）                              |
| `CONFIG_KALLSYMS_BASE_RELATIVE` | 地址存相对偏移，缩小体积，且支持 KASLR                    |
| 体积                              | 约占内核镜像 1–2MB；**嵌入式**为极致精简可关闭（但 oops 只有地址） |

关闭后 oops 无符号，需用 `System.map` + `addr2line`/`faddr2line` 离线解码，见 [内核 oops
速读](0690_Linux_Debug_OopsRead.md)。

## 应用

| 工具            | 用法                                                                                                                            |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| kprobe/uprobe | `perf probe -a do_sys_openat2`、`echo 'p:myp do_sys_openat2' > kprobe_events`，见 [kprobe 实现原理](0779_Linux_Kernel_KprobeImpl.md) |
| ftrace        | `set_ftrace_filter` 按函数名，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)                                                   |
| perf/火焰图      | 把采样 IP 转函数名，见 [perf 采样原理](0781_Linux_Kernel_PerfSampling.md)                                                                  |
| bpftrace/BCC  | `kprobe:do_sys_openat2`                                                                                                       |
| oops/panic    | 栈中函数名，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md)                                                                          |
| crash/gdb     | 符号来自 vmlinux，见 crash 工具实战                                                                                                     |

## 注意

  - **安全**：地址泄露帮助漏洞利用，所以 `kptr_restrict`、`%p` 哈希、KASLR；`/proc/kallsyms`
    对普通用户显示全 0。
  - 模块符号的后缀 `[module]`；加载/卸载后随之增删。
  - 内核导出的**稳定接口**是 UAPI，不要依赖 kallsyms 里的内部符号名（会随版本变化），见 [内核 API
    稳定性与兼容](0802_Driver_Dev_APIStability.md)。

## Reference

  - `man 5 proc` 的 kallsyms 一节
  - [内核文档
    printk-formats](https://docs.kernel.org/core-api/printk-formats.html)
