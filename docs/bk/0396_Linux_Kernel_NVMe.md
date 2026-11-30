-----

| Title     | Linux Kernel NVMe                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:28Z`                               |
| Updated @ | `2026-11-30T02:31:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/396) |

-----

# NVMe

**NVMe**（Non-Volatile Memory Express）是为**闪存与 PCIe 总线**设计的存储协议，取代为机械盘设计的
AHCI/SATA。它通过**多队列、低软件开销**让 SSD 达到数十万到百万级 IOPS 与数 GB/s 带宽。Linux 的 NVMe
驱动位于 `drivers/nvme/`，与 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)
的 blk-mq 天然配合。

## 为什么比 SATA 快

| 对比   | SATA/AHCI                    | NVMe                                  |
| ---- | ---------------------------- | ------------------------------------- |
| 总线   | SATA 6 Gbit/s（约 550 MB/s 上限） | PCIe（x4 Gen4 约 7 GB/s，Gen5 约 14 GB/s） |
| 命令队列 | **1 个队列，32 条命令**             | 最多 **65535 个队列，每队列 65536 条命令**        |
| 协议开销 | 较重（多次寄存器访问）                  | 精简（约 13 个必需命令），提交只需写一次"门铃"            |
| 延迟   | 约 100 μs 级                   | 约 10–20 μs（介质）+ 极低软件开销                |
| 并行   | 受单队列锁限制                      | **每个 CPU 一个队列对**，无共享锁                 |

## 队列模型

``` mermaid
flowchart LR
    subgraph 主机
      A["CPU 0：提交队列 SQ0 完成队列 CQ0"]
      B["CPU 1：SQ1 CQ1"]
      ADM["管理队列 Admin SQ CQ"]
    end
    A -->|"写入命令 然后敲 门铃 doorbell 寄存器"| C["NVMe 控制器"]
    B --> C
    ADM --> C
    C -->|"处理完成 写入完成条目 并发 MSI-X 中断"| A
    C --> B
```

图中：

  - **提交队列（SQ）**和**完成队列（CQ）**是主机内存中的**环形缓冲区**，成对出现。主机把 64 字节的**命令**写入
    SQ，再写控制器的**门铃寄存器**通知；控制器取走命令执行，把 16 字节的**完成条目**写入 CQ，并通过 **MSI-X
    中断**通知主机。
  - 一个特殊的 **Admin 队列对**用于管理命令（创建/删除 I/O 队列、识别设备、格式化、固件更新）；其余是 **I/O
    队列对**。
  - Linux 通常为**每个 CPU（或每组 CPU）建立一对队列**，并把 MSI-X 中断绑到对应
    CPU：提交与完成都在本地，**无锁、无跨核通信**，这是 NVMe
    扩展性的来源，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)。

<!-- end list -->

``` bash
ls /sys/block/nvme0n1/mq/                      # 每个硬件队列
cat /sys/block/nvme0n1/queue/nr_hw_queues
grep nvme /proc/interrupts | head              # 每个队列一个 MSI-X 中断，分布在各 CPU
```

## 命名与设备节点

| 节点               | 含义                              |
| ---------------- | ------------------------------- |
| `/dev/nvme0`     | **控制器**（字符设备，管理命令 ioctl）        |
| `/dev/nvme0n1`   | 控制器 0 的**命名空间 1**（块设备，对应一个逻辑磁盘） |
| `/dev/nvme0n1p1` | 该命名空间的分区 1（注意 `p` 前缀）           |
| `/dev/ng0n1`     | 命名空间的通用字符设备（支持非块命令集）            |

\*\*命名空间（namespace）\*\*是控制器上的一个逻辑存储区域，可以有多个（用于隔离、分区、多租户）。多路径（NVMe
multipath）下名字为 `nvme0c0n1`/`nvme0n1`。

## nvme-cli 常用命令

``` bash
sudo apt install nvme-cli
sudo nvme list                                # 所有 NVMe 设备：型号、序列号、容量、固件
sudo nvme id-ctrl /dev/nvme0 | head -30       # 控制器信息：厂商、型号、固件版本、最大队列、电源状态
sudo nvme id-ns /dev/nvme0n1                  # 命名空间信息：容量、LBA 格式（512 或 4096）
sudo nvme smart-log /dev/nvme0                # 健康：温度、已用寿命、写入量、介质错误，见 SMART 磁盘健康
sudo nvme error-log /dev/nvme0
sudo nvme fw-log /dev/nvme0                   # 固件槽
sudo nvme get-feature /dev/nvme0 -f 0x0c -H   # APST（自主电源状态转换）
sudo nvme format /dev/nvme0n1 --ses=1         # 格式化（会清除数据！）；--ses=1 用户数据擦除
sudo nvme sanitize /dev/nvme0 --sanact=2      # 安全清除（区块擦除）
sudo nvme list-ns /dev/nvme0                  # 列出命名空间
```

