-----

| Title     | Linux Driver SRIOVNIC                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:21Z`                               |
| Updated @ | `2026-12-06T04:44:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/882) |

-----

# SR-IOV 网卡驱动

[SR-IOV](0789_Linux_Virt_SRIOV.md) 让一块物理网卡虚拟出多个**VF（Virtual
Function）**。本文看**网卡驱动实现侧**：**PF 驱动**如何创建/管理 VF，**VF 驱动**如何工作，以及
**PF↔VF 的邮箱（mailbox）通信**与内核 `sriov_configure` 回调。

## 内核入口：sriov\_configure

``` c
static struct pci_driver my_pf_driver = {
    .name = "mynic", .id_table = my_ids, .probe = my_probe, .remove = my_remove,
    .sriov_configure = my_sriov_configure,         // 用户写 sysfs sriov_numvfs 时调用
};
static int my_sriov_configure(struct pci_dev *pdev, int num_vfs) {
    if (num_vfs == 0) { pci_disable_sriov(pdev); free_vf_resources(pdev); return 0; }
    alloc_vf_resources(pdev, num_vfs);              // 为每个 VF 预留队列/中断/MAC 表项
    int ret = pci_enable_sriov(pdev, num_vfs);      // 使能硬件 SR-IOV，PCI 核心创建 VF 的 pci_dev
    return ret ? ret : num_vfs;
}
```

用户操作：

``` bash
echo 4 | sudo tee /sys/class/net/enp3s0f0/device/sriov_numvfs      # 创建 4 个 VF → 触发 sriov_configure
cat /sys/class/net/enp3s0f0/device/{sriov_totalvfs,sriov_numvfs,sriov_vf_total_msix}
ls -l /sys/class/net/enp3s0f0/device/virtfn*                       # VF 的 PCI 设备链接
lspci | grep -i 'Virtual Function'
```

PCI 层面的 SR-IOV 能力、BAR 布局见 [SR-IOV](0789_Linux_Virt_SRIOV.md) 与 [VFIO 与
IOMMU](0788_Linux_Virt_VFIO.md)。

## PF 驱动职责

| 职责                        | 说明                                                                                                                                                                                              |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 资源分配                      | 把 RX/TX 队列、中断向量、MAC/VLAN 过滤条目**划分**给各 VF                                                                                                                                                        |
| **VF 配置**（`ndo_set_vf_*`） | `ndo_set_vf_mac`、`ndo_set_vf_vlan`、`ndo_set_vf_rate`（速率限制）、`ndo_set_vf_spoofchk`（防源 MAC 伪造）、`ndo_set_vf_trust`、`ndo_set_vf_link_state`、`ndo_get_vf_config`、`ndo_get_vf_stats`、`ndo_set_vf_guid` |
| **邮箱服务**                  | 接收 VF 通过**硬件邮箱/共享寄存器**发来的请求（获取 MAC、设置多播、请求队列、重置、MTU），**校验后代为配置**                                                                                                                                |
| 隔离与安全                     | **硬件强制** VF 只能访问自己的队列；PF 实施 VLAN 标签、MAC 限制、`spoofchk`，防 VF 影响他人                                                                                                                                 |
| eSwitch/switchdev         | 嵌入式交换机的规则（`devlink eswitch`、representor 设备），见下                                                                                                                                                  |
| FLR/复位                    | 响应 VF 的 FLR，重置其状态                                                                                                                                                                               |
| 迁移                        | 部分网卡支持 VFIO migration（`vfio-pci` 变种驱动：`mlx5-vfio-pci`、`ice-vfio-pci`）                                                                                                                           |

``` bash
sudo ip link set enp3s0f0 vf 0 mac 52:54:00:00:00:01 vlan 100 qos 3 spoofchk on trust off rate 1000 state enable
ip -d link show enp3s0f0                                           # vf 0 MAC ..., vlan 100, spoof checking on, link-state enable
sudo ip link set enp3s0f0 vf 0 max_tx_rate 2000 min_tx_rate 500
```

## VF 驱动（iavf / ixgbevf / mlx5 VF）

