-----

| Title     | Driver Userspace                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:03Z`                               |
| Updated @ | `2026-11-30T03:10:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/423) |

-----

# 用户态驱动

不是所有驱动都必须写在内核里。**用户态驱动（userspace
driver）**让普通进程直接操作硬件：把设备**寄存器映射到进程地址空间**、通过**文件描述符接收中断**、必要时借助
**IOMMU** 做安全的 DMA。优点是**开发调试方便**（gdb、不会 panic
系统）、崩溃只影响进程、可用任意语言/库；代价是**延迟与特权**考虑，以及中断/DMA
需要内核提供的**框架接口**。驱动类型见 [字符设备 块设备 网络设备](0422_Driver_Types.md)。

## 为什么用用户态驱动

| 优势       | 说明                                                                                                                                     |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 安全稳定     | 驱动 bug 只让进程崩溃，不会 oops/panic 整个系统，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md)                                                        |
| 开发效率     | 用 gdb/valgrind/ASan 调试，快速迭代，无需重启/加载模块                                                                                                  |
| 许可灵活     | 不受内核 GPL 约束（闭源驱动可放用户态）                                                                                                                 |
| 极致性能（轮询） | 绕过内核协议栈与上下文切换：DPDK、SPDK 以**轮询**取代中断，百万 IOPS/千万 PPS，见 [NVMe](0396_Linux_Kernel_NVMe.md)、[网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md) |
| 易于维护     | 不依赖内核版本的内部 API（ABI 稳定的 UIO/VFIO 接口）                                                                                                    |

| 限制          | 说明                                                                                         |
| ----------- | ------------------------------------------------------------------------------------------ |
| 需要内核框架辅助    | 中断、DMA、IOMMU 仍要靠内核提供的 UIO/VFIO 等通用驱动                                                       |
| 中断处理延迟      | 内核中断→唤醒用户进程（上下文切换），比内核内处理慢；高性能方案改轮询并占满 CPU                                                 |
| 不能直接共享内核子系统 | 无法让设备出现为标准的 `eth0`/`/dev/sda`（除非用 AF\_XDP、ublk、FUSE 等桥接）                                   |
| 权限          | 需要 root 或特定设备权限/capabilities，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md) |

## 主要机制

``` mermaid
flowchart TD
    A["用户态驱动进程"] --> B["UIO：/dev/uioX mmap 寄存器 read 等待中断 简单 无 DMA 保护"]
    A --> C["VFIO：IOMMU 隔离 DMA 安全 设备直通 DPDK QEMU"]
    A --> D["设备专用接口：i2c-dev spidev gpiochip libusb hidraw"]
    A --> E["FUSE CUSE ublk：用户态实现文件系统 字符设备 块设备"]
    A --> F["/dev/mem /dev/port：直接访问物理内存 端口 危险 仅调试"]
```

图中：

  - 不同需求选用不同接口：简单设备用 UIO，需要安全 DMA/直通用 VFIO，常见总线外设用现成的字符设备接口，文件系统/块设备用
    FUSE/ublk。

### 1\. UIO（Userspace I/O）

内核提供一个**极小的内核驱动**（`uio_pdrv_genirq`、`uio_pci_generic`），负责：声明设备的内存区域、注册中断，并暴露
`/dev/uioX`：

``` c
int fd = open("/dev/uio0", O_RDWR);
void *regs = mmap(NULL, 0x1000, PROT_READ|PROT_WRITE, MAP_SHARED, fd, 0 * getpagesize());   // 第 N 块内存用偏移 N*pagesize 选择
volatile uint32_t *ctrl = regs;
*ctrl = 1;                                    // 直接读写设备寄存器（用 volatile + 必要屏障）

uint32_t irq_count;
read(fd, &irq_count, 4);                       // 阻塞等待中断，返回累计中断次数
uint32_t one = 1; write(fd, &one, 4);          // 重新使能中断
```

