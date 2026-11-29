-----

| Title     | Tools OS dmesg                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:47:08Z`                               |
| Updated @ | `2026-11-29T16:47:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/277) |

-----

# dmesg

dmesg 显示\*\*内核环形缓冲区（kernel ring
buffer）\*\*中的消息：启动过程、驱动加载、硬件识别、设备插拔、内存/磁盘/网络错误、OOM
事件等。排查硬件和驱动问题（"U 盘没识别""磁盘报 I/O 错误""网卡掉线"）时，dmesg 往往是第一站。

## 基本用法

``` bash
dmesg                         # 全部内核消息（可能需要 sudo）
dmesg | less                  # 分页，见 cat less head tail 文章
dmesg -T                      # 把时间戳转换为可读的日期（注意休眠后可能不准）
dmesg -H                      # 人类友好格式：分页、彩色、相对时间
dmesg -w                      # 持续跟踪新消息（类似 tail -f）
dmesg -l err,warn             # 按级别过滤
dmesg --level=err             # 同上
dmesg -f kern,daemon          # 按设施过滤
dmesg -c                      # 读取后清空缓冲区（需 root）
dmesg | tail -n 30            # 最近 30 行
dmesg -k | grep -i usb        # 过滤关键字
```

较新的系统限制普通用户读取：`kernel.dmesg_restrict=1`，需要 `sudo dmesg`，参数见 [sysctl
参数](0357_Linux_Kernel_sysctl.md)。

## 输出格式

``` text
[    0.000000] Linux version 6.8.0-45-generic ...
[    2.345678] usb 1-2: new high-speed USB device number 3 using xhci_hcd
[    2.567890] usb-storage 1-2:1.0: USB Mass Storage device detected
[    2.800000] sd 6:0:0:0: [sdb] 15564800 512-byte logical blocks: (7.97 GB/7.42 GiB)
```

  - 方括号中的数字是**开机后经过的秒数**，不是时钟时间；用 `-T` 转换。
  - 描述的是设备/驱动名（`usb 1-2`、`sd 6:0:0:0`）加消息，从中可知哪个设备出了什么事。

## 日志级别

| 级别     | 数字 | 含义    |
| ------ | -- | ----- |
| emerg  | 0  | 系统不可用 |
| alert  | 1  | 需立即处理 |
| crit   | 2  | 严重    |
| err    | 3  | 错误    |
| warn   | 4  | 警告    |
| notice | 5  | 正常但重要 |
| info   | 6  | 信息    |
| debug  | 7  | 调试    |

``` bash
sudo dmesg -n 4              # 设置控制台输出的级别
cat /proc/sys/kernel/printk  # 当前、默认、最小、启动时的控制台级别
```

内核代码用 `printk` 打印，见 [printk 与 dmesg](0459_Driver_Debug_printk.md)。

## 典型排查场景

``` mermaid
flowchart TD
    A[怀疑硬件/驱动问题] --> B["dmesg -T -l err,warn | tail"]
    B --> C{关键字}
    C -->|"I/O error / ata / nvme / EXT4-fs error"| D[磁盘或文件系统问题 smartctl 与 fsck]
    C -->|"Out of memory / oom-killer"| E[内存不足 OOM 分析]
    C -->|"usb ... disconnect / reset"| F[供电或线缆 USB 设备]
    C -->|"NIC Link is Down / link down"| G[网线 网卡 交换机]
    C -->|"firmware ... failed / not found"| H[缺少固件 安装 linux-firmware]
    C -->|"segfault / BUG / Call Trace"| I[程序崩溃或内核缺陷 oops 分析]
```

图中：

  - 先看错误和警告，再根据关键字分流到对应的方向，最后用相应工具深入。
  - 同一个问题常在 dmesg 里留下多条前后相关的信息，要往前多看几十行找到"第一次出错"的位置。
  - 关键结论：dmesg 给出**线索**，具体处理要靠对应领域的工具，如 [SMART
    磁盘健康](0263_Tools_OS_smartctl.md)、[OOM
    分析](0320_Linux_Perf_OOM.md)。

常用搜索：

``` bash
sudo dmesg -T | grep -iE 'error|fail|warn|oom|segfault|i/o|reset|timeout'
sudo dmesg -T | grep -i 'out of memory'
sudo dmesg -T | grep -iE 'ata[0-9]|nvme|sd[a-z]'      # 存储
sudo dmesg -T | grep -i usb                           # USB 设备插拔
sudo dmesg -T | grep -iE 'eth|enp|wlan|link'          # 网络
sudo dmesg | grep -i firmware
sudo dmesg | grep -iE 'drm|gpu|i915|nvidia'           # 显卡，见驱动相关文章
```

显卡驱动相关问题见 [NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)。

## 内核环形缓冲区的特点

  - 缓冲区**大小固定**（默认 128 KiB\~几 MiB），写满后覆盖最旧的消息，因此长时间运行后开机早期的消息可能已丢失。
  - 重启后清空。需要持久保存：用 journal 的内核日志，见下。
  - 内核启动参数 `log_buf_len=` 可增大缓冲区，见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## 与 journalctl、syslog 的关系

``` bash
journalctl -k                    # 内核日志（持久化时可看以前几次启动）
journalctl -k -b -1              # 上次启动的内核日志（如崩溃前）
journalctl -k -p err
sudo cat /var/log/kern.log       # rsyslog 保存的内核日志（Debian 系）
```

dmesg 只有当前启动、且有缓冲区上限；**排查重启或崩溃前后的问题应使用 `journalctl -k -b -1`**，见
[journalctl](0257_Tools_OS_journalctl.md)、[rsyslog](0275_Tools_OS_rsyslog.md)。

## 启动信息

dmesg 同时包含完整的启动过程，是了解系统如何启动的窗口，另见 [启动信息](0061_Tools_OS_ShowBootInfo.md)：

``` bash
dmesg | head -50                       # 内核版本、命令行、CPU、内存
dmesg | grep -i 'command line'         # 内核启动参数
dmesg | grep -iE 'efi|bios|acpi'       # 固件相关
systemd-analyze                        # 启动耗时
```

## 常见问题

1.  **`dmesg: read kernel buffer failed: Operation not permitted`**：用
    `sudo`，或 `sudo sysctl kernel.dmesg_restrict=0`。
2.  **时间戳不准（`-T` 偏差）**：系统休眠/挂起期间单调时钟停止，转换会有误差；以 journal 的时间为准。
3.  **消息刷屏**：某设备反复报错（如 USB 重置），先找到源头设备，再处理线缆或驱动。
4.  **看不到旧消息**：缓冲区被覆盖，使用 `journalctl -k`。
5.  **想实时观察插拔设备**：`dmesg -w`，然后插入设备。
6.  **容器内没有 dmesg**：内核缓冲区属于宿主机，容器中通常无权访问。

## 相关文章

  - [系统 log](0127_Tools_OS_log.md)
  - [Logs 对照](0136_Logs.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [硬件信息](0068_Tools_OS_HardwareInfo.md)
