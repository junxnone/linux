-----

| Title     | Linux Kernel Trace eBPF                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:34Z`                               |
| Updated @ | `2026-11-30T02:49:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/421) |

-----

# eBPF 原理

[eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md) 介绍了怎么用。本文讲 **eBPF
的内部机制**：它为什么能**安全地在内核里运行用户提供的代码**——**字节码指令集 + 验证器 + JIT 编译 +
maps + helper 函数 + 程序类型/挂载点**。理解这些，才能明白 eBPF 的能力边界、限制，以及"程序为什么被验证器拒绝"。

## 整体流程

``` mermaid
flowchart TD
    A["用户用 C 或 Rust 或 bpftrace 编写程序"] --> B["clang LLVM 编译为 eBPF 字节码 ELF 对象 .o 含 BTF"]
    B --> C["用户态加载器 libbpf bpftool：bpf 系统调用 BPF_PROG_LOAD"]
    C --> D["内核验证器 verifier：静态分析 证明安全"]
    D -->|"拒绝"| X["返回错误 与 验证日志"]
    D -->|"通过"| E["JIT 编译为本机机器码"]
    E --> F["挂载到钩子：kprobe tracepoint XDP tc cgroup LSM perf 事件 ..."]
    F --> G["事件触发时在内核里执行 通过 maps 与用户态交换数据"]
```

图中：

  - 程序先被编译成**平台无关的 eBPF 字节码**，通过 `bpf()`
    系统调用加载进内核；内核**先验证**（证明它不会崩溃内核、不会死循环、不会越界访问），**再
    JIT**成原生机器码（所以接近原生速度）。
  - 验证通过的程序被**挂载**到某个事件点，事件发生时运行；程序用 **map** 保存状态、与用户态通信，用 **helper
    函数**调用内核提供的受控能力。
  - 关键结论：eBPF 的安全性来自\*\*"先证明、后执行"\*\*，而不是运行时沙箱检查。

## 指令集与寄存器

eBPF 是一个**64 位 RISC 虚拟机**：

| 要素   | 说明                                                                                                                                      |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 寄存器  | 11 个 64 位寄存器 `r0–r10`：`r0` 返回值；`r1–r5` 调用函数的参数（调用后被破坏）；`r6–r9` 被调用者保存；`r10` **只读栈帧指针**                                                  |
| 栈    | **512 字节**固定大小，通过 `r10` 访问                                                                                                              |
| 指令   | 固定 64 位（含立即数的宽指令 128 位）：ALU（`add`、`mov`、移位、位运算）、加载/存储（`ldx`/`stx`/`st`、原子操作）、跳转（条件/无条件，**只能向前或有界向后**）、`call`（调用 helper 或 BPF 函数）、`exit` |
| 内存访问 | 只能访问：栈、**上下文 ctx**（如 `struct xdp_md`、`pt_regs`）、**map 值**、经 helper 读取的内核内存（`bpf_probe_read_*`）或带类型的 BTF 指针                              |
| 无状态  | 程序**没有全局可变状态**（除 map 外），每次触发都是全新的栈                                                                                                      |

``` bash
sudo bpftool prog list                          # 已加载的程序：id 类型 名称 tag 加载时间 使用的 map
sudo bpftool prog dump xlated id 12             # 查看（验证后）的 eBPF 字节码
sudo bpftool prog dump jited id 12              # 查看 JIT 后的机器码
```

## 验证器（verifier）

验证器是 eBPF 安全的核心，对程序做**静态分析**，探索**所有可能的执行路径**，证明：

``` mermaid
flowchart TD
    V["验证器检查"] --> A["控制流：程序必须终止 无不可达指令 向后跳转需有界 总复杂度 不超过 100 万条指令步数"]
    V --> B["寄存器与类型：使用前必须初始化 跟踪每个寄存器的类型与取值范围 标量 指针 map 值 栈 上下文"]
    V --> C["内存安全：所有读写必须在已知边界内 指针运算受限 禁止读取未初始化的栈 map 值访问前必须判空"]
    V --> D["调用约定与 helper：只能调用该程序类型允许的 helper 参数类型必须匹配"]
    V --> E["资源与权限：特权检查 引用计数资源如 ringbuf 保留的内存必须被释放 锁必须成对"]
```

