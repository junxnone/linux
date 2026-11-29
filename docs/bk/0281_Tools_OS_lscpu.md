-----

| Title     | Tools OS lscpu                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:47:28Z`                               |
| Updated @ | `2026-11-29T16:47:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/281) |

-----

# lscpu lsmem lsblk

这三个命令来自 util-linux，用**一致的、可读的格式**展示硬件信息：`lscpu` 看 CPU，`lsmem`
看内存，`lsblk` 看块设备（磁盘与分区）。它们读取 `/proc`、`/sys`
的信息，无需额外权限，是了解一台陌生服务器配置的第一步。更完整的硬件总览见
[硬件信息](0068_Tools_OS_HardwareInfo.md)。

## lscpu：CPU 信息

``` bash
lscpu                         # 总览
lscpu -e                      # 每个逻辑 CPU 一行的表格
lscpu -p                      # 机器可读输出
lscpu --json                  # JSON 输出，配合 jq
lscpu -C                      # 缓存信息
```

``` text
Architecture:            x86_64
CPU(s):                  16
On-line CPU(s) list:     0-15
Model name:              Intel(R) Core(TM) i7-12700
Thread(s) per core:      2
Core(s) per socket:      8
Socket(s):               1
NUMA node(s):            1
L1d cache:               384 KiB (8 instances)
L3 cache:                25 MiB
Flags:                   fpu vme ... avx2 avx512f vmx ...
```

关键字段：

| 字段                  | 含义                                                   |
| ------------------- | ---------------------------------------------------- |
| Architecture        | 指令集架构：x86\_64、aarch64 等                              |
| CPU(s)              | **逻辑 CPU 数** = 插槽数 × 每插槽核数 × 每核线程数                   |
| Thread(s) per core  | 每核线程数（2 表示开启了超线程/SMT）                                |
| Core(s) per socket  | 每个插槽（物理 CPU）的核心数                                     |
| Socket(s)           | CPU 插槽（物理 CPU 个数）                                    |
| NUMA node(s)        | NUMA 节点数，见 [NUMA](0388_Linux_Kernel_Memory_NUMA.md)  |
| Model name / MHz    | 型号与频率（实际频率见 [turbostat](0314_Tools_OS_turbostat.md)） |
| L1d/L1i/L2/L3 cache | 各级缓存大小，对性能调优重要                                       |
| Flags               | 支持的指令集特性：`avx2`、`avx512f`、`aes`、`vmx`/`svm`（虚拟化）等    |
| Vulnerabilities     | 已知 CPU 漏洞及缓解状态（Spectre、Meltdown 等）                   |

数量关系：

$$ N\_{\\text{logical}} = N\_{\\text{socket}} \\times N\_{\\text{core}}
\\times N\_{\\text{thread}} $$

其中：

  - $N\_{\\text{logical}}$：逻辑 CPU 数，即系统/调度器看到的 CPU 个数（`nproc` 的值）。
  - $N\_{\\text{socket}}$：物理 CPU（插槽）数。
  - $N\_{\\text{core}}$：每个物理 CPU 的核心数。
  - $N\_{\\text{thread}}$：每核硬件线程数（超线程为 2）。

`lscpu -e` 输出每个逻辑 CPU 属于哪个 NUMA 节点、插槽、核心、缓存，对设置 CPU 亲和性（见
[taskset](0034_Tools_Process_taskset.md)）很有用：

``` text
CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE MAXMHZ    MINMHZ
  0    0      0    0 0:0:0:0          yes 4900.0000 800.0000
  1    0      0    0 0:0:0:0          yes ...         ← 与 CPU 0 同一个物理核（超线程兄弟）
```

## 判断虚拟化与指令集

``` bash
lscpu | grep -E 'Hypervisor|Virtualization'      # 是否在虚拟机中、CPU 是否支持虚拟化
grep -o -E 'vmx|svm' /proc/cpuinfo | sort -u     # Intel VT-x / AMD-V，见 KVM 文章
lscpu | grep -o 'avx[0-9a-z_]*' | sort -u        # 支持的 AVX 指令集
nproc                                            # 可用的逻辑 CPU 数
cat /proc/cpuinfo | grep 'model name' | uniq -c  # 逐核信息，见 uniq 文章
```

虚拟化的使用见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)。

## lsmem：内存

