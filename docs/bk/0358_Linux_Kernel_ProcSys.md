-----

| Title     | Linux Kernel ProcSys                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:29Z`                               |
| Updated @ | `2026-11-29T17:42:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/358) |

-----

# proc 与 sys 文件系统

`/proc` 和 `/sys`
是两个**虚拟文件系统**：它们里面的"文件"并不存在于磁盘上，而是内核**实时生成**的接口，让用户空间通过普通的
`cat`、`echo`
就能读取内核状态、修改内核参数。几乎所有系统监控与诊断工具（`ps`、`top`、`free`、`lsof`、`ss`）背后读的都是这两个目录。理解它们，就是理解
Linux "一切皆文件"。

## 两者的分工

``` mermaid
flowchart LR
    K["内核"] --> P["/proc：进程信息 + 内核运行状态 + 部分调优参数"]
    K --> S["/sys：设备 驱动 总线 内核对象的层次化视图 sysfs"]
    P --> U["用户空间：cat echo ps top free"]
    S --> U
```

图中：

  - 内核通过 **procfs** 与 **sysfs**
    把内部数据结构以文件形式导出；读取文件时内核当场生成内容，写入文件则是向内核传递指令/参数。
  - `/proc` 历史较早，内容比较杂：进程、内存、中断、网络、参数；`/sys` 较新，**结构规整**，按"设备模型"组织，见
    [kobject 与 sysfs](0435_Driver_Model_kobject.md)。
  - 关键结论：它们不占磁盘空间（`ls -l` 显示大小常为 0），`df` 看不到；文件内容随时变化。

<!-- end list -->

``` bash
mount | grep -E 'proc|sysfs'
# proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
# sysfs on /sys type sysfs (rw,nosuid,nodev,noexec,relatime)
ls -l /proc/cpuinfo           # 大小 0，但 cat 有内容
```

## /proc：进程与内核状态

### 每个进程一个目录 `/proc/<PID>/`

``` bash
ls /proc/self/                              # self 指向当前进程
cat /proc/1234/cmdline | tr '\0' ' '        # 命令行（参数以 \0 分隔）
ls -l /proc/1234/exe /proc/1234/cwd /proc/1234/root    # 可执行文件、当前目录、根目录
ls -l /proc/1234/fd                         # 打开的文件描述符，见 lsof 文章
cat /proc/1234/status                       # 状态、内存（VmRSS）、线程数、上下文切换、权限能力
cat /proc/1234/maps                         # 虚拟地址空间映射，见 进程的虚拟地址空间
cat /proc/1234/smaps_rollup                 # 内存按 PSS 汇总，见 slabtop 与 smem
cat /proc/1234/io                           # I/O 统计
cat /proc/1234/limits                       # 资源限制，见 ulimit 文章
cat /proc/1234/environ | tr '\0' '\n'       # 环境变量
cat /proc/1234/stack                        # 内核栈（root），见 死锁与卡死排查
cat /proc/1234/schedstat                    # 调度统计，见 运行队列与调度延迟
cat /proc/1234/cgroup                       # 所属 cgroup，见 cgroup 内存限制
ls /proc/1234/task/                         # 各线程（TID）目录
ls -l /proc/1234/ns/                        # 命名空间，见 namespace
```

| 文件                 | 内容                  |
| ------------------ | ------------------- |
| `cmdline`          | 启动命令行               |
| `status`           | 人类可读的状态摘要           |
| `stat`             | 机器可读的状态（`ps` 的数据来源） |
| `maps` / `smaps`   | 内存映射与详细统计           |
| `fd/`              | 指向打开文件的符号链接         |
| `exe`、`cwd`、`root` | 指向可执行文件、当前目录、根的链接   |
| `environ`          | 环境变量                |
| `limits`           | 资源限制                |

