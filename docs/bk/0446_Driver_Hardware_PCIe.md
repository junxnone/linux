-----

| Title     | Driver Hardware PCIe                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:21:54Z`                               |
| Updated @ | `2026-11-30T03:21:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/446) |

-----

# PCIe

**PCIe（PCI Express）**是现代 PC/服务器的主力高速互连：显卡、NVMe SSD、网卡、AI 加速卡都通过它连接
CPU。它是**点对点串行链路**（每条 lane 一对差分信号收、一对发），可组合
x1/x4/x8/x16，带宽按代数翻倍。软件上，它**保持了旧 PCI
的配置空间与枚举模型**，所以驱动编写方式大体不变。设备/驱动匹配见 [总线 设备
驱动](0436_Driver_Model_Bus.md)，工具 `lspci` 见
[lspci](0282_Tools_OS_lspci.md)。

## 拓扑与带宽

``` mermaid
flowchart TD
    A["CPU 与 内存"] --> B["Root Complex 根复合体"]
    B --> C["Root Port 0 直连显卡 x16"]
    B --> D["Root Port 1 直连 NVMe x4"]
    B --> E["Root Port 2 连 Switch 交换器"]
    E --> F["下游端口 网卡 x8"]
    E --> G["下游端口 另一设备 x1"]
    B --> H["芯片组 PCH 经 DMI"]
```

图中：

  - \*\*Root Complex（根复合体）\*\*集成在 CPU/芯片组内，是主机与 PCIe 的桥；每个 **Root Port**
    引出一条链路。
  - \*\*Switch（交换器）\*\*把一个上游端口扩展为多个下游端口；设备可直连或经交换器。
  - 每条链路独立协商**代数**（Gen3/4/5）和**宽度**（x1…x16）。

| 代数   | 每 lane 速率 | 编码          | x4 单向近似带宽   | x16 单向近似带宽  |
| ---- | --------- | ----------- | ----------- | ----------- |
| Gen3 | 8 GT/s    | 128b/130b   | 约 3.9 GB/s  | 约 15.8 GB/s |
| Gen4 | 16 GT/s   | 128b/130b   | 约 7.9 GB/s  | 约 31.5 GB/s |
| Gen5 | 32 GT/s   | 128b/130b   | 约 15.8 GB/s | 约 63 GB/s   |
| Gen6 | 64 GT/s   | PAM4 + FLIT | 约 31.5 GB/s | 约 126 GB/s  |

表中 GT/s 为每秒传输次数；带宽为理论单向值，实际约 80–90%。设备协商到比最大值低的速度/宽度是常见性能问题，下文有检测方法。

## 配置空间与 BAR

每个功能（**B:D.F**，总线:设备.功能，如 `00:02.0`）有 256 B（PCI）/4 KiB（PCIe
扩展）的**配置空间**：

| 区域              | 内容                                                            |
| --------------- | ------------------------------------------------------------- |
| 头部（0x00–0x3F）   | **Vendor ID / Device ID**、Class Code、命令/状态寄存器、**BAR0–5**、中断引脚 |
| Capabilities 链表 | 电源管理、**MSI/MSI-X**、PCIe 能力（链路速度/宽度）、AER、SR-IOV                |
| 扩展能力（0x100+）    | AER（高级错误报告）、SR-IOV、ATS 等                                      |

**BAR（Base Address Register）**描述设备暴露的**内存/IO 区域**（寄存器区、显存窗口）：固件/内核枚举时写入全
1 读回得出大小，分配物理地址后回写，驱动用 `pci_iomap` 映射访问。

## 驱动示例

``` c
#include <linux/pci.h>

static const struct pci_device_id ids[] = { { PCI_DEVICE(0x8086, 0x1234) }, { } };
MODULE_DEVICE_TABLE(pci, ids);

static int my_probe(struct pci_dev *pdev, const struct pci_device_id *id)
{
    int ret = pcim_enable_device(pdev);                    // 启用设备（托管）
    if (ret) return ret;
    pci_set_master(pdev);                                   // 允许设备做 DMA 主控
    ret = dma_set_mask_and_coherent(&pdev->dev, DMA_BIT_MASK(64));   // 见 DMA 文章
    if (ret) return ret;

    void __iomem *base = pcim_iomap_region(pdev, 0, "mypci");        // 映射 BAR0（6.x）
    if (IS_ERR(base)) return PTR_ERR(base);

    int n = pci_alloc_irq_vectors(pdev, 1, 4, PCI_IRQ_MSIX | PCI_IRQ_MSI);   // 申请 MSI-X
    if (n < 0) return n;
    ret = devm_request_irq(&pdev->dev, pci_irq_vector(pdev, 0), my_isr, 0, "mypci", pdev);
    pci_set_drvdata(pdev, base);
    return ret;
}
static struct pci_driver drv = { .name = "mypci", .id_table = ids, .probe = my_probe, .remove = my_remove };
module_pci_driver(drv);
```