``` bash
lsmem                          # 内存块列表与总量
lsmem --summary                # 仅汇总
lsmem -a                       # 包含离线块
free -h                        # 使用情况（用量而非硬件），见 free 文章
```

``` text
RANGE                                  SIZE  STATE REMOVABLE  BLOCK
0x0000000000000000-0x000000007fffffff    2G online       yes   0-15
Memory block size:       128M
Total online memory:      16G
Total offline memory:      0B
```

`lsmem` 显示内核管理的\*\*内存块（memory
block）\*\*及其在线/离线状态（支持内存热插拔时有意义）；总量和块大小一目了然。物理内存条数量、型号、频率用
`sudo dmidecode -t memory`，见
[dmidecode](0283_Tools_OS_dmidecode.md)。内存使用见 [free 与
available](0316_Tools_OS_free.md)。

## lsblk：块设备

``` bash
lsblk                          # 树形显示磁盘与分区
lsblk -f                       # 加上文件系统类型、UUID、挂载点
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT,MODEL
lsblk -d                       # 只显示磁盘，不显示分区
lsblk -b                       # 以字节为单位
lsblk -J                       # JSON
lsblk -p                       # 显示完整设备路径 /dev/sda
lsblk -S                       # SCSI/SATA 设备信息
```

``` text
NAME        MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda           8:0    0 931.5G  0 disk
├─sda1        8:1    0   512M  0 part /boot/efi
├─sda2        8:2    0   100G  0 part /
└─sda3        8:3    0 831.0G  0 part
  └─vg0-data 253:0   0   800G  0 lvm  /data
nvme0n1     259:0    0 476.9G  0 disk
```

| 列           | 含义                                                   |
| ----------- | ---------------------------------------------------- |
| NAME        | 设备名，树形显示层次：磁盘 → 分区 → LVM/加密/RAID 设备                  |
| MAJ:MIN     | 主、次设备号                                               |
| RM          | 是否可移动设备（U 盘为 1）                                      |
| SIZE / RO   | 容量 / 是否只读                                            |
| TYPE        | `disk` 磁盘、`part` 分区、`lvm` 逻辑卷、`crypt` 加密设备、`raid1` 等 |
| MOUNTPOINTS | 挂载点                                                  |
| ROTA        | 1 为旋转盘（HDD），0 为 SSD                                  |

`lsblk -d -o NAME,ROTA,SIZE,MODEL` 可快速分辨 SSD 与 HDD。lsblk 能显示层次结构，把
[fdisk
parted](0259_Tools_OS_fdisk.md)、[LVM](0131_Linux_LVM.md)、[LUKS](0264_FileSystem_LUKS.md)、[RAID](0262_FileSystem_RAID.md)
串在一起，是理解磁盘布局的最佳工具。

## 三者的数据来源

``` mermaid
flowchart LR
    A["/proc/cpuinfo 与 /sys/devices/system/cpu"] --> L1[lscpu]
    B["/sys/devices/system/memory"] --> L2[lsmem]
    C["/sys/block 与 udev 数据库"] --> L3[lsblk]
```

图中：

  - 三个命令都不是直接访问硬件，而是读取内核导出的虚拟文件，因此速度快、无需 root。
  - 内核导出的信息反映的是**操作系统看到的视图**：在虚拟机或容器里看到的是虚拟化后的 CPU 和内存，不是物理机的真实配置。
  - 详情见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

## 常见问题

1.  **`lscpu` 显示的 CPU(s) 比实际少**：BIOS 关闭了超线程，或系统/容器限制了可见的 CPU（cgroup
    cpuset）。
2.  **看不到内存条详细信息**：用 `dmidecode`（需 root）。
3.  **`lsblk` 看不到新插的盘**：确认内核识别（`dmesg`，见
    [dmesg](0277_Tools_OS_dmesg.md)），热插拔磁盘可能需要重新扫描 SCSI。
4.  **容器内的结果**：看到的是宿主机或被限制后的资源。
5.  **想得到全部硬件概览**：`sudo lshw -short`，或 [lspci
    lsusb](0282_Tools_OS_lspci.md)、[sensors
    温度](0284_Tools_OS_sensors.md)。

## 相关文章

  - [硬件信息](0068_Tools_OS_HardwareInfo.md)
  - [OS 工具总览](0122_Tools_OS.md)
  - [lspci lsusb](0282_Tools_OS_lspci.md)
  - [fdisk parted](0259_Tools_OS_fdisk.md)