图中：

  - 验证器对每条路径**逐指令模拟**，为每个寄存器维护**类型与值范围（range）**：例如访问数组 `buf[i]` 前必须有 `if
    (i < N)` 的检查，验证器据此推出 `i` 的范围，才允许访问。
  - **有界循环**自 5.3 起支持（验证器可证明迭代次数有限）；`bpf_loop()`
    helper（5.17+）提供大迭代数的受限循环；否则要用 `#pragma
    unroll` 展开。
  - **复杂度上限**：已分析指令数 100 万（特权）/ 4096 条指令（旧版/非特权）、分支状态数限制；程序过于复杂会被拒绝（"BPF
    program is too large"、"processed 1000001 insns"）。
  - 若失败，加载接口返回**验证日志**，指出被拒绝的指令与原因（如 `R1 invalid mem access
    'scalar'`、`invalid access to map value`），是调试 eBPF 程序最重要的信息：

<!-- end list -->

``` bash
sudo bpftool prog load prog.o /sys/fs/bpf/prog 2>&1 | tail -20     # 失败时显示验证日志
# libbpf 中设置 log_level=2 可得到每条指令后的寄存器状态
```

## JIT 与解释器

``` bash
sysctl net.core.bpf_jit_enable              # 1 = 启用 JIT（几乎所有架构默认），0 = 解释器（慢，用于调试）
sysctl net.core.bpf_jit_harden              # 2 = 常量致盲，防 JIT 喷射，见 内核加固
```

JIT 把 eBPF 指令几乎一对一翻译成 x86-64/ARM64 等原生指令，同时插入必要的边界/保护（如对
`bpf_probe_read` 的异常表）；运行时开销通常只有几纳秒到几十纳秒。

## maps：状态与通信

**map** 是内核中的键值存储，**程序间、程序与用户态**共享数据的唯一方式（程序本身无状态）：

| map 类型                                                                     | 用途                                                                                                  |
| -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `BPF_MAP_TYPE_HASH` / `LRU_HASH`                                           | 通用哈希表（LRU 自动淘汰）                                                                                     |
| `ARRAY` / `PERCPU_ARRAY` / `PERCPU_HASH`                                   | 数组；**每 CPU** 一份值（无锁更新，聚合时求和），计数器首选                                                                  |
| `RINGBUF`（5.8+）/ `PERF_EVENT_ARRAY`                                        | 内核 → 用户态**事件流**；ringbuf 多生产者、有序、内存高效，推荐，对应 [perf events](0420_Linux_Kernel_Trace_PerfEvents.md) 的输出 |
| `STACK_TRACE`                                                              | 存放调用栈，供 `bpf_get_stackid`，生成火焰图，见 [火焰图](0340_Tools_Perf_FlameGraph.md)                              |
| `LPM_TRIE`                                                                 | 最长前缀匹配（路由、防火墙 IP 段）                                                                                 |
| `PROG_ARRAY`                                                               | 存放程序，用于**尾调用（tail call）**，把一个大程序拆成多个                                                                |
| `SOCKMAP`/`DEVMAP`/`CPUMAP`/`XSKMAP`                                       | 套接字/设备/CPU/AF\_XDP 重定向                                                                              |
| `BLOOM_FILTER`、`QUEUE`/`STACK`、`TASK_STORAGE`/`INODE_STORAGE`/`SK_STORAGE` | 其他：布隆过滤器、队列、对象本地存储                                                                                  |

``` bash
sudo bpftool map list
sudo bpftool map dump id 5                    # 查看 map 内容
sudo bpftool map pin id 5 /sys/fs/bpf/m       # 固定到 bpffs，进程退出后仍存在
ls /sys/fs/bpf/                               # bpffs：持久化 map/程序/link
```

用户态通过 `bpf(BPF_MAP_LOOKUP_ELEM/UPDATE_ELEM/...)` 读写 map，bpftrace 的
`@map` 就是它，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)。

## helper 函数与 kfunc

程序不能随意调用内核函数，只能调用**经过白名单的 helper**（`bpf_` 前缀）与 **kfunc**（5.13+，BTF
标注的内核函数）：

