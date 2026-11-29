-----

| Title     | Tools Trace BCC                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:21Z`                               |
| Updated @ | `2026-11-29T17:35:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/348) |

-----

# BCC 工具集

BCC（BPF Compiler Collection）是基于 eBPF
的**现成性能分析工具集**，包含上百个开箱即用的命令（`execsnoop`、`opensnoop`、`biolatency`、`tcpconnect`、`runqlat`……），覆盖
CPU、内存、磁盘、网络、文件系统、进程等各个方面。你不需要写 eBPF
代码，直接运行命令就能得到**低开销的内核级观测结果**。可视为"eBPF
时代的性能工具箱"。自定义脚本见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)，原理见
[eBPF 原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 安装

``` bash
# Ubuntu / Debian
sudo apt install bpfcc-tools linux-headers-$(uname -r)       # 工具名带 -bpfcc 后缀
# 工具位置
ls /usr/sbin/*-bpfcc | head                                    # 例如 execsnoop-bpfcc
# RedHat 系：sudo dnf install bcc-tools   （工具位于 /usr/share/bcc/tools/）
# 新一代 libbpf 版本：sudo apt install libbpf-tools          # 无需编译依赖，启动快、占用小（工具名如 execsnoop）
```

需要 root、较新的内核（4.x–5.x 以上，BTF 更佳）。多数命令用法：`sudo <tool>-bpfcc [选项] [间隔]
[次数]`。

## 工具全景

``` mermaid
flowchart TD
    A["BCC 工具"] --> B["CPU 调度：runqlat runqlen cpudist offcputime profile"]
    A --> C["内存：memleak cachestat oomkill slabratetop"]
    A --> D["存储与文件系统：biolatency biosnoop biotop ext4slower opensnoop filetop"]
    A --> E["网络：tcpconnect tcpaccept tcpretrans tcplife tcptop"]
    A --> F["进程与系统：execsnoop exitsnoop killsnoop syscount"]
    A --> G["通用：trace argdist funccount funclatency"]
```

图中：

  - 工具按子系统分类，覆盖了 [USE 方法](0300_Linux_Perf_USE.md)
    中各类资源的观测需求，每类都有"计数/延迟分布/追踪每个事件"的工具。
  - 一般思路：**先用 `*top`/统计类工具定位方向，再用 `*snoop` 追踪具体事件**。

## 常用工具详解

### 进程与系统调用

``` bash
sudo execsnoop-bpfcc                 # 实时显示新创建的进程（exec）：谁启动了什么命令、参数、返回码
sudo exitsnoop-bpfcc                 # 进程退出及原因（含被信号杀死）
sudo killsnoop-bpfcc                 # 谁向谁发了信号，见 信号详解
sudo syscount-bpfcc -P               # 按进程统计系统调用；-L 显示延迟
sudo opensnoop-bpfcc                 # 实时显示 open 的文件及结果（进程、PID、fd、路径、错误）
sudo opensnoop-bpfcc -n nginx -x     # 只看某进程；-x 仅显示失败的
```

`execsnoop` 对排查"**谁在不断启动短命进程**"（`top` 抓不到）特别有用，例如被
cron/脚本频繁调用；`opensnoop -x` 类似
[strace](0343_Tools_Trace_strace.md) 的 `ENOENT` 排查，但全系统且开销低。

### CPU 与调度

``` bash
sudo runqlat-bpfcc 1 5               # 运行队列延迟直方图（任务等 CPU 的时间），见 运行队列与调度延迟
sudo runqlen-bpfcc 1 5               # 运行队列长度
sudo cpudist-bpfcc 1 5               # 任务每次在 CPU 上运行时长的分布
sudo offcputime-bpfcc -p 1234 10     # 阻塞（off-CPU）时间及调用栈，见 off-CPU 分析
sudo profile-bpfcc -F 99 -adf 30 > out.stacks     # CPU 采样 30 秒，折叠栈，用于火焰图，见 火焰图
sudo cpudist-bpfcc -O 1 5            # off-CPU 时长分布
```

### 磁盘与文件系统

``` bash
sudo biolatency-bpfcc -D 1 5         # 块 I/O 延迟直方图（-D 按磁盘），比 iostat 的平均 await 更细
sudo biosnoop-bpfcc                  # 每个块 I/O：进程、设备、扇区、大小、延迟
sudo biotop-bpfcc                    # 按进程的磁盘 I/O 排行（类似 iotop）
sudo bitesize-bpfcc                  # I/O 大小分布
sudo ext4slower-bpfcc 10             # 慢于 10 ms 的 ext4 操作（read/write/open/fsync）
sudo filetop-bpfcc                   # 按文件的读写排行
sudo fileslower-bpfcc 5              # 慢于 5 ms 的文件读写
sudo cachestat-bpfcc 1               # 页缓存命中率统计，见 文件系统缓存
```

对应 [iostat
详解](0323_Tools_OS_iostat_Detail.md)、[iotop](0324_Tools_OS_iotop.md)、[blktrace](0325_Tools_Perf_blktrace.md)
所见的现象，BCC 给出更直观的**延迟分布**和**进程归属**。

### 内存

``` bash
sudo memleak-bpfcc -p 1234 --top 10 30      # 未释放的分配及调用栈，见 内存泄漏排查
sudo oomkill-bpfcc                           # OOM Killer 杀进程时的现场，见 OOM 分析
sudo slabratetop-bpfcc                       # 内核 slab 分配速率，见 slabtop 与 smem
sudo cachestat-bpfcc 1 5
sudo drsnoop-bpfcc                           # 直接内存回收的延迟
```

### 网络

``` bash
sudo tcpconnect-bpfcc                  # 主动发起的 TCP 连接（谁连了哪里）
sudo tcpaccept-bpfcc                   # 被动接受的连接
sudo tcplife-bpfcc                     # 每个 TCP 会话的生命周期、字节数、持续时间
sudo tcpretrans-bpfcc                  # TCP 重传事件，带地址与状态，见 丢包与重传分析
sudo tcptop-bpfcc                      # 按连接的吞吐排行
sudo tcpdrop-bpfcc                     # 内核丢弃的 TCP 包及栈
sudo gethostlatency-bpfcc              # DNS 解析延迟，见 DNS 配置与 dig
```

这些工具直接记录**事件发生时的进程与栈**，而 `tcpdump` 只能看到包；二者互补，见 [tcpdump
排错](0331_Tools_Networks_tcpdump_Troubleshooting.md)。

### 通用追踪

``` bash
sudo funccount-bpfcc 'vfs_*' 5                  # 统计内核函数调用次数
sudo funclatency-bpfcc vfs_read                  # 函数延迟直方图
sudo trace-bpfcc 'do_sys_open "%s", arg2'        # 一行追踪函数及参数（类似 ltrace/kprobe）
sudo trace-bpfcc 'r::__libc_malloc "ret=%d", retval'    # 返回探针
sudo argdist-bpfcc -H 'r::vfs_read():int:$retval'       # 参数/返回值分布
sudo stackcount-bpfcc -U vfs_read                # 统计导致该函数被调用的栈
```

## 输出示例：runqlat

``` text
$ sudo runqlat-bpfcc 1 1
     usecs               : count     distribution
         0 -> 1          : 1264     |***********                           |
         2 -> 3          : 4513     |****************************************|
         4 -> 7          : 3200     |****************************|
         8 -> 15         : 450      |***                                   |
        ...
      1024 -> 2047       : 12       |                                       |
      4096 -> 8191       : 3        |                                       |
```

`usecs` 是区间（微秒，2 的幂分桶），`count` 是该区间的事件数，右侧是相对柱状图。读法：多数唤醒在几微秒内获得
CPU，**长尾**（几 ms）才影响用户感受；与 [基线与对比](0303_Linux_Perf_Baseline.md)
比较即可知是否变差。

## 配合使用的排查路线

``` mermaid
flowchart TD
    A["系统慢 或 异常"] --> B["全局指标：vmstat iostat sar"]
    B --> C{"哪类资源异常"}
    C -->|"CPU 调度"| D["runqlat offcputime profile"]
    C -->|"磁盘"| E["biolatency biosnoop biotop ext4slower"]
    C -->|"网络"| F["tcpretrans tcplife tcpdrop"]
    C -->|"内存"| G["memleak cachestat oomkill"]
    C -->|"进程行为异常"| H["execsnoop opensnoop syscount"]
    D --> I["找到进程或路径 再决定优化或修复"]
    E --> I
    F --> I
    G --> I
    H --> I
```

图中：

  - 先用经典全局工具（[vmstat](0307_Tools_OS_vmstat.md)、[iostat
    详解](0323_Tools_OS_iostat_Detail.md)、[sar
    网络指标](0329_Tools_Networks_sar_Network.md)）确定哪类资源异常，再用对应的 BCC
    工具钻取到**进程、文件、连接、调用栈**级别。
  - 这套流程贯穿 [USE 方法](0300_Linux_Perf_USE.md) 与
    [排错流程](0302_Linux_Perf_Troubleshooting.md)。

## BCC 与 libbpf-tools、bpftrace

| 对比 | BCC（Python + 运行时编译）                 | libbpf-tools（C + CO-RE） | bpftrace                                                  |
| -- | ----------------------------------- | ----------------------- | --------------------------------------------------------- |
| 使用 | 直接运行现成工具                            | 同样现成工具，**更轻量、启动快**      | 自己写脚本/一行命令                                                |
| 依赖 | 需要 LLVM/Clang 与内核头文件（运行时编译，启动慢、占内存） | 一次编译，**只需 BTF**，无编译器依赖  | LLVM（部分），BTF                                              |
| 适合 | 现成排查，教程多                            | 生产环境推荐                  | 定制化临时分析，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md) |