要点：

  - `mmap`
    偏移按**页数**选择内存区域（map0、map1…），`/sys/class/uio/uio0/maps/map0/{addr,size,name}`
    给出信息。
  - **中断**：内核处理函数只屏蔽中断并唤醒 `read`；用户程序处理后再 `write(fd, 1)` 重新使能，见
    [硬中断与软中断](0377_Linux_Kernel_IRQ.md)。
  - **没有 IOMMU 保护**：用户态能让设备 DMA 到任意物理内存，**不安全**（只用于受信环境、无 DMA 的简单设备）。
  - 设备树绑定示例：`compatible = "generic-uio"`；`echo "vendor device" >
    /sys/bus/pci/drivers/uio_pci_generic/new_id`。

<!-- end list -->

``` bash
ls /sys/class/uio/; cat /sys/class/uio/uio0/name
sudo modprobe uio_pci_generic          # 见 insmod rmmod modprobe
```

### 2\. VFIO（Virtual Function I/O）

VFIO 是**现代、安全**的用户态设备访问框架，依赖 **IOMMU**（Intel VT-d/AMD-Vi）：

  - 把设备（或其 IOMMU 组）**绑定到 `vfio-pci` 驱动**，用户态通过 `/dev/vfio/<group>` 获取设备；
  - 用户态通过 VFIO 的 `ioctl` 把自己的内存区域**映射到设备的 IOMMU 地址空间（IOVA）**，设备 DMA
    **只能访问被映射的区域**——即使驱动有 bug 或恶意，也无法破坏其他内存；
  - 支持 MSI/MSI-X 中断通过 `eventfd` 通知用户态，BAR 空间 `mmap`。

<!-- end list -->

``` bash
# 启用 IOMMU：启动参数 intel_iommu=on iommu=pt（见 内核启动参数）
lspci -nn | grep -i nvidia                       # 找到设备 ID，见 lspci lsusb
sudo modprobe vfio-pci
echo "10de 2204" | sudo tee /sys/bus/pci/drivers/vfio-pci/new_id     # 让 vfio-pci 认领该设备
ls -l /dev/vfio/                                  # 每个 IOMMU group 一个节点
find /sys/kernel/iommu_groups/ -type l | head     # IOMMU 分组
```

用途：**虚拟机设备直通**（QEMU/KVM 把物理 GPU/NIC/NVMe 交给客户机，见 [KVM 与
QEMU](0298_Linux_Virtualization_KVM.md)）、**DPDK/SPDK**（用户态网卡/NVMe
驱动）、用户态 FPGA/加速卡驱动。

### 3\. 总线外设的通用接口

多数常见总线都提供**标准的字符设备接口**，无需写内核驱动：

| 接口                             | 设备              | 用法                                                                     |
| ------------------------------ | --------------- | ---------------------------------------------------------------------- |
| `/dev/i2c-N`（i2c-dev）          | I2C 设备          | `ioctl(I2C_SLAVE)` + `read/write`，见 [I2C](0443_Driver_Hardware_I2C.md) |
| `/dev/spidevB.C`               | SPI 设备          | `ioctl(SPI_IOC_MESSAGE)`，见 [SPI](0444_Driver_Hardware_SPI.md)          |
| `/dev/gpiochipN`               | GPIO            | libgpiod 的 v2 字符设备 ABI，见 [GPIO](0445_Driver_Hardware_GPIO.md)          |
| libusb / `usbfs`               | USB 设备          | 用户态直接收发 USB 传输，见 [USB 驱动](0447_Driver_Hardware_USB.md)                 |
| `hidraw`、`uinput`、`evdev`      | HID、虚拟输入        | 用户态处理输入设备                                                              |
| `/dev/ttyUSB*` + libserialport | USB 串口          |                                                                        |
| sysfs 属性                       | 简单控制（LED、风扇、背光） | `echo 1 > /sys/class/leds/...`                                         |

