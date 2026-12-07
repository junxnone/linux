-----

| Title     | Linux Virt SRIOV                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:14Z`                               |
| Updated @ | `2026-12-07T04:01:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/789) |

-----

# SR-IOV

**SR-IOV（Single Root I/O Virtualization）** 是 PCIe
标准：一块物理设备（**PF，Physical Function**）可以虚拟出多个**轻量
VF（Virtual Function）**，每个 VF 有独立的 PCIe 功能、BAR、队列，可**直通给不同的虚拟机/容器**，绕过
hypervisor 软件交换，获得**近线速性能**。常用于 **25/100G 网卡**、NVMe、GPU（部分）。

## PF 与 VF

``` mermaid
flowchart TD
    A["物理网卡 PF 全功能 管理 配置 VF 数量 MAC VLAN 限速"] --> B["VF0 轻量 只有数据面 队列"]
    A --> C["VF1"]
    A --> D["VFn"]
    B --> E["VM1 通过 VFIO 直通 使用 VF 驱动"]
    C --> F["VM2"]
    D --> G["容器 或 DPDK"]
    A --> H["网卡内置 硬件交换 eSwitch VEB 或 VEPA"]
```

图中：**PF** 是完整设备，驱动管理与配置；**VF** 只暴露数据面，由硬件**基于 DMA/IOMMU 隔离**；VF
之间的流量可由网卡内置 **eSwitch** 转发，不经过宿主 CPU。

## 启用

``` bash
lspci -vvv -s 03:00.0 | grep -A5 'SR-IOV'
cat /sys/class/net/enp3s0f0/device/sriov_totalvfs        # 硬件最大 VF 数
echo 8 | sudo tee /sys/class/net/enp3s0f0/device/sriov_numvfs
ip link show enp3s0f0                                    # 列出 vf 0..7 的 MAC、VLAN、速率
lspci | grep -i 'Virtual Function'
sudo ip link set enp3s0f0 vf 0 mac 52:54:00:00:00:01 vlan 100 spoofchk on trust off
sudo ip link set enp3s0f0 vf 0 rate 1000 state enable    # 限速（Mbps）
echo 0 | sudo tee /sys/class/net/enp3s0f0/device/sriov_numvfs     # 关闭
```

BIOS 需开启 **SR-IOV** 与 **VT-d/IOMMU**，见 [VFIO 与
IOMMU](0788_Linux_Virt_VFIO.md)。

## 使用 VF

| 方式      | 说明                                                                                             |
| ------- | ---------------------------------------------------------------------------------------------- |
| 直通给虚拟机  | `vfio-pci` 绑定 VF，libvirt `<interface type='hostdev'>`；客户机使用 `iavf`/`ixgbevf`/`mlx5_core` 驱动    |
| 直通给容器   | **SR-IOV CNI / Multus**（Kubernetes），把 VF 移入 Pod 网络命名空间，见 [容器网络模型 CNI](0771_Linux_Cloud_CNI.md) |
| 用于 DPDK | VF 绑 `vfio-pci`，用户态轮询，见 [DPDK 简介](0667_Linux_Perf_DPDK.md)                                     |
| 宿主自己用   | VF 驱动在宿主上正常显示为网卡                                                                               |

``` bash
# 把 VF 放进网络命名空间（容器）
sudo ip link set enp3s0f0v0 netns c1
# 绑定到 vfio
sudo driverctl set-override 0000:03:10.0 vfio-pci
```

## 对比

| 方案               | 性能              | 灵活性              | 迁移      | CPU 开销                                       |
| ---------------- | --------------- | ---------------- | ------- | -------------------------------------------- |
| virtio + vhost   | 高               | 高（OVS 规则、安全组）    | **易**   | 中，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md) |
| **SR-IOV VF 直通** | **近原生**         | 受限于硬件 eSwitch 能力 | **困难**  | 极低                                           |
| 整卡直通             | 近原生             | 独占               | 困难      | 极低                                           |
| vDPA             | 近原生 + virtio 接口 | 高                | **可迁移** | 低                                            |
| 智能网卡/DPU         | 卸载 OVS/加密       | 高                | 取决实现    | 低                                            |

## 限制与注意

  - **VF 数量**有限（常 64–256），**队列、带宽共享**；VF 间的 QoS
    靠网卡配置（`rate`、`min_tx_rate`）。
  - **安全**：`spoofchk`、VLAN 强制、`trust`（是否允许修改 MAC/混杂模式），见 [VLAN
    配置](0577_Tools_Networks_VLAN.md)。
  - 宿主需通过 PF 管理 VF（PF 驱动不能随意卸载，否则 VF 失效）。
  - 实时迁移需要特殊处理（拔 VF + virtio 备用、bonding failover）或 **VFIO migration**。
  - **MTU、offload、流表规则**由 PF 统一设置；Linux `switchdev`/`devlink`
    模式（`devlink dev eswitch set pci/... mode switchdev`）可配合 TC
    flower **卸载 OVS 流规则到网卡**。
  - 兼容：Windows/客户机内需要 VF 驱动。

<!-- end list -->

``` bash
devlink dev eswitch show pci/0000:03:00.0
sudo devlink dev eswitch set pci/0000:03:00.0 mode switchdev
tc -s filter show dev enp3s0f0_0 ingress             # 卸载的规则
ethtool -k enp3s0f0 | grep hw-tc-offload
```

## 其他 SR-IOV 设备

NVMe（多个命名空间/控制器）、GPU（NVIDIA vGPU 基于 SR-IOV 新架构）、FPGA、RDMA 网卡（`mlx5` VF，见
[RDMA 与 InfiniBand](0932_Linux_AI_RDMA.md)）。

## Reference

  - [内核文档 PCI SR-IOV](https://docs.kernel.org/PCI/pci-iov-howto.html)
  - [PCI-SIG SR-IOV 规范](https://pcisig.com/specifications/iov)