`smart-log`
关键字段：`critical_warning`、`temperature`、`available_spare`、`percentage_used`（寿命消耗）、`data_units_written`、`media_errors`，解读见
[SMART 磁盘健康](0263_Tools_OS_smartctl.md)。

## 与块层、中断的配合

  - **blk-mq 映射**：每个 CPU 的软件队列映射到某个硬件队列；队列数 = min(CPU 数, 控制器支持数)。
  - **I/O 调度器**：默认 `none`（硬件并行足够，软件调度无益），见 [块层与 I/O
    调度](0395_Linux_Kernel_BlockLayer.md)。
  - **中断合并**：`nvme set-feature -f 8`（Interrupt Coalescing）减少中断数；高 IOPS
    下也可启用**轮询**完成（`io_poll`，`io_uring` 的 `IOPOLL`）以换取更低延迟、占用 CPU，见
    [io\_uring](0402_Linux_Kernel_Network_iouring.md)。
  - **PCIe 链路**：`lspci -vv` 的 `LnkSta` 应为设备支持的最大速率/宽度（如 `16GT/s,
    x4`），降速会直接限制带宽，见 [lspci lsusb](0282_Tools_OS_lspci.md)。

<!-- end list -->

``` bash
sudo lspci -vv -s $(lspci | awk '/Non-Volatile/ {print $1; exit}') | grep -E 'LnkCap|LnkSta'
```

## 电源管理（APST）

NVMe 支持多个**电源状态**（PS0 最高性能 … PS4 深度省电）。**APST** 让控制器根据空闲时间自动切换。部分 SSD
与平台组合在深度省电状态唤醒失败，会出现**随机掉盘/系统卡死**（`nvme nvme0: controller is down;
will reset`）。

``` bash
cat /sys/module/nvme_core/parameters/default_ps_max_latency_us
# 排障：内核启动参数 nvme_core.default_ps_max_latency_us=0 禁用 APST（或限制最大唤醒延迟），见 内核启动参数
dmesg -T | grep -iE 'nvme|timeout|reset'      # 见 dmesg 文章
```

笔记本省电与稳定的折中：`default_ps_max_latency_us=5500` 等。

## TRIM/discard 与性能稳态

SSD 需要知道哪些块不再使用，才能做垃圾回收：

``` bash
sudo fstrim -av                               # 对所有支持的挂载点发送 TRIM（推荐：systemd 的 fstrim.timer 每周执行）
systemctl status fstrim.timer                 # 见 systemctl 文章
lsblk -D                                      # DISC-GRAN DISC-MAX 非 0 表示支持 discard
```

挂载选项 `discard`（在线 TRIM）可能造成延迟波动，多数推荐用**定期
`fstrim`**。新盘性能"虚高"、写满后降到**稳态**，测试要预热，见
[fio](0327_Tools_Benchmark_fio.md)、[基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## 分区对齐与 LBA 格式

  - 应使用 **1 MiB 对齐**（现代分区工具默认），见 [fdisk parted](0259_Tools_OS_fdisk.md)。
  - 命名空间可有 **512 B 或 4096 B** 逻辑块格式（LBA format）；4 KiB
    原生更高效，但需与系统兼容；`nvme id-ns` 与 `nvme
    format --lbaf=` 可查看/切换。

## NVMe over Fabrics（NVMe-oF）

NVMe 命令还可通过**网络**传输（RDMA/RoCE、TCP、光纤通道），让远端 SSD 像本地 NVMe 一样使用（`nvme
discover`/`nvme connect`），Linux 有 `nvme-tcp`、`nvme-rdma`、target 端
`nvmet`；是现代存储网络/云盘的基础。

## 常见问题

1.  **NVMe 速度达不到标称**：PCIe 降速/降宽、散热降频、写缓存耗尽、新盘稳态；查 `lspci` 链路、`nvme
    smart-log` 温度、[turbostat](0314_Tools_OS_turbostat.md)。
2.  **温度过高降速**：`smart-log` 温度 \> 70℃，加散热片，见 [sensors
    温度](0284_Tools_OS_sensors.md)。
3.  **`nvme0n1` 找不到**：驱动未加载、BIOS 禁用、PCIe 槽/M.2 模式（SATA/NVMe 共用）、VMD/RAID
    模式（Intel RST）需切为 AHCI；`lspci | grep -i non-volatile`。
4.  **系统偶发卡死/掉盘**：APST/ASPM 省电问题，见上文；固件更新。
5.  **在 VM 中看到 NVMe**：虚拟 NVMe（QEMU `-device nvme`）用于测试；性能取决于宿主。
6.  **磁盘寿命**：看 `percentage_used` 与 `data_units_written`（单位 512
    KB×1000），对比厂商 TBW。

## 相关文章

  - [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)
  - [SMART 磁盘健康](0263_Tools_OS_smartctl.md)
  - [fio](0327_Tools_Benchmark_fio.md)
  - [PCIe](0446_Driver_Hardware_PCIe.md)
