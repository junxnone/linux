-----

| Title     | Linux Kernel sysctl                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:24Z`                               |
| Updated @ | `2026-11-29T17:42:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/357) |

-----

# sysctl 参数

`sysctl` 用来**在运行时查看和修改内核参数**，这些参数通过虚拟文件系统 `/proc/sys/`
暴露。网络、内存、文件系统、内核行为等许多调优项都靠它：不需要重新编译内核，也不必重启（多数立即生效）。与只在启动时读取的
[内核启动参数](0356_Linux_Kernel_Cmdline.md) 不同，sysctl 是**运行期可调**的。

## 基本用法

``` bash
sysctl -a                                  # 列出全部参数（需要 root 才能看到所有）
sysctl -a 2>/dev/null | grep -i tcp        # 过滤，见 grep 文章
sysctl net.ipv4.ip_forward                 # 查看某个参数
sysctl -n vm.swappiness                    # 只输出值
sudo sysctl -w vm.swappiness=10            # 临时修改（立即生效，重启丢失）
sudo sysctl -w net.ipv4.ip_forward=1 net.ipv4.tcp_syncookies=1     # 同时多个
sudo sysctl -p                             # 重新加载 /etc/sysctl.conf
sudo sysctl --system                       # 加载所有配置目录（推荐）
```

参数名与 `/proc/sys` 路径对应：把点换成斜杠即可。

| sysctl 名              | `/proc/sys` 路径                  |
| --------------------- | ------------------------------- |
| `vm.swappiness`       | `/proc/sys/vm/swappiness`       |
| `net.ipv4.ip_forward` | `/proc/sys/net/ipv4/ip_forward` |
| `kernel.pid_max`      | `/proc/sys/kernel/pid_max`      |

所以也可以直接读写文件：

``` bash
cat /proc/sys/vm/swappiness
echo 10 | sudo tee /proc/sys/vm/swappiness     # 用 tee 绕过重定向权限问题，见 tee 文章
```

## 永久生效

把配置写入 `/etc/sysctl.d/*.conf`（推荐）或 `/etc/sysctl.conf`：

``` bash
sudo tee /etc/sysctl.d/99-custom.conf <<'EOF'
# 网络
net.ipv4.ip_forward = 1
net.core.somaxconn = 4096
# 内存
vm.swappiness = 10
vm.dirty_background_ratio = 5
vm.dirty_ratio = 15
# 文件
fs.file-max = 2097152
EOF
sudo sysctl --system            # 立即加载所有配置并输出来源
```

加载顺序：`/etc/sysctl.d/`（含
`/usr/lib/sysctl.d/`、`/run/sysctl.d/`）按**文件名排序**依次读取，**后面的覆盖前面的**，最后是
`/etc/sysctl.conf`。因此自定义文件用较大的编号前缀（如 `99-`）保证优先。systemd 在开机时由
`systemd-sysctl.service` 应用这些配置，见
[systemctl](0186_Tools_OS_systemctl.md)。

## 参数分类

| 前缀                      | 作用域            | 例子                                                                                                |
| ----------------------- | -------------- | ------------------------------------------------------------------------------------------------- |
| `kernel.`               | 内核通用行为         | `kernel.pid_max`、`kernel.core_pattern`、`kernel.panic`、`kernel.sysrq`、`kernel.perf_event_paranoid` |
| `vm.`                   | 虚拟内存           | `vm.swappiness`、`vm.dirty_ratio`、`vm.overcommit_memory`、`vm.min_free_kbytes`、`vm.max_map_count`   |
| `net.`                  | 网络栈            | `net.ipv4.*`、`net.core.*`、`net.ipv6.*`、`net.netfilter.*`                                          |
| `fs.`                   | 文件系统           | `fs.file-max`、`fs.inotify.max_user_watches`、`fs.aio-max-nr`、`fs.suid_dumpable`                    |
| `dev.`、`user.`、`debug.` | 设备、用户命名空间限制、调试 | `user.max_user_namespaces`                                                                        |

## 常用参数详解

### 内存

