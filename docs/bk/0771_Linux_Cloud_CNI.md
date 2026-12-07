-----

| Title     | Linux Cloud CNI                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:05Z`                               |
| Updated @ | `2026-12-07T03:40:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/771) |

-----

# 容器网络模型 CNI

**CNI（Container Network Interface）** 是 CNCF
的容器网络插件规范：容器运行时在**创建/删除容器网络命名空间**时调用
CNI 插件（一个可执行文件，通过环境变量与 stdin JSON
通信），由插件为容器**配置网卡、IP、路由**。Kubernetes、containerd、CRI-O、Podman
都用它。

## 调用流程

``` mermaid
sequenceDiagram
    participant R as 容器运行时 containerd
    participant P as CNI 插件 如 bridge calico
    participant K as 内核
    R->>R: 创建 Pod 网络命名空间
    R->>P: 执行插件 CNI_COMMAND ADD 传入 netns 路径 CNI_IFNAME 与 JSON 配置
    P->>K: 创建 veth 放入 netns 配 IP 路由 对端接入网桥 或 BPF
    P-->>R: 返回结果 JSON 分配的 IP
    R->>P: 删除时 CNI_COMMAND DEL
```

图中：运行时只关心"调用插件、拿结果"，具体网络实现完全由插件决定，因此可以**自由替换**。

## 配置

``` json
// /etc/cni/net.d/10-bridge.conflist
{
  "cniVersion": "1.0.0",
  "name": "mynet",
  "plugins": [
    { "type": "bridge", "bridge": "cni0", "isGateway": true, "ipMasq": true,
      "ipam": { "type": "host-local", "subnet": "10.22.0.0/16", "routes": [{ "dst": "0.0.0.0/0" }] } },
    { "type": "portmap", "capabilities": { "portMappings": true } },
    { "type": "firewall" }
  ]
}
```

插件二进制通常在 `/opt/cni/bin/`；手动测试：

``` bash
sudo ip netns add t1
sudo CNI_COMMAND=ADD CNI_CONTAINERID=t1 CNI_NETNS=/var/run/netns/t1 CNI_IFNAME=eth0 CNI_PATH=/opt/cni/bin /opt/cni/bin/bridge < /etc/cni/net.d/10-bridge.conf
sudo ip netns exec t1 ip a
```

## 常见插件

| 类别   | 插件                                                         | 说明                                                    |
| ---- | ---------------------------------------------------------- | ----------------------------------------------------- |
| 基础   | `bridge`、`ptp`、`macvlan`、`ipvlan`、`host-device`、`loopback` | 参考插件                                                  |
| IPAM | `host-local`、`dhcp`、`static`                               | IP 地址管理                                               |
| 元插件  | `portmap`、`bandwidth`、`firewall`、`tuning`                  | 链式附加功能                                                |
| 三层路由 | **Calico**（BGP/IPIP/VXLAN + eBPF 数据面、NetworkPolicy）        | 无 overlay 可选，策略强                                      |
| 覆盖网络 | **Flannel**（VXLAN）、Weave                                   | 简单                                                    |
| eBPF | **Cilium**（eBPF 替代 kube-proxy、可观测 Hubble、L7 策略）            | 高性能，见 [XDP 入门](0665_Linux_Perf_XDP.md)                |
| 云厂商  | AWS VPC CNI、Azure CNI                                      | Pod 直接用 VPC IP                                        |
| 多网卡  | **Multus**                                                 | Pod 多个网络（SR-IOV，见 [SR-IOV](0789_Linux_Virt_SRIOV.md)） |

## Kubernetes 网络模型要求

1.  **每个 Pod 有独立 IP**。
2.  **Pod 之间无需 NAT 即可互通**（跨节点也是）。
3.  节点与 Pod 可互通。
4.  Service 通过 kube-proxy（iptables/IPVS）或 eBPF 实现负载均衡，见 [Kubernetes
    入门](0617_Linux_Container_Kubernetes.md)。

跨节点实现方式：**overlay**（VXLAN 封装，简单，有开销）、**路由**（BGP，高性能，需网络配合）、**云 VPC
原生路由**。

## 数据面构件

``` bash
ip link | grep -E 'veth|cni0|flannel|cali|cilium'
bridge fdb show ; ip route ; sudo iptables -t nat -S | grep -E 'KUBE|CNI|MASQ' | head
sudo bpftool net ; sudo cilium status
sudo conntrack -L | head
```

底层构件就是 [veth
与网桥](0756_Linux_Kernel_VethBridge.md)、[网络命名空间实验](0586_Tools_Networks_Netns.md)、[路由与
NAT](0272_Tools_Networks_NAT.md)、[VLAN 配置](0577_Tools_Networks_VLAN.md)。

## 常见问题

| 现象                                                    | 排查                                                                     |
| ----------------------------------------------------- | ---------------------------------------------------------------------- |
| Pod 一直 `ContainerCreating`、`network plugin not ready` | CNI 配置缺失/二进制缺失，看 kubelet/containerd 日志，`/etc/cni/net.d/`               |
| Pod 分不到 IP                                            | IPAM 地址池耗尽；节点 PodCIDR 未分配                                              |
| 跨节点不通                                                 | 防火墙/安全组放行 VXLAN UDP 8472、BGP 179；MTU（overlay 需减小 50 字节）                |
| DNS 解析慢                                               | conntrack、CoreDNS、ndots，见 [conntrack 排查](0666_Linux_Perf_Conntrack.md) |
| NetworkPolicy 不生效                                     | 所选 CNI 不支持（Flannel 本身不支持）                                              |
| 性能差                                                   | 换 eBPF 数据面、关闭不必要的 iptables 规则、macvlan/SR-IOV                           |

## 选型建议

小集群/学习：Flannel；需要网络策略与 BGP：Calico；需要高性能、可观测、替代 kube-proxy：Cilium；云上托管：厂商
CNI；多网络/电信：Multus + SR-IOV。存储对应的是 [CSI 存储](0891_Linux_Cloud_CSI.md)。

## Reference

  - [CNI
    规范](https://github.com/containernetworking/cni/blob/main/SPEC.md)
  - [Kubernetes
    集群网络](https://kubernetes.io/docs/concepts/cluster-administration/networking/)