VF 看起来是**一块功能受限的 PCI 网卡**：

  - 有**自己的 BAR**、**队列**、**MSI-X**，使用独立的**VF
    驱动**（`iavf`、`ixgbevf`、`igbvf`、`ice` VF 模式、`mlx5_core` VF）。
  - **不能**配置全局属性（链路速率、PHY、全局 offload），这些由 **PF** 控制。
  - 通过**邮箱/AdminQ**向 PF 请求：`VIRTCHNL_OP_*`（Intel）如
    `GET_VF_RESOURCES`、`CONFIG_VSI_QUEUES`、`ADD_ETH_ADDR`、`CONFIG_PROMISCUOUS_MODE`、`GET_STATS`。

<!-- end list -->

``` mermaid
sequenceDiagram
    participant V as VF 驱动 在 VM 或 容器
    participant H as PF 驱动 在宿主
    participant N as 网卡 硬件
    V->>N: 写邮箱寄存器 virtchnl 请求 例如 设置 MAC
    N->>H: 邮箱中断 通知 PF
    H->>H: 校验 权限 spoofchk trust 资源限额
    H->>N: 实际编程 过滤表 队列映射
    H->>N: 写应答到邮箱
    N->>V: 应答中断
```

图中：VF 没有直接修改硬件全局状态的权限，**所有敏感操作经 PF 审批**，这是 SR-IOV 的**安全边界**所在。

## switchdev 模式（高级）

``` bash
sudo devlink dev eswitch set pci/0000:03:00.0 mode switchdev          # 从 legacy 切到 switchdev
ip link show                                                          # 出现 VF representor：enp3s0f0_0 enp3s0f0_1（宿主侧代表 VF 的网口）
sudo tc qdisc add dev enp3s0f0_0 ingress
sudo tc filter add dev enp3s0f0_0 ingress protocol ip flower dst_ip 10.0.0.2 action mirred egress redirect dev enp3s0f0_1   # 规则卸载到硬件
ethtool -k enp3s0f0 | grep hw-tc-offload ; tc -s filter show dev enp3s0f0_0 ingress     # 查看 in_hw
```

**representor**：每个 VF 在宿主上有个代表网口，流量通过它与 OVS/TC
交互，**慢路径走宿主，快路径（卸载规则）完全在硬件交换**；是
OVS 硬件卸载、DPU（BlueField/IPU）的基础。见 [tc 流量控制](0578_Tools_Networks_tc.md)。

## 与虚拟机/容器

直通 VF 给 VM（`vfio-pci`，见 [VFIO 与
IOMMU](0788_Linux_Virt_VFIO.md)），或移入容器网络命名空间（`ip
link set vf netns`），K8s 用 **SR-IOV Network Device Plugin + Multus +
SR-IOV CNI**，见 [容器网络模型 CNI](0771_Linux_Cloud_CNI.md)。

## 常见问题

| 现象                                        | 原因                                                                      |
| ----------------------------------------- | ----------------------------------------------------------------------- |
| `echo N > sriov_numvfs` 报 `No space left` | 超过 `sriov_totalvfs`，或 MSI-X/队列资源不足；固件/BIOS 限制                           |
| 已有 VF 数量要先写 0 再改                          | 内核要求，`sriov_drivers_autoprobe` 控制 VF 是否自动绑定宿主驱动                         |
| VF 驱动 probe 后不通                           | PF 未设置 MAC/VLAN、`trust off` 禁止混杂/多播、`spoofchk` 拦截、VF 链路 `state disable` |
| VF 收不到广播/ARP                              | VLAN 配置、eSwitch 模式（VEB/VEPA）、与外部交换机 hairpin                             |
| PF 驱动卸载                                   | VF 失效，必须先销毁 VF（`sriov_numvfs=0`）                                        |
| IOMMU 未启用导致 VFIO 失败                       | `intel_iommu=on iommu=pt`，见 [IOMMU 驱动](0821_Linux_Driver_IOMMU.md)      |
| 性能不如预期                                    | VF 队列少、NUMA 远端、IRQ 亲和性，见 [网卡中断绑定](0668_Linux_Perf_NICIRQ.md)            |

## Reference

  - [内核文档 PCI SR-IOV](https://docs.kernel.org/PCI/pci-iov-howto.html)
  - [switchdev](https://docs.kernel.org/networking/switchdev.html)