| 参数                                             | 含义与建议                                                                                        |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------- |
| `vm.swappiness`（0–200，默认 60）                   | 回收时偏向换出匿名页还是回收文件缓存；数据库常设小值（1–10），桌面默认；见 [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md) |
| `vm.dirty_background_ratio` / `vm.dirty_ratio` | 脏页占比达到多少开始后台回写 / 阻塞写入进程；大内存机器建议改用 `*_bytes`                                                  |
| `vm.overcommit_memory`（0/1/2）                  | 内存超额分配策略：0 启发式，1 总是允许，2 严格限制；Redis 建议 1，见 [OOM 分析](0320_Linux_Perf_OOM.md)                   |
| `vm.min_free_kbytes`                           | 保留的最小空闲内存，影响回收触发                                                                             |
| `vm.max_map_count`                             | 进程最大内存映射数，Elasticsearch 等需要调大（262144）                                                        |
| `vm.panic_on_oom`                              | OOM 时直接 panic（配合 kdump），见 [kdump 与 crash](0351_Linux_Debug_kdump.md)                         |
| `vm.nr_hugepages`                              | 大页数量，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)                                       |

### 网络

| 参数                                                                | 含义与建议                                                                     |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `net.ipv4.ip_forward`                                             | 开启 IP 转发（路由器/NAT/容器网络需要），见 [路由与 NAT](0272_Tools_Networks_NAT.md)          |
| `net.core.somaxconn`                                              | 监听队列最大长度，高并发服务调大，见 [ss 详解](0328_Tools_Networks_ss_Detail.md)              |
| `net.ipv4.tcp_max_syn_backlog`                                    | SYN 队列长度                                                                  |
| `net.ipv4.tcp_syncookies`                                         | 抵御 SYN Flood，建议 1                                                         |
| `net.ipv4.tcp_tw_reuse`                                           | 允许重用 TIME-WAIT 套接字（客户端场景）                                                 |
| `net.ipv4.ip_local_port_range`                                    | 本地临时端口范围，客户端并发连接多时调大                                                      |
| `net.ipv4.tcp_rmem` / `tcp_wmem`、`net.core.rmem_max` / `wmem_max` | TCP 接收/发送缓冲（最小/默认/最大）；高带宽长延迟链路需增大，见 [iperf](0330_Tools_Networks_iperf.md) |
| `net.ipv4.tcp_congestion_control`                                 | 拥塞控制算法：`cubic`、`bbr`                                                      |
| `net.core.netdev_max_backlog`                                     | 网卡收包队列长度，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)                       |
| `net.netfilter.nf_conntrack_max`                                  | 连接跟踪表大小，NAT/防火墙网关需调大，见 [防火墙](0271_Tools_Networks_Firewall.md)             |
| `net.ipv4.conf.all.rp_filter`、`accept_redirects`、`send_redirects` | 反向路径过滤、ICMP 重定向，安全加固，见 [系统加固](0290_Security_Hardening.md)                 |
| `net.ipv6.conf.all.disable_ipv6`                                  | 关闭 IPv6                                                                   |

### 内核与安全

| 参数                                                 | 含义                                                                                                       |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `kernel.pid_max`                                   | 最大 PID，容器/大量进程场景调大，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)                                           |
| `kernel.core_pattern`、`fs.suid_dumpable`           | core 文件位置与 setuid 程序是否生成，见 [core dump](0349_Linux_Debug_CoreDump.md)                                     |
| `kernel.sysrq`                                     | 魔术 SysRq 键功能掩码（位图）                                                                                       |
| `kernel.panic`                                     | panic 后自动重启的秒数                                                                                           |
| `kernel.hung_task_panic`、`kernel.softlockup_panic` | 卡死时 panic，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)                                                      |
| `kernel.dmesg_restrict`                            | 限制普通用户读 `dmesg`，见 [dmesg](0277_Tools_OS_dmesg.md)                                                        |
| `kernel.kptr_restrict`                             | 隐藏内核指针                                                                                                   |
| `kernel.perf_event_paranoid`                       | 限制 perf 使用，见 [perf stat](0337_Tools_Perf_perfstat.md)                                                    |
| `kernel.yama.ptrace_scope`                         | 限制 ptrace（`gdb -p`、`strace -p`），见 [strace](0343_Tools_Trace_strace.md)、[gdb 调试](0350_Linux_Debug_gdb.md) |
| `kernel.unprivileged_bpf_disabled`                 | 禁止非特权 eBPF，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)                                             |
| `kernel.randomize_va_space`                        | ASLR，建议 2                                                                                                |
| `kernel.sched_*`                                   | 调度参数（较新内核多数移到 debugfs），见 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)                                   |

