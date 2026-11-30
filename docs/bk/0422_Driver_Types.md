-----

| Title     | Driver Types                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:39Z`                               |
| Updated @ | `2026-11-30T02:49:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/422) |

-----

# 字符设备 块设备 网络设备

Linux
内核把设备分为三大类：**字符设备**、**块设备**、**网络设备**。它们对用户空间呈现的接口、访问语义和内核里的驱动框架都不同。理解这个分类，是学习驱动开发的起点。驱动整体见
[驱动概览](0005_Driver.md)，设备模型见 [kobject 与
sysfs](0435_Driver_Model_kobject.md)。

## 三类设备对比

| 对比     | 字符设备（char）                                   | 块设备（block）                                                       | 网络设备（net）                                                   |
| ------ | -------------------------------------------- | ---------------------------------------------------------------- | ----------------------------------------------------------- |
| 数据单位   | **字节流**（顺序，无缓冲或自己缓冲）                         | **固定大小的块**（扇区，可随机寻址）                                             | **数据包（帧）**                                                  |
| 访问方式   | `read/write/ioctl/mmap`，通常**顺序**             | 随机读写，经**页缓存**与块层，见 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md) | **套接字**（`socket/send/recv`），**没有 /dev 节点**                  |
| 设备节点   | `/dev/ttyS0`、`/dev/null`、`/dev/input/event0` | `/dev/sda`、`/dev/nvme0n1`、`/dev/loop0`                           | 无（`ip link` 里的 `eth0`、`lo`）                                 |
| 缓冲     | 驱动自己决定                                       | 内核页缓存/缓冲区缓存                                                      | `sk_buff` 队列，见 [sk\_buff](0398_Linux_Kernel_Network_SKB.md) |
| 典型设备   | 串口、键盘鼠标、终端、传感器、GPIO、摄像头、`/dev/random`、声卡     | 硬盘、SSD、U 盘、光盘、RAM 盘、device mapper                                | 以太网卡、Wi-Fi、回环、`veth`、网桥、隧道                                  |
| 驱动注册   | `cdev` / `misc`                              | `gendisk` + `blk-mq`                                             | `register_netdev` + `net_device_ops`                        |
| 文件系统挂载 | 否                                            | **可以**（格式化后挂载）                                                   | 否                                                           |

``` mermaid
flowchart TD
    A["应用程序"] --> B["系统调用 open read write ioctl mmap"]
    A --> S["socket 系统调用"]
    B --> C["字符设备驱动 file_operations"]
    B --> F["文件系统 VFS 页缓存"] --> D["块层 request queue"] --> E["块设备驱动 gendisk"]
    S --> N["协议栈 TCP IP"] --> ND["网络设备驱动 net_device"]
    C --> HW["硬件"]
    E --> HW
    ND --> HW
```

图中：

  - 字符设备由**驱动直接实现** `file_operations`，用户 `read/write`
    直达驱动；块设备通常**经文件系统/页缓存**，或直接以裸设备方式访问（`dd
    if=/dev/sda`）；网络设备**不通过文件系统**，而是通过协议栈与套接字。
  - 三类都通向硬件，但**中间层不同**，决定了各自的驱动框架。

## 设备号与设备节点

字符/块设备在 `/dev` 下有**设备节点（device node）**，用 \*\*主设备号（major）+
次设备号（minor）\*\*标识：

``` bash
ls -l /dev/null /dev/sda /dev/sda1 /dev/ttyS0 /dev/nvme0n1
# crw-rw-rw- 1 root root     1,  3 ... /dev/null          c = 字符设备，主 1 次 3
# brw-rw---- 1 root disk     8,  0 ... /dev/sda           b = 块设备，主 8（SCSI 磁盘）次 0
# brw-rw---- 1 root disk     8,  1 ... /dev/sda1          第 1 个分区
# crw-rw---- 1 root dialout  4, 64 ... /dev/ttyS0
cat /proc/devices                                          # 已注册的主设备号：Character devices / Block devices
ls -l /sys/dev/char /sys/dev/block | head                  # 设备号 → sysfs 路径
stat -c '%t:%T' /dev/sda                                    # 十六进制 major:minor
```

