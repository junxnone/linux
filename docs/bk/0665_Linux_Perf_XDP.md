-----

| Title     | Linux Perf XDP                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:55Z`                               |
| Updated @ | `2026-12-07T03:59:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/665) |

-----

# XDP 入门

**XDP（eXpress Data Path）** 在**网卡驱动收包的最早阶段**运行 eBPF 程序，可以在分配 `sk_buff`
之前**丢弃、转发、重定向或修改**数据包，实现每核数千万 PPS 的处理能力。用于 DDoS
防护、负载均衡（Katran、Cilium）、高速过滤。eBPF 基础见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 位置与动作

``` mermaid
flowchart LR
    A["网卡 DMA 收包"] --> B["XDP 程序 驱动层 最早"]
    B -->|XDP_DROP| C["直接丢弃 极快"]
    B -->|XDP_TX| D["从同一网卡发回"]
    B -->|XDP_REDIRECT| E["转发到其他网卡 或 AF_XDP socket 或 CPU"]
    B -->|XDP_PASS| F["继续走内核协议栈 分配 skb"]
```

图中：XDP 程序在驱动 RX 路径里直接操作原始数据，返回一个动作码决定包的命运；`PASS` 才进入常规协议栈，因此被 DROP
的包几乎没有成本。

## 模式

| 模式              | 说明                       |
| --------------- | ------------------------ |
| Native (driver) | 驱动原生支持，性能最好              |
| Offloaded       | 程序卸载到智能网卡（Netronome）     |
| Generic (SKB)   | 驱动不支持时在协议栈里运行，性能较差，仅用于测试 |

## 最小示例

``` c
// xdp_drop_udp.c
#include <linux/bpf.h>
#include <linux/if_ether.h>
#include <linux/ip.h>
#include <linux/udp.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

SEC("xdp")
int drop_udp(struct xdp_md *ctx) {
    void *data = (void *)(long)ctx->data, *end = (void *)(long)ctx->data_end;
    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > end) return XDP_PASS;      // 边界检查，verifier 要求
    if (eth->h_proto != bpf_htons(ETH_P_IP)) return XDP_PASS;
    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > end) return XDP_PASS;
    return ip->protocol == IPPROTO_UDP ? XDP_DROP : XDP_PASS;
}
char _license[] SEC("license") = "GPL";
```

``` bash
clang -O2 -g -target bpf -c xdp_drop_udp.c -o xdp_drop_udp.o
sudo ip link set dev eth0 xdp obj xdp_drop_udp.o sec xdp        # 挂载（xdpgeneric / xdpdrv / xdpoffload）
ip link show eth0 | grep xdp
sudo ip link set dev eth0 xdp off                               # 卸载
sudo bpftool prog list ; sudo bpftool net
```

用 `xdp-tools` 的 `xdp-loader`、`xdp-filter`、`xdpdump` 更方便。

## AF\_XDP

**AF\_XDP** 是一种专用 socket：XDP 程序用 `XDP_REDIRECT`
把包**零拷贝**送到用户态内存环（UMEM），用户态直接处理，类似
DPDK 的内核旁路但**保留内核驱动与管理工具**。

| 项目     | AF\_XDP                    | DPDK                                    |
| ------ | -------------------------- | --------------------------------------- |
| 驱动     | 内核原有驱动                     | 用户态 PMD，独占网卡                            |
| 与内核栈共存 | 可以（部分流量走栈）                 | 通常不能                                    |
| 性能     | 接近 DPDK                    | 最高                                      |
| 运维     | 简单（ip、ethtool、tcpdump 仍可用） | 复杂，见 [DPDK 简介](0667_Linux_Perf_DPDK.md) |

## 常用 Map 与辅助

XDP 程序与用户态通过 **BPF map** 通信（黑名单、计数器、会话表），使用
`bpf_map_lookup_elem`、`bpf_redirect_map`、`bpf_xdp_adjust_head`（加/去封装头）。见
[bpf map 与 helper](0783_Linux_Kernel_BPFMaps.md)。

## 限制

  - 只能处理**入站**；出站对应 TC eBPF 或 XDP\_TX。
  - 无 `sk_buff` 元数据，需要自己解析包头；程序受 verifier 限制（边界检查、有限循环），见 [eBPF
    verifier](0782_Linux_Kernel_BPFVerifier.md)。
  - 巨帧（jumbo）多缓冲（multi-buffer XDP）支持较新。
  - 与 [tc 流量控制](0578_Tools_Networks_tc.md) 组合；驱动支持见 [XDP
    驱动支持](0881_Linux_Driver_XDP.md)。

## 测试性能

``` bash
sudo xdp-bench drop eth0               # 统计 PPS
sudo pktgen / trafgen / TRex           # 打流
mpstat -P ALL 1 ; sudo bpftool prog profile id N duration 5 cycles instructions
```

## Reference

  - [xdp-tutorial](https://github.com/xdp-project/xdp-tutorial)
  - [内核文档 AF\_XDP](https://docs.kernel.org/networking/af_xdp.html)