### 文件系统

| 参数                                               | 含义                                                                            |
| ------------------------------------------------ | ----------------------------------------------------------------------------- |
| `fs.file-max`                                    | 系统范围最大打开文件数（与 per-process `ulimit -n` 不同，见 [ulimit](0041_Tools_OS_ulimit.md)） |
| `fs.inotify.max_user_watches`                    | inotify 监视数，IDE/文件同步工具需要调大                                                    |
| `fs.aio-max-nr`                                  | 异步 I/O 最大请求数（数据库）                                                             |
| `fs.protected_hardlinks`、`fs.protected_symlinks` | 链接保护，安全加固                                                                     |

## 参数调整流程

``` mermaid
flowchart TD
    A["发现需要调优或限制：来自监控 排错 文档建议"] --> B["sysctl -a 查看当前值 并记录"]
    B --> C["sysctl -w 临时修改 并观察效果"]
    C --> D{"效果符合预期"}
    D -->|"否"| E["恢复原值 重新评估"]
    D -->|"是"| F["写入 /etc/sysctl.d/99-xxx.conf 并加注释 说明原因"]
    F --> G["sysctl --system 加载 重启后验证"]
```

图中：

  - 流程是"**先临时试验，确认有效再持久化**"。每次只改一个参数，改前改后用同样的方法对比，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。
  - 在配置文件里写**注释**，记录为什么改、改成什么、基于什么依据，否则以后没人知道。

## 注意事项

1.  **不要盲目复制"优化清单"**：很多网上的调优参数来自特定场景（旧内核、特定负载），默认值在新内核上通常已经很好；没有证据证明有帮助就保持默认。
2.  **容器内的
    sysctl**：部分参数（`net.*`）是**网络命名空间**级别的，容器里可以单独设置（需权限）；`kernel.*`、`vm.*`
    多为全局，容器内不能改。Docker：`docker run --sysctl net.core.somaxconn=1024`，见
    [Docker
    基础](0295_Linux_Container_Docker.md)、[namespace](0411_Linux_Kernel_Container_Namespace.md)。
3.  **安全相关参数**要谨慎放宽（如
    `ptrace_scope`、`kptr_restrict`、`unprivileged_bpf_disabled`）。
4.  **值的类型**：整数、布尔（0/1）、字符串、多个值（如 `tcp_rmem = 4096 131072 6291456`）。
5.  **参数是否存在**取决于内核版本与已加载模块（如 `net.netfilter.*` 需要 `nf_conntrack`
    模块已加载）。
6.  许多参数有对应的"模块参数"或 cgroup 设置，更精细的限制优先用 cgroup，见 [cgroup
    v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 常见问题

1.  **`sysctl: cannot stat /proc/sys/...: No such
    file`**：参数不存在（拼写、内核版本、模块未加载）。
2.  **`Permission denied`**：需要 root；某些参数只读。
3.  **重启后配置丢失**：只用了 `-w`，需要写入配置文件；或被后面的文件覆盖，`sysctl --system`
    输出会显示每个文件的应用顺序。
4.  **`sysctl -p` 不加载 `/etc/sysctl.d`**：`-p` 默认只读 `/etc/sysctl.conf`，使用
    `--system`。
5.  **修改后行为不变**：参数被应用覆盖或需要重启服务才读取（如已创建的套接字缓冲大小）。
6.  **`net.bridge.*` 参数报错**：需要先加载 `br_netfilter` 模块，见 [insmod rmmod
    modprobe](0425_Driver_Module_Tools.md)。

## 相关文章

  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
  - [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)
  - [系统加固](0290_Security_Hardening.md)
  - [文件系统缓存与 drop\_caches](0326_Linux_Perf_PageCache.md)
