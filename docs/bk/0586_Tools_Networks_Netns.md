-----

| Title     | Tools Networks Netns                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:55Z`                               |
| Updated @ | `2026-12-07T04:04:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/586) |

-----

# 网络命名空间实验

**网络命名空间（network namespace）**
是容器网络隔离的基础：每个命名空间有自己独立的网卡、IP、路由表、iptables、端口。用
`ip netns` 可以在一台机器上**模拟多台主机与路由器**，不需要虚拟机。理论见
[namespace](0411_Linux_Kernel_Container_Namespace.md)。

## 实验 1：两个命名空间用 veth 直连

``` mermaid
flowchart LR
    A["ns1 veth1 10.0.0.1/24"] --- B["ns2 veth2 10.0.0.2/24"]
```

图中：`veth` 是一对虚拟网线，两端分别放进两个命名空间，等价于用网线把两台主机直接相连。

``` bash
sudo ip netns add ns1
sudo ip netns add ns2
sudo ip link add veth1 type veth peer name veth2
sudo ip link set veth1 netns ns1
sudo ip link set veth2 netns ns2
sudo ip netns exec ns1 ip addr add 10.0.0.1/24 dev veth1
sudo ip netns exec ns2 ip addr add 10.0.0.2/24 dev veth2
sudo ip netns exec ns1 ip link set veth1 up
sudo ip netns exec ns2 ip link set veth2 up
sudo ip netns exec ns1 ping -c2 10.0.0.2
```

## 实验 2：用网桥连接多个命名空间

``` bash
sudo ip link add br0 type bridge && sudo ip link set br0 up
for i in 1 2 3; do
  sudo ip netns add h$i
  sudo ip link add veth-h$i type veth peer name veth-br$i
  sudo ip link set veth-h$i netns h$i
  sudo ip link set veth-br$i master br0 up
  sudo ip netns exec h$i ip addr add 10.1.0.$i/24 dev veth-h$i
  sudo ip netns exec h$i ip link set veth-h$i up
  sudo ip netns exec h$i ip link set lo up
done
sudo ip netns exec h1 ping -c1 10.1.0.3
```

网桥见 [bridge 与 bonding](0576_Tools_Networks_BridgeBond.md)，这就是 Docker
默认网络 `docker0` 的原型。

## 实验 3：命名空间访问外网（NAT）

``` bash
sudo ip addr add 10.1.0.254/24 dev br0                  # 网桥作为网关
sudo ip netns exec h1 ip route add default via 10.1.0.254
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -s 10.1.0.0/24 ! -o br0 -j MASQUERADE
sudo ip netns exec h1 ping -c1 8.8.8.8
```

NAT 原理见 [路由与 NAT](0272_Tools_Networks_NAT.md)。

## 实验 4：模拟路由器与不同网段

``` bash
# ns-a(10.0.1.2) -- ns-r(10.0.1.1 / 10.0.2.1) -- ns-b(10.0.2.2)
sudo ip netns exec ns-r sysctl -w net.ipv4.ip_forward=1
sudo ip netns exec ns-a ip route add default via 10.0.1.1
sudo ip netns exec ns-b ip route add default via 10.0.2.1
sudo ip netns exec ns-a traceroute 10.0.2.2
```

## 实验 5：模拟网络故障

``` bash
sudo ip netns exec ns1 tc qdisc add dev veth1 root netem delay 100ms loss 5%
sudo ip netns exec ns1 ping -c5 10.0.0.2
```

流量控制见 [tc 流量控制](0578_Tools_Networks_tc.md)。

## 常用命令

``` bash
ip netns list
sudo ip netns exec ns1 bash               # 进入命名空间的 Shell
sudo ip netns exec ns1 ss -tlnp
sudo ip netns exec ns1 tcpdump -ni veth1
sudo ip netns exec ns1 iptables -L
sudo ip netns pids ns1
sudo ip netns del ns1
sudo lsns -t net                          # 列出所有网络命名空间
sudo nsenter -t <PID> -n ip addr          # 进入容器的网络命名空间
```

## 清理

``` bash
for n in ns1 ns2 ns-a ns-b ns-r h1 h2 h3; do sudo ip netns del $n 2>/dev/null; done
sudo ip link del br0 2>/dev/null
```

删除命名空间会自动销毁其内的 veth 一端，另一端也随之消失。

## 用途

学习容器网络、复现网络问题、测试防火墙与路由规则、编写网络程序的集成测试。容器网络模型见 [容器网络模型
CNI](0771_Linux_Cloud_CNI.md)。

## Reference

  - `man ip-netns`、`man network_namespaces`
