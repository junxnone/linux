-----

| Title     | Tools Networks BridgeBond                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:10:43Z`                               |
| Updated @ | `2026-12-06T03:10:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/576) |

-----

# bridge 与 bonding

**网桥（bridge）**像一台虚拟二层交换机，把多个网卡/虚拟网卡连到同一个二层网络（虚拟机、容器常用）。**bonding**（链路聚合）把多块网卡合成一个逻辑接口，用于**冗余与带宽叠加**。

## 对比

| 项目   | bridge         | bonding      |
| ---- | -------------- | ------------ |
| 目的   | 连接多个二层接口       | 合并多条物理链路     |
| 典型场景 | KVM、Docker、LXC | 服务器双网卡接双交换机  |
| 工作层  | L2 转发（MAC 学习）  | L2 负载均衡/故障切换 |

## bridge（iproute2）

``` bash
sudo ip link add br0 type bridge
sudo ip link set eth0 master br0         # 把物理口加入网桥
sudo ip link set tap0 master br0         # 虚拟机的 tap
sudo ip link set br0 up
sudo ip addr add 192.168.1.10/24 dev br0 # IP 配在网桥上，而不是 eth0
bridge link                               # 成员口
bridge fdb show br br0                    # MAC 转发表
sudo ip link set eth0 nomaster            # 移出
```

``` mermaid
flowchart LR
    VM1["虚拟机 1 tap0"] --> BR["br0 网桥 MAC 学习 转发"]
    VM2["虚拟机 2 tap1"] --> BR
    BR --> ETH["物理网卡 eth0"]
    ETH --> SW["外部交换机"]
    BR -.宿主 IP.-> H["宿主机"]
```

图中：br0 在宿主上也有一个接口（可配 IP）；虚拟机与物理网络处于同一个二层广播域。Docker 的 `docker0` 就是网桥，见
[Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)；虚拟机桥接见
[KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)。

## bonding

``` bash
sudo modprobe bonding
sudo ip link add bond0 type bond mode 802.3ad miimon 100 lacp_rate fast xmit_hash_policy layer3+4
sudo ip link set eth0 down; sudo ip link set eth0 master bond0
sudo ip link set eth1 down; sudo ip link set eth1 master bond0
sudo ip link set bond0 up
cat /proc/net/bonding/bond0          # 状态、成员、LACP 信息
```

| mode | 名称             | 特点                |
| ---- | -------------- | ----------------- |
| 0    | balance-rr     | 轮询，带宽叠加，可能乱序      |
| 1    | active-backup  | 主备，**不需要交换机配合**   |
| 2    | balance-xor    | 按 hash 选择         |
| 4    | 802.3ad (LACP) | 标准链路聚合，需交换机配置 LAG |
| 5    | balance-tlb    | 发送负载均衡            |
| 6    | balance-alb    | 收发负载均衡            |

注意：单条 TCP 连接只会走一条链路（hash 决定），**聚合带宽对多连接才有效**。

## 持久化（netplan 示例）

``` yaml
network:
  version: 2
  ethernets: { eth0: {}, eth1: {} }
  bonds:
    bond0:
      interfaces: [eth0, eth1]
      parameters: { mode: 802.3ad, mii-monitor-interval: 100 }
  bridges:
    br0:
      interfaces: [bond0]
      addresses: [192.168.1.10/24]
```

配置工具见 [NetworkManager 与
netplan](0268_Tools_Networks_NetworkManager.md)、[systemd-networkd 与
resolved](0566_Linux_systemd_Networkd.md)。

## 排错

  - bond 成员状态：`cat /proc/net/bonding/bond0` 的 `MII Status`。
  - LACP 不成：检查交换机 LAG 配置与 `Partner Mac`。
  - 桥接 Wi-Fi 网卡通常不可行（STA 模式不支持），需用 NAT 或 `macvlan`。

## Reference

  - [内核文档 bonding](https://docs.kernel.org/networking/bonding.html)
  - `man bridge`、`man ip-link`