### 4\. 文件系统与块设备的用户态实现

| 技术             | 说明                                                                                                                            |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **FUSE**       | 在用户态实现文件系统：内核 FUSE 模块把 VFS 请求通过 `/dev/fuse` 转给用户进程（sshfs、ntfs-3g、s3fs、rclone mount、Gluster），见 [VFS](0391_Linux_Kernel_VFS.md) |
| **CUSE**       | 用户态实现字符设备                                                                                                                     |
| **ublk**（6.0+） | 用户态实现块设备（基于 io\_uring），见 [io\_uring](0402_Linux_Kernel_Network_iouring.md)                                                    |
| **AF\_XDP**    | 用户态直接收发网卡包（零拷贝），见 [网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md)                                                             |
| **vhost-user** | 虚拟化中 virtio 设备由用户态进程实现（DPDK、SPDK）                                                                                             |

### 5\. /dev/mem（不推荐）

``` bash
sudo busybox devmem 0xfed40000 32           # 读物理地址 0xfed40000 的 32 位寄存器
sudo busybox devmem 0xfed40000 32 0x1       # 写
```

直接读写物理内存/寄存器，**极其危险**（能破坏内核/硬件），多数内核默认 `CONFIG_STRICT_DEVMEM` 只允许访问非 RAM
的 I/O 区域，Secure Boot/lockdown 下禁用，见
[内核加固](0417_Linux_Kernel_Security_Hardening.md)。仅用于**调试/硬件
bring-up**。

## DPDK 的思路（用户态高性能网络）

  - 把网卡绑定到 `vfio-pci`，进程直接映射网卡 BAR 与 DMA 描述符环；
  - **轮询模式驱动（PMD）**：专用 CPU 核心不停轮询接收环，**无中断、无系统调用、无 skb**，大页（见
    [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)）提供物理连续缓冲；
  - 代价：占满 CPU 核、绕过内核协议栈（需自己实现 TCP/IP 或使用 DPDK 的栈）、失去 netfilter/tcpdump
    等内核能力。

## 选择指南

| 需求                                  | 建议                                            |
| ----------------------------------- | --------------------------------------------- |
| 读写 I2C/SPI/GPIO 传感器                 | 直接用 `i2c-dev`/`spidev`/`libgpiod`，无需写驱动       |
| 简单 PCIe/平台设备（无 DMA 或可信）             | UIO                                           |
| 需要 DMA 且安全、设备直通、高性能 I/O             | **VFIO**                                      |
| 自己实现文件系统/块设备                        | FUSE / ublk                                   |
| 极致网络/存储性能                           | DPDK/SPDK（VFIO）、AF\_XDP                       |
| 需要被系统标准子系统管理（网卡接入协议栈、磁盘挂载、V4L2 摄像头） | 写内核驱动，见 [最小内核模块](0424_Driver_Module_Hello.md) |

## 常见问题

1.  **UIO 设备被多个进程同时用**：不支持并发控制，应用自己保证独占。
2.  **VFIO 绑定后原驱动不可用**：设备被 `vfio-pci` 独占，需先 `unbind`
    原驱动：`echo 0000:01:00.0 >
    /sys/bus/pci/drivers/nvidia/unbind`，见 [lspci
    lsusb](0282_Tools_OS_lspci.md)。
3.  **VFIO 提示 `group is not viable`**：IOMMU 组内还有其他设备被内核驱动占用，需要一并绑定或使用
    ACS 补丁（谨慎）。
4.  **用户态驱动在 VM 里不工作**：需要虚拟 IOMMU（vIOMMU）或 `noiommu` 模式。
5.  **mmap 寄存器的读写顺序问题**：编译器/CPU 重排序，需 `volatile` 与内存屏障，见
    [原子操作与内存屏障](0409_Linux_Kernel_Sync_Atomic.md)。

## 相关文章

  - [字符设备 块设备 网络设备](0422_Driver_Types.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)