| 含义       | 说明                                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------------ |
| **主设备号** | 标识**驱动**（哪个驱动负责这类设备）：1=内存设备（null/zero/random）、4=tty、8=SCSI/SATA 磁盘、259=NVMe 等；许多现代设备**动态分配**主设备号             |
| **次设备号** | 标识该驱动管理的**具体设备**（第几个磁盘、第几个分区、第几个串口）                                                                          |
| `dev_t`  | 内核用一个 32 位整数同时表示两者（12 位主 + 20 位次），宏 `MAJOR()`、`MINOR()`、`MKDEV()`                                            |
| 节点创建     | 现代系统由 **devtmpfs + udev** 在设备出现时自动创建 `/dev` 节点并设置权限/符号链接，见 [udev 规则](0438_Driver_Model_udev.md)；也可手动 `mknod` |

``` bash
sudo mknod /dev/mydev c 240 0           # 手动创建字符设备节点（主 240 次 0）；需要 CAP_MKNOD，见 capabilities 文章
sudo mknod /dev/myblk b 7 100           # 块设备节点
```

## 字符设备

最简单、最通用：像文件一样读写字节流。驱动实现
[file\_operations](0429_Driver_Char_FileOperations.md)：

``` c
static const struct file_operations my_fops = {
    .owner          = THIS_MODULE,
    .open           = my_open,
    .release        = my_release,
    .read           = my_read,
    .write          = my_write,
    .unlocked_ioctl = my_ioctl,
    .mmap           = my_mmap,
    .poll           = my_poll,
};
// 注册：alloc_chrdev_region() + cdev_init() + cdev_add()，见 cdev 与设备号
```

用户态：`open("/dev/mydev")`、`read/write`、`ioctl` 发控制命令、`mmap`
映射设备内存、`poll/epoll` 等待就绪，见
[ioctl](0431_Driver_Char_ioctl.md)、[poll 与
select](0433_Driver_Char_poll.md)、[mmap 驱动](0434_Driver_Char_mmap.md)。

**misc 设备**是简化的字符设备（固定主设备号 10，由 `misc_register`
注册，次设备号动态），适合只需要少量接口的小驱动（`/dev/kvm`、`/dev/fuse`、`/dev/uinput`）。

**tty/终端**是特殊的字符设备（有行规程、波特率、流控），`/dev/ttyS*`（串口）、`/dev/ttyUSB*`、`/dev/pts/*`（伪终端），见
[终端与 Shell](0198_Tools_Shell_Terminal.md)。

## 块设备

以**扇区（512 B）/块**为单位的随机访问，通常承载**文件系统**。驱动不直接实现 `read/write`，而是：

  - 注册 `gendisk`（磁盘）与 `block_device_operations`，并创建 **blk-mq 请求队列**；
  - 块层把上层 `bio` 变成 **request**，调用驱动的 `queue_rq()` 执行；
  - 读写数据经过**页缓存**，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)；`O_DIRECT` 可绕过。

<!-- end list -->

``` bash
lsblk                                                  # 块设备与分区树
cat /sys/block/sda/size                                # 扇区数
cat /proc/partitions                                   # 主/次设备号、块数、名字
sudo blockdev --getsize64 /dev/sda; sudo blockdev --getbsz /dev/sda
sudo hexdump -C -n 512 /dev/sda | head                 # 直接读磁盘首扇区（MBR/GPT），见 fdisk parted
```

块设备可以**堆叠**：loop、device mapper、md RAID、加密、LVM，见 [device
mapper](0397_Linux_Kernel_DeviceMapper.md)、[NVMe](0396_Linux_Kernel_NVMe.md)、[LVM](0131_Linux_LVM.md)。

## 网络设备

网络设备**没有设备节点**，由 `ip link`、`ethtool`、`ifconfig` 管理，通过**套接字**使用：