要点：`pci_set_master` 之后设备才能发起 DMA；DMA 见
[DMA](0442_Driver_Hardware_DMA.md)，中断（尤其 MSI-X 多队列）见
[中断处理](0441_Driver_Hardware_IRQ.md)。

## 查看与调试

``` bash
lspci -tv                                    # 树形拓扑
lspci -nnk                                   # 设备、ID（[8086:1234]）、内核驱动
sudo lspci -vv -s 03:00.0 | grep -E 'LnkCap|LnkSta|Region|MSI|Kernel driver'
#   LnkCap: Speed 16GT/s, Width x4       ← 设备最大能力
#   LnkSta: Speed 8GT/s (downgraded), Width x4   ← 当前协商结果（降速了！）
ls /sys/bus/pci/devices/0000:03:00.0/        # vendor device class resource0 current_link_speed ...
cat /sys/bus/pci/devices/0000:03:00.0/current_link_speed
cat /sys/bus/pci/devices/0000:03:00.0/max_link_width
sudo setpci -s 03:00.0 COMMAND               # 读写配置寄存器（谨慎）
echo 1 | sudo tee /sys/bus/pci/devices/0000:03:00.0/remove      # 逻辑移除
echo 1 | sudo tee /sys/bus/pci/rescan                            # 重新扫描
echo 1 | sudo tee /sys/bus/pci/devices/0000:03:00.0/reset        # 功能级复位
```

`LnkSta` 与 `LnkCap` 不一致（`downgraded`）表示链路**降速或降宽**：插槽/线缆/信号质量、BIOS
设置、省电状态（ASPM）都可能原因。

## 电源、热插拔与错误

| 特性              | 说明                                                                                                |
| --------------- | ------------------------------------------------------------------------------------------------- |
| **ASPM**        | 链路低功耗状态 L0s/L1/L1.2，省电但有唤醒延迟；`pcie_aspm=off` 排障，见 [电源管理](0448_Driver_Hardware_PowerManagement.md) |
| **热插拔**         | Thunderbolt/U.2/OCuLink 外接；`pciehp` 驱动                                                            |
| **AER**（高级错误报告） | 链路错误（`Corrected error`、`Uncorrectable`）上报，在 dmesg 中搜索 AER 观察，需 `CONFIG_PCIEAER`                   |
| **SR-IOV**      | 一个物理网卡分出多个虚拟功能（VF）给虚拟机，见 [KVM](0298_Linux_Virtualization_KVM.md)                                  |
| **VFIO 直通**     | 把设备交给 `vfio-pci`，在虚拟机里直接使用显卡/网卡                                                                   |

``` bash
sudo dmesg -T | grep -iE 'aer|pcieport|AER:|corrected|bandwidth'      # 见 dmesg 文章
cat /sys/bus/pci/devices/0000:03:00.0/sriov_totalvfs 2>/dev/null
echo 4 | sudo tee /sys/class/net/eth0/device/sriov_numvfs             # 创建 4 个 VF
```

## 常见问题

1.  **NVMe/显卡速度只有一半**：`lspci -vv` 看 `LnkSta`，降到 Gen3 或 x1；换插槽、检查
    BIOS、CPU 通道分配（部分插槽共享带宽）。
2.  **设备没出现在 `lspci`**：电源/接触；BIOS 屏蔽；`echo 1 >
    /sys/bus/pci/rescan`；固件资源不足（Above 4G Decoding）。
3.  **`BAR ... can't assign; no space`**：固件分配的 MMIO 窗口不足，开启 Above
    4G/Resizable BAR 或内核 `pci=realloc`。
4.  **设备"掉线"**：AER 报错、过热、供电不足；看 `dmesg`。
5.  **`Unsupported Request` 错误**：访问了不存在的寄存器/功能。
6.  **PCI 与 PCIe 的区别**：PCI 是并行共享总线；PCIe 是串行点对点，软件模型兼容。

## 相关文章

  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [中断处理](0441_Driver_Hardware_IRQ.md)
  - [lspci](0282_Tools_OS_lspci.md)
