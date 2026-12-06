-----

| Title     | Linux Driver Thunderbolt                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:27:37Z`                               |
| Updated @ | `2026-12-06T04:27:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/836) |

-----

# Thunderbolt 与 USB4

**Thunderbolt（雷电）** 与 **USB4** 在同一个 Type-C
接口上**隧道化传输**多种协议：**PCIe、DisplayPort、USB3**，带宽
20–120 Gbps，并支持**菊花链、供电（USB PD）、主机间网络**。Linux 的 `thunderbolt`
驱动管理路由器、隧道与安全。

## 架构

``` mermaid
flowchart TD
    A["主机 USB4 / TBT 控制器 NHI 主机接口"] --> B["路由器 Router 主机 设备 集线器 交换机"]
    B --> C["PCIe 隧道 NVMe eGPU 网卡"]
    B --> D["DisplayPort 隧道 显示器"]
    B --> E["USB3 隧道 USB 设备"]
    B --> F["Host-to-host 网络 thunderbolt-net"]
```

图中：设备经 **USB4 路由器**组成拓扑树；每个隧道独立带宽分配；PCIe 隧道让 **外接 SSD/显卡**被系统当作 PCIe
设备，因此**安全性**（DMA 攻击）是关键。

## 安全级别与授权

PCIe 隧道可使外部设备 **DMA 访问内存**，所以有安全模型：

| 级别           | 说明                                                                                                                             |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------ |
| `none`       | 自动连接所有设备（不安全）                                                                                                                  |
| `user`       | **需用户授权**（默认较多），`boltctl` / GUI 批准                                                                                             |
| `secure`     | 授权 + 挑战-响应密钥验证                                                                                                                 |
| `dponly`     | 只允许 DisplayPort/USB 隧道，不建 PCIe                                                                                                 |
| `usbonly`    | 只 USB（USB4 机器常见）                                                                                                               |
| **IOMMU 保护** | 启用 IOMMU + **Kernel DMA Protection**，限制设备 DMA，见 [VFIO 与 IOMMU](0788_Linux_Virt_VFIO.md)、[IOMMU 驱动](0821_Linux_Driver_IOMMU.md) |

``` bash
cat /sys/bus/thunderbolt/devices/domain0/security
ls /sys/bus/thunderbolt/devices/ ; cat /sys/bus/thunderbolt/devices/0-1/{device_name,vendor_name,authorized,generation,rx_speed,tx_speed}
sudo apt install bolt ; boltctl list ; sudo boltctl enroll <uuid> ; sudo boltctl authorize <uuid> ; boltctl info <uuid>
echo 1 | sudo tee /sys/bus/thunderbolt/devices/0-1/authorized             # 手动授权
sudo dmesg | grep -iE 'thunderbolt|usb4'
journalctl -u bolt
```

`bolt` 守护进程 + GNOME 设置的"雷电"页面管理授权策略（一次/总是信任）。

## 主机间网络与电源

``` bash
sudo modprobe thunderbolt-net                          # 两台主机直连：生成 thunderbolt0 网络接口（可达 10–20Gbps+）
ip link show thunderbolt0 ; sudo ip addr add 10.0.0.1/24 dev thunderbolt0
cat /sys/class/typec/port0/{data_role,power_role,usb_power_delivery_revision}      # Type-C
```

电源与角色由 **Type-C 控制器/USB PD**（`typec`、`ucsi`）管理；热插拔时 **runtime PM**，见
[runtime PM 内核实现](0798_Linux_Kernel_RuntimePM.md)。

## 常见问题

| 现象             | 处理                                                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 外设插入无反应        | 安全级别 `user`/`secure` 需授权；`boltctl` 查看状态；BIOS "Thunderbolt Security" 选项                                                               |
| 授权后 PCIe 设备不枚举 | 热插拔资源预留（`pci=hpbussize=...`、`pcie_ports=native`、`pci=assign-busses`），见 [PCIe](https://junxnone.github.io/xwiki/#/0342_Hardware_PCIe) |
| eGPU 不工作       | 驱动、`switcheroo`/PRIME、带宽（x4）、供电                                                                                                      |
| 速度低            | 线缆规格（40Gbps 认证线）、`rx_speed/tx_speed` 降级、链路被 USB 设备占用带宽                                                                               |
| 睡眠恢复后丢失        | 固件/内核版本问题，更新 BIOS 与内核                                                                                                                |
| 启动时需要设备（外置系统盘） | 预启动授权/`Pre-boot ACL` BIOS 设置                                                                                                         |

## 与 PCIe 热插拔

PCIe 隧道让设备以**标准 PCIe 热插拔**出现，驱动按 PCIe 设备处理；`lspci -tv` 可见外部树；NVMe 外置盘出现
`/dev/nvme1n1`，见 [NVMe](0396_Linux_Kernel_NVMe.md)。

## 安全建议

使用 **IOMMU + DMA 保护**，`boltctl` 使用 `user`/`secure`
级别，不信任陌生设备，企业环境配置策略（`boltctl
enroll --policy`）。

## Reference

  - [内核文档
    USB4/Thunderbolt](https://docs.kernel.org/admin-guide/thunderbolt.html)
  - [bolt](https://gitlab.freedesktop.org/bolt/bolt)