多数发行版已提供 `libbpf-tools`（工具名没有 `-bpfcc` 后缀），功能与 BCC 基本一致，推荐生产环境优先使用。

## 注意事项

1.  **需要 root 和较新内核**；容器内需特权，见 [Docker
    基础](0295_Linux_Container_Docker.md)。
2.  **开销**：多数工具开销很低（\< 1–2%），但对极高频事件（每次 `read`/`malloc`）的追踪仍有成本；先用 `-p
    PID` 限定。
3.  **输出量**：`*snoop` 类会实时打印每个事件，繁忙系统上可能刷屏，先用统计类工具或 `grep`、`head` 限制，见
    [grep](0025_Tools_Text_grep.md)。
4.  **工具名后缀**：Ubuntu 的 `-bpfcc` 后缀，其他发行版位于 `/usr/share/bcc/tools/`。
5.  **内核版本**：部分工具需要较新的内核特性（如 5.x 的 BTF、`bpf_probe_read_kernel`）。

## 常见问题

1.  **`Failed to compile BPF module`**：缺少 `linux-headers-$(uname -r)`
    或内核头与运行内核不匹配。
2.  **`modprobe: ... kheaders`**：用 `sudo modprobe kheaders` 提供内核头，或安装对应
    headers 包。
3.  **工具运行很慢才启动**：BCC 运行时编译所致，换 libbpf-tools。
4.  **找不到某个工具**：用 `apropos bpfcc`，或 `ls /usr/share/bcc/tools`。
5.  **想看火焰图**：`profile -f` 输出折叠栈，交给 `flamegraph.pl`，见
    [火焰图](0340_Tools_Perf_FlameGraph.md)。

## 相关文章

  - [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)
  - [火焰图](0340_Tools_Perf_FlameGraph.md)、[off-CPU
    分析](0341_Tools_Perf_OffCPU.md)
  - [USE 方法](0300_Linux_Perf_USE.md)
  - [采样与追踪的区别](0305_Linux_Perf_SamplingTracing.md)