``` bash
ip link show                                           # lo eth0 wlan0 docker0 veth...
cat /sys/class/net/eth0/address                        # sysfs 属性，见 proc 与 sys 文件系统
ls /sys/class/net/
```

驱动实现 `net_device_ops`（`ndo_open`、`ndo_start_xmit`、…）并
`register_netdev()`；收包通过 NAPI，见 [网络设备与
NAPI](0403_Linux_Kernel_Network_NAPI.md)。虚拟网络设备（`veth`、`bridge`、`tun/tap`、`vxlan`、`bond`）也是
`net_device`，但没有物理硬件，见 [Docker
网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)。

## 其他"设备"形态

| 形态                                                                         | 说明                                                                                                                                 |
| -------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 伪设备（字符）                                                                    | `/dev/null`、`/dev/zero`、`/dev/full`、`/dev/random`、`/dev/urandom`、`/dev/mem`、`/dev/kmsg`，由内核直接实现，无硬件                                |
| `/dev/tty*`、`/dev/pts/*`                                                   | 终端设备                                                                                                                               |
| `/dev/input/event*`、`/dev/fb0`、`/dev/dri/card0`、`/dev/video0`、`/dev/snd/*` | 输入、帧缓冲、显卡、摄像头、声卡，见 [V4L2 框架](0450_Driver_Media_V4L2.md)、[DRM 与 KMS](0453_Driver_Media_DRM.md)、[ALSA 音频](0454_Driver_Media_ALSA.md) |
| `/dev/i2c-*`、`/dev/spidev*`、`/dev/gpiochip*`                               | 总线与 GPIO 的用户态接口，见 [I2C](0443_Driver_Hardware_I2C.md)、[SPI](0444_Driver_Hardware_SPI.md)、[GPIO](0445_Driver_Hardware_GPIO.md)       |
| `/dev/uio*`、`/dev/vfio/*`                                                  | 用户态驱动接口，见 [用户态驱动](0423_Driver_Userspace.md)                                                                                        |
| 无 `/dev` 的"设备"                                                             | 网络设备、InfiniBand verbs、部分内核对象仅通过 sysfs/netlink 暴露                                                                                   |

## 驱动与设备的匹配

设备（硬件/虚拟）被总线发现后，与**驱动**匹配并 `probe`，创建上述接口：

``` mermaid
flowchart LR
    BUS["总线 PCI USB platform I2C 发现设备"] --> M["设备模型：按 ID 设备树 ACPI 匹配驱动"]
    M --> P["驱动 probe：初始化硬件 注册 字符 块 网络 接口"]
    P --> U["udev 创建 /dev 节点 或 ip link 出现接口"]
```

图中：设备模型见 [总线 设备 驱动](0436_Driver_Model_Bus.md)、[platform
驱动](0437_Driver_Model_Platform.md)；用户态看到节点出现依赖 [udev
规则](0438_Driver_Model_udev.md)。

## 常见问题

1.  **`/dev/sda` 与 `/dev/sda1` 的区别**：整盘与分区，次设备号不同（整盘为 0，分区依次 1、2…）。
2.  **网卡为什么没有 `/dev/eth0`**：网络设备走套接字与协议栈，不用设备节点。
3.  **设备节点权限**：由 udev 规则/组决定（`disk`、`dialout`、`video`），见 [用户组与
    id](0205_Linux_Group.md)。
4.  **主设备号冲突**：现代驱动用动态分配（`alloc_chrdev_region`），不要硬编码。
5.  **容器里的设备**：需 `--device` 显式传入，或 cgroup device 控制器允许，见 [Docker
    基础](0295_Linux_Container_Docker.md)。
6.  **块设备的"字符"访问**：`/dev/sda` 是块设备；某些系统有原始（raw）字符节点，Linux 通过 `O_DIRECT`
    实现类似语义。

## 相关文章

  - [驱动概览](0005_Driver.md)
  - [用户态驱动](0423_Driver_Userspace.md)
  - [file\_operations](0429_Driver_Char_FileOperations.md)
  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