`ps`、`top`、`pidstat`、`lsof`、`pmap` 都是在**遍历 /proc/<PID>/** 并解析这些文件，见 [ps
与
pstree](0246_Tools_Process_ps.md)、[pidstat](0309_Tools_OS_pidstat.md)。

### 系统范围的信息

| 文件                                    | 内容                                             | 相关工具                                                                           |
| ------------------------------------- | ---------------------------------------------- | ------------------------------------------------------------------------------ |
| `/proc/cpuinfo`                       | CPU 型号、频率、特性                                   | [lscpu lsmem lsblk](0281_Tools_OS_lscpu.md)                                    |
| `/proc/meminfo`                       | 内存详细统计                                         | [free 与 available](0316_Tools_OS_free.md)                                      |
| `/proc/stat`                          | CPU 时间分解、上下文切换总数、启动时间                          | [CPU 使用率分解](0311_Linux_Perf_CPUUsage.md)                                       |
| `/proc/loadavg`                       | 平均负载                                           | [负载与 load average](0304_Linux_Perf_LoadAverage.md)                             |
| `/proc/uptime`                        | 运行时间与空闲时间                                      | [uptime](0306_Tools_OS_uptime.md)                                              |
| `/proc/interrupts`、`/proc/softirqs`   | 各 CPU 的硬/软中断计数                                 | [硬中断与软中断](0377_Linux_Kernel_IRQ.md)、[mpstat](0308_Tools_OS_mpstat.md)          |
| `/proc/vmstat`                        | 虚拟内存事件计数（缺页、回收…）                               | [vmstat](0307_Tools_OS_vmstat.md)                                              |
| `/proc/slabinfo`                      | slab 缓存                                        | [slabtop 与 smem](0317_Tools_OS_slabtop.md)                                     |
| `/proc/diskstats`                     | 磁盘 I/O 计数                                      | [iostat 详解](0323_Tools_OS_iostat_Detail.md)                                    |
| `/proc/net/*`                         | 网络：`tcp`、`udp`、`dev`、`snmp`、`sockstat`、`route` | [ss](0266_Tools_Networks_ss.md)、[sar 网络指标](0329_Tools_Networks_sar_Network.md) |
| `/proc/mounts`、`/proc/self/mountinfo` | 挂载信息                                           | [mount 与 fstab](0260_Tools_OS_mount.md)                                        |
| `/proc/filesystems`                   | 内核支持的文件系统                                      | [File System](0064_FileSystem.md)                                              |
| `/proc/modules`                       | 已加载模块                                          | [insmod rmmod modprobe](0425_Driver_Module_Tools.md)                           |
| `/proc/cmdline`                       | 内核启动参数                                         | [内核启动参数](0356_Linux_Kernel_Cmdline.md)                                         |
| `/proc/version`                       | 内核版本                                           | [内核源码树与版本](0353_Linux_Kernel_Source.md)                                        |
| `/proc/kallsyms`                      | 内核符号表                                          | [kprobe](0346_Tools_Trace_Probe.md)                                            |
| `/proc/pressure/*`                    | PSI 压力信息（cpu/memory/io）                        | [OOM 分析](0320_Linux_Perf_OOM.md)                                               |
| `/proc/config.gz`                     | 当前内核配置（若启用）                                    | [内核配置 menuconfig](0354_Linux_Kernel_Config.md)                                 |
| `/proc/kcore`                         | 内核内存镜像（供调试器）                                   |                                                                                |

### /proc/sys：可调参数

`/proc/sys/` 下的文件是**可读写的内核参数**，用 [sysctl
参数](0357_Linux_Kernel_sysctl.md) 管理：

``` bash
cat /proc/sys/vm/swappiness
echo 10 | sudo tee /proc/sys/vm/swappiness
```

## /sys：设备与内核对象

sysfs 按**内核对象（kobject）**的层次组织：每个目录对应一个对象（设备、驱动、总线、模块、类…），文件是它的**属性**。

``` bash
ls /sys/
# block  bus  class  dev  devices  firmware  fs  hypervisor  kernel  module  power
```

| 目录               | 内容                                                                  |
| ---------------- | ------------------------------------------------------------------- |
| `/sys/devices/`  | **设备的真实层次**（按物理拓扑：PCI 总线下的设备…），是其他目录的链接目标                           |
| `/sys/bus/`      | 各**总线**（pci、usb、i2c、platform、scsi），含该总线上的设备和驱动                      |
| `/sys/class/`    | 按**功能类别**（net、block、tty、input、drm、hwmon、thermal、power\_supply）的设备视图 |
| `/sys/block/`    | 块设备（sda、nvme0n1），含队列参数                                              |
| `/sys/module/`   | 已加载模块及其参数（`/sys/module/<name>/parameters/`）                         |
| `/sys/kernel/`   | 内核对象：`debug`（debugfs）、`tracing`、`mm`（大页、KSM）、`security`             |
| `/sys/fs/`       | 文件系统相关：`cgroup`、`ext4`、`btrfs`、`bpf`                                |
| `/sys/firmware/` | 固件信息：`acpi`、`dmi`、`efi`                                             |
| `/sys/power/`    | 电源管理：`state`、`mem_sleep`                                            |

### 常见例子

``` bash
cat /sys/class/net/eth0/address                      # 网卡 MAC
cat /sys/class/net/eth0/speed                        # 链路速率（Mbps）
cat /sys/class/net/eth0/operstate                    # up/down
cat /sys/class/thermal/thermal_zone0/temp            # CPU 温度（毫摄氏度），见 sensors 文章
cat /sys/class/power_supply/BAT0/capacity            # 电池电量
cat /sys/block/nvme0n1/queue/scheduler               # I/O 调度器，见 块层与 I/O 调度
cat /sys/block/sda/queue/rotational                  # 1 = 机械盘，0 = SSD
echo mq-deadline | sudo tee /sys/block/sda/queue/scheduler     # 修改调度器
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor      # CPU 调频策略，见 turbostat
echo 0 | sudo tee /sys/devices/system/cpu/cpu3/online          # 下线 CPU 3
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us # 模块参数
echo 1 | sudo tee /sys/class/leds/input3::capslock/brightness  # 控制 LED
cat /sys/kernel/mm/transparent_hugepage/enabled                # 透明大页，见 大页与透明大页
cat /sys/fs/cgroup/memory.max                                  # cgroup v2，见 cgroup v2
```

`udevadm info -a -p /sys/class/net/eth0` 可显示设备沿层次向上的所有属性，用来写 [udev
规则](0438_Driver_Model_udev.md)。

## 与其他虚拟文件系统

| 文件系统                    | 挂载点                      | 用途                                                                  |
| ----------------------- | ------------------------ | ------------------------------------------------------------------- |
| procfs                  | `/proc`                  | 进程与内核状态                                                             |
| sysfs                   | `/sys`                   | 设备模型与内核对象                                                           |
| devtmpfs / tmpfs        | `/dev`                   | 设备节点（由 udev 管理）                                                     |
| debugfs                 | `/sys/kernel/debug`      | 调试接口（不稳定，仅 root），见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md) |
| tracefs                 | `/sys/kernel/tracing`    | 追踪接口，见 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)             |
| cgroup2                 | `/sys/fs/cgroup`         | 资源控制，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)         |
| securityfs、configfs、bpf | `/sys/kernel/security` 等 | 安全、配置、BPF 对象                                                        |

## 使用注意

1.  **读取的是快照**：数据随时变化，多次读取要用差值（速率）计算，如 [CPU
    使用率分解](0311_Linux_Perf_CPUUsage.md)。
2.  **有些文件读取开销较大**：如 `/proc/<pid>/smaps`、`/proc/kallsyms`，在监控脚本中避免高频读取。
3.  **写入即生效**：修改 `/sys`、`/proc/sys`
    的值立即影响内核行为，**操作前确认含义**；设置不会持久，重启恢复，持久化用
    [sysctl 参数](0357_Linux_Kernel_sysctl.md)、udev 规则或
    systemd-tmpfiles（`/etc/tmpfiles.d/*.conf`）。
4.  **容器视角**：容器内的 `/proc`、`/sys`
    部分被隔离或只读；`/proc/meminfo`、`/proc/cpuinfo`
    默认显示**宿主机**信息，见 [free 与
    available](0316_Tools_OS_free.md)、[Docker
    基础](0295_Linux_Container_Docker.md)。
5.  **权限**：不少文件仅 root 可读（如 `/proc/<pid>/stack`、`/proc/kallsyms`
    的地址）；`hidepid` 挂载选项可隐藏其他用户的进程，见
    [系统加固](0290_Security_Hardening.md)。
6.  **稳定性**：`/proc` 的格式随内核版本可能变化（尤其是非文档化的）；`/sys` 的属性有 ABI
    文档（`Documentation/ABI/`），相对稳定。

## 常见问题

1.  **`echo` 到 /sys 文件报 `Permission denied`**：需要 root，并且重定向要用 `sudo
    tee`（`sudo echo x > file` 重定向仍由当前用户执行），见
    [tee](0230_Tools_Text_tee.md)。
2.  **`Invalid argument`**：写入值不合法（超出范围/格式不对）；看内核文档。
3.  **文件大小为 0 但有内容**：虚拟文件正常现象，`cat` 读取；`wc -c` 才能得到实际大小。
4.  **想知道某属性含义**：看
    `Documentation/ABI/`、`Documentation/admin-guide/sysctl/`，见
    [内核源码树与版本](0353_Linux_Kernel_Source.md)。
5.  **`/proc/<pid>` 目录消失**：进程已退出，读取时可能出现竞态。
6.  **`/sys/class/...` 设备路径是符号链接**：指向 `/sys/devices/...` 的真实位置，`readlink
    -f` 查看。

## 相关文章

  - [内核源码树与版本](0353_Linux_Kernel_Source.md)
  - [sysctl 参数](0357_Linux_Kernel_sysctl.md)
  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
  - [ps 与 pstree](0246_Tools_Process_ps.md)