| 常用 helper                                                                | 作用                                                                     |
| ------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| `bpf_map_lookup_elem/update_elem/delete_elem`                            | 操作 map                                                                 |
| `bpf_ktime_get_ns`                                                       | 单调时间（纳秒）                                                               |
| `bpf_get_current_pid_tgid`、`bpf_get_current_comm`、`bpf_get_current_task` | 当前任务信息                                                                 |
| `bpf_probe_read_kernel/user(_str)`                                       | **安全**地读取内核/用户内存（缺页不崩溃）                                                |
| `bpf_get_stackid`、`bpf_get_stack`                                        | 取调用栈                                                                   |
| `bpf_perf_event_output`、`bpf_ringbuf_output/reserve/submit`              | 向用户态输出事件                                                               |
| `bpf_trace_printk` / `bpf_printk`                                        | 调试输出到 `trace_pipe`（见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)） |
| `bpf_redirect`、`bpf_skb_*`、`bpf_xdp_*`                                   | 网络包处理                                                                  |
| `bpf_send_signal`、`bpf_override_return`（需配置）                             | 影响被观测任务                                                                |

每种**程序类型**只允许其适用的 helper 集合，由验证器检查。

## 程序类型与挂载点

| 类型                                                         | 挂载点                               | 典型应用                                                                |
| ---------------------------------------------------------- | --------------------------------- | ------------------------------------------------------------------- |
| `kprobe`/`kretprobe`/`uprobe`                              | 任意内核/用户函数入口/返回                    | 动态追踪，见 [uprobe 与 kprobe](0346_Tools_Trace_Probe.md)                 |
| `tracepoint`/`raw_tracepoint`/`tp_btf`                     | 静态跟踪点                             | 稳定追踪，见 [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)          |
| `fentry`/`fexit`/`fmod_ret`（`BPF_PROG_TYPE_TRACING`）       | 函数入口/出口（**BPF 蹦床**，基于 ftrace，开销低） | 高性能追踪，见 [ftrace 原理](0419_Linux_Kernel_Trace_ftrace.md)              |
| `perf_event`                                               | perf 事件溢出时                        | 采样剖析（`profile`）                                                     |
| `XDP`                                                      | 驱动收包最早处                           | DDoS 防护、负载均衡，见 [网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md)      |
| `sched_cls`/`sched_act`（tc）                                | 流量控制入口/出口                         | 容器网络、限速（Cilium）                                                     |
| `socket_filter`/`sk_skb`/`sk_msg`/`sockops`                | 套接字                               | 包过滤、套接字重定向                                                          |
| `cgroup_skb`/`cgroup_sock`/`cgroup_sysctl`/`cgroup_device` | cgroup 内的网络/设备访问                  | 按 cgroup 的策略，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md) |
| `LSM`                                                      | LSM 钩子                            | 自定义安全策略，见 [LSM](0415_Linux_Kernel_Security_LSM.md)                  |
| `struct_ops`                                               | 实现内核操作表                           | 自定义 TCP 拥塞控制、`sched_ext`（可编程调度器）                                    |
| `syscall`                                                  | 用户态 `BPF_PROG_RUN` 调用             | 加载器/测试                                                              |

## BTF 与 CO-RE：可移植性

内核结构体布局在**不同版本、配置**间会变化，直接硬编码偏移的程序无法移植。方案：

  - **BTF**（BPF Type Format）：内核自带的**类型信息**（`/sys/kernel/btf/vmlinux`，需
    `CONFIG_DEBUG_INFO_BTF`），描述所有内核类型与字段偏移。
  - **CO-RE**（Compile Once – Run Everywhere）：编译时记录"我要访问
    `task_struct->comm`"，**加载时由 libbpf 根据目标内核的 BTF
    重定位字段偏移**，所以同一个二进制能在不同内核运行，无需在目标机装编译器与内核头文件（对比
    BCC 的运行时编译，见 [BCC 工具集](0348_Tools_Trace_BCC.md)）。

<!-- end list -->

``` bash
ls -l /sys/kernel/btf/vmlinux
bpftool btf dump file /sys/kernel/btf/vmlinux format c | head -50     # 导出 vmlinux.h
bpftool gen skeleton prog.bpf.o > prog.skel.h                          # 生成加载骨架
```

