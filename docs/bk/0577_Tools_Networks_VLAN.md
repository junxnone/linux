-----

| Title     | Tools Networks VLAN                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:10:50Z`                               |
| Updated @ | `2026-12-06T03:10:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/577) |

-----

# VLAN 配置

**VLAN（虚拟局域网，IEEE 802.1Q）** 在以太网帧中加入 4 字节标签（VLAN
ID，1–4094），把一个物理网络逻辑上划分为多个互相隔离的二层网络。Linux
可作为 VLAN 的接入端（trunk 口上的子接口）或在网桥中实现 VLAN 过滤。

## 帧格式

``` mermaid
flowchart LR
    A["目的 MAC 6B"] --> B["源 MAC 6B"] --> C["802.1Q 标签 4B TPID 0x8100 PCP DEI VID 12bit"] --> D["类型 2B"] --> E["载荷"] --> F["FCS"]
```

图中：标签插在源 MAC 之后，VID 占 12 位，所以最多 4094 个 VLAN；标签使 MTU 实际增加 4
字节（可能需要把交换机和网卡 MTU 调到 1504 以上）。

## 创建 VLAN 子接口

``` bash
sudo modprobe 8021q
sudo ip link add link eth0 name eth0.100 type vlan id 100
sudo ip addr add 192.168.100.10/24 dev eth0.100
sudo ip link set eth0.100 up
ip -d link show eth0.100                 # 查看 VLAN 详情
cat /proc/net/vlan/eth0.100
sudo ip link del eth0.100
```

要求交换机对应端口配置为 **trunk** 并允许 VLAN 100。

## 持久化

``` yaml
# netplan
network:
  version: 2
  ethernets: { eth0: {} }
  vlans:
    vlan100:
      id: 100
      link: eth0
      addresses: [192.168.100.10/24]
```

``` ini
# systemd-networkd：eth0.network 加 VLAN=vlan100
# vlan100.netdev
[NetDev]
Name=vlan100
Kind=vlan
[VLAN]
Id=100
```

nmcli：`nmcli con add type vlan con-name v100 dev eth0 id 100
ip4 192.168.100.10/24`。

## 网桥 VLAN 过滤

``` bash
sudo ip link add br0 type bridge vlan_filtering 1
sudo ip link set eth0 master br0
sudo bridge vlan add dev eth0 vid 100 pvid untagged     # 接入口，进来的无标签包归 VLAN 100
sudo bridge vlan add dev eth1 vid 100                   # trunk 口，带标签
bridge vlan show
```

## 概念

| 术语                 | 含义                                                                     |
| ------------------ | ---------------------------------------------------------------------- |
| Access 口           | 属于单个 VLAN，收发**无标签**帧                                                   |
| Trunk 口            | 承载多个 VLAN，帧**带标签**                                                     |
| Native VLAN / PVID | 无标签帧所属的 VLAN                                                           |
| 子接口                | `eth0.100`，Linux 对一个 VLAN 的接口                                          |
| 三层互通               | 不同 VLAN 间要通过路由器/三层交换机，或 Linux 开启 [路由与 NAT](0272_Tools_Networks_NAT.md) |

## 排错

``` bash
sudo tcpdump -i eth0 -e -n vlan          # -e 显示 MAC 头，能看到 VLAN 标签
ethtool -k eth0 | grep vlan              # rx-vlan-offload 可能让 tcpdump 看不到标签
```

  - 通了 ARP 没通 IP：检查 trunk 是否放行该 VLAN。
  - 与 [bridge 与 bonding](0576_Tools_Networks_BridgeBond.md) 组合时，bond 上再建
    VLAN 子接口：`bond0.100`。

## Reference

  - `man ip-link`、[Linux
    VLAN](https://docs.kernel.org/networking/vlan.html)
