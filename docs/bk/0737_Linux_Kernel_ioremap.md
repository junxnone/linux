-----

| Title     | Linux Kernel ioremap                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:02Z`                               |
| Updated @ | `2026-12-07T03:55:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/737) |

-----

# ioremap 与 MMIO

硬件寄存器通过**内存映射 I/O（MMIO）**暴露：CPU
用普通的读写指令访问某段**物理地址**，实际读写的是设备寄存器。内核/驱动不能直接把物理地址当指针用，要用
**`ioremap`** 建立到内核虚拟地址的映射，并通过 **`readl/writel`** 访问。硬件接口见
[PCIe](https://junxnone.github.io/xwiki/#/0342_Hardware_PCIe)。

## 基本流程

``` mermaid
flowchart LR
    A["设备树 或 PCI BAR 提供 物理地址 区间"] --> B["request_mem_region 声明独占"]
    B --> C["ioremap 映射到内核虚拟地址 uncached 或 device 属性"]
    C --> D["readl writel 访问寄存器 带屏障"]
    D --> E["iounmap release_mem_region"]
```

图中：映射时页表属性为**非缓存（Device/UC）**，确保每次访问都真正到达设备，不被 CPU 缓存或合并。

## 驱动示例

``` c
#include <linux/io.h>
#define REG_CTRL  0x00
#define REG_STAT  0x04

struct mydev { void __iomem *base; };

static int mydev_probe(struct platform_device *pdev) {
    struct mydev *d = devm_kzalloc(&pdev->dev, sizeof(*d), GFP_KERNEL);
    struct resource *res = platform_get_resource(pdev, IORESOURCE_MEM, 0);
    d->base = devm_ioremap_resource(&pdev->dev, res);       // 自动 request + ioremap，随设备卸载自动释放
    if (IS_ERR(d->base)) return PTR_ERR(d->base);

    writel(0x1, d->base + REG_CTRL);                         // 写 32 位寄存器
    u32 s = readl(d->base + REG_STAT);                       // 读
    return 0;
}
```

PCI 驱动用 `pcim_iomap()`、`pci_iomap(pdev, bar, 0)`，见 [platform
驱动](0437_Driver_Model_Platform.md)。

## 访问函数

| 函数                             | 说明                                 |
| ------------------------------ | ---------------------------------- |
| `readb/readw/readl/readq`      | 读 8/16/32/64 位，带必要屏障，保证与其他访问有序     |
| `writeb/...`                   | 写                                  |
| `readl_relaxed/writel_relaxed` | **无内存屏障**，性能更好，需自行加 `wmb()`/`mb()` |
| `ioread32/iowrite32`           | 可同时用于 I/O 端口与 MMIO（`ioport_map`）   |
| `memcpy_fromio/memcpy_toio`    | 批量拷贝                               |
| `ioread32_rep`                 | 重复读 FIFO                           |
| `ioremap_wc`                   | **写合并**，用于显存/帧缓冲，提升突发写吞吐           |
| `ioremap_cache`                | 可缓存（少用，如固件 ROM）                    |

**不要**直接解引用 `__iomem` 指针（`*(u32 *)base`），应使用访问函数（sparse 会警告，见 [sparse 与
Coccinelle](0862_Linux_Debug_SparseCoccinelle.md)）。

## 内存屏障与顺序

``` c
writel(data, base + REG_DATA);      // 写数据
wmb();                               // 确保数据写入先于启动命令（对 writel_relaxed）
writel(1, base + REG_START);        // 启动
(void)readl(base + REG_STAT);       // 读回：保证之前 posted write 已到达设备（PCI 的 posted write 刷新）
```

PCIe 的**写入是 posted 的**（不等确认），"读回"是强制写到达设备的惯用法。顺序问题见
[原子操作与内存屏障](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)、[内核内存模型
LKMM](0764_Linux_Kernel_LKMM.md)。

## 用户态访问 MMIO

``` bash
sudo devmem2 0xfed40000 w                 # 读物理地址（调试，危险）
sudo busybox devmem 0x12340000 32 0x1     # 写
sudo cat /proc/iomem | head -30           # 物理地址空间布局
sudo cat /proc/ioports
```

`/dev/mem` 受 `CONFIG_STRICT_DEVMEM` 限制，Secure Boot/lockdown 下禁用，见
[lockdown 模式](0776_Linux_Kernel_Lockdown.md)；正式方案用 **UIO/VFIO**，见
[用户态驱动](0423_Driver_Userspace.md)。

## 常见问题

| 现象                       | 原因                                                        |
| ------------------------ | --------------------------------------------------------- |
| `ioremap` 返回 NULL / 区域冲突 | 与其他驱动重叠；先 `request_mem_region`；`/proc/iomem` 查占用          |
| 读到全 `0xFFFFFFFF`         | PCIe 设备掉线/电源关闭、未使能 BAR（`pci_enable_device`）               |
| 写不生效/乱序                  | 缺少屏障；posted write 未刷新                                     |
| 系统挂死                     | 访问未供电/未时钟的外设（需先开 [clk 子系统](0818_Linux_Driver_Clk.md)、电源）  |
| 在虚拟机中 MMIO 很慢            | 每次访问触发 VM exit，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md) |

## Reference

  - [内核文档
    io\_mapping](https://docs.kernel.org/driver-api/io-mapping.html)
  - 《Linux Device Drivers》第 9 章