## 加载与生命周期

``` bash
# libbpf 风格流程（概念）：
#   1. clang -O2 -g -target bpf -c prog.bpf.c -o prog.bpf.o
#   2. bpftool gen skeleton prog.bpf.o > prog.skel.h
#   3. 用户态程序：prog_bpf__open_and_load(); prog_bpf__attach(); 读取 map/ringbuf
sudo bpftool link list                         # 程序与挂载点的关联（bpf_link）
sudo bpftool net list                          # 挂载在网络设备上的程序（XDP/tc）
sudo bpftool cgroup tree                       # 挂载在 cgroup 上的程序
```

  - 程序/map/link 被**引用计数**：持有 fd 的进程退出则自动卸载（除非 **pin** 到
    bpffs）；`bpf_link` 提供更清晰的所有权与自动清理。
  - **尾调用**最多 33 层；**BPF-to-BPF 调用**支持函数拆分；**kfunc/动态指针/kptr**等新特性持续演进。

## 权限与安全

| 项目                                 | 说明                                                                                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 权限                                 | 加载需要 `CAP_BPF`（+ `CAP_PERFMON` 追踪、`CAP_NET_ADMIN` 网络），旧内核需 `CAP_SYS_ADMIN`，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md) |
| `kernel.unprivileged_bpf_disabled` | 1/2 = 禁止非特权用户加载（推荐），见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)、[内核加固](0417_Linux_Kernel_Security_Hardening.md)                           |
| 攻击面                                | 验证器本身的 bug 是提权漏洞的常见来源；`bpf_jit_harden`、限制非特权使用是主要缓解                                                                                      |
| seccomp                            | 容器默认禁止 `bpf` 系统调用，见 [seccomp](0366_Linux_Kernel_seccomp.md)                                                                              |

## 限制与取舍

| 限制          | 原因                                                       |
| ----------- | -------------------------------------------------------- |
| 栈 512 B     | 小栈以便安全与快速；大数据放 map（`PERCPU_ARRAY` 当临时缓冲）                 |
| 不能任意循环/递归   | 保证终止                                                     |
| 不能睡眠（多数类型）  | 在原子/中断上下文运行（可睡眠的 `bpf_prog_sleepable` 类型有限，如 LSM、uprobe） |
| 只能用 helper  | 受控接口，不能随意改内核                                             |
| 指令数上限       | 复杂逻辑拆分（尾调用/子程序）                                          |
| 对内核内存只读（多数） | 防破坏；修改需专门 helper/类型                                      |

## 调试

``` bash
sudo cat /sys/kernel/tracing/trace_pipe                         # bpf_printk 输出
sudo bpftool prog tracelog
sudo bpftool prog profile id 12 duration 5 cycles instructions   # 统计程序自身开销
sudo bpftool prog show id 12 --pretty | grep -E 'run_time_ns|run_cnt'    # 需 sysctl kernel.bpf_stats_enabled=1
sudo sysctl -w kernel.bpf_stats_enabled=1
```

## 常见问题

1.  **`R1 invalid mem access 'scalar'`**：用了未经验证的整数当指针；用 `bpf_probe_read`
    或带 BTF 类型的指针。
2.  **`invalid access to map value`**：没有边界检查或检查被编译器优化掉，用
    `volatile`/掩码（`& (N-1)`）。
3.  **`BPF program is too large`/`complexity limit`**：拆分、尾调用、减少循环展开、使用
    `bpf_loop`。
4.  **在新内核上能跑、旧内核上失败**：helper/kfunc/map 类型版本相关，用 `bpftool feature probe`
    探测。
5.  **想入门**：先用 BCC/bpftrace（见 [BCC 工具集](0348_Tools_Trace_BCC.md)、[eBPF 与
    bpftrace](0347_Tools_Trace_bpftrace.md)），需要发布二进制时再用 libbpf CO-RE。

## 相关文章

  - [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)
  - [BCC 工具集](0348_Tools_Trace_BCC.md)
  - [tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)
  - [perf events](0420_Linux_Kernel_Trace_PerfEvents.md)
