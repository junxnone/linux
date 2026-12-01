-----

| Title     | Linux Kernel Network SKB                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:38Z`                               |
| Updated @ | `2026-12-01T08:17:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/398) |

-----

# sk\_buff

`struct sk_buff`（简称 **skb**）是 Linux
网络协议栈中**最核心的数据结构**：一个网络包在内核里从网卡驱动一路经过
IP、TCP/UDP、netfilter 到套接字缓冲区，**全程用同一个 skb
表示**，各层只是移动指针、增删头部，**避免数据拷贝**。理解
skb，就理解了协议栈的"流水线"。套接字与 TCP 见 [socket 与
TCP](0399_Linux_Kernel_Network_Socket.md)。

## 为什么需要 skb

网络包要被逐层封装/解封装：发送时 TCP 头、IP
头、以太网头依次**加在前面**；接收时依次**剥掉**。如果每层都申请新缓冲区并复制数据，开销巨大。skb
的设计：**一块连续缓冲区 + 几个指针**，各层通过**移动指针**来"加头/剥头"，数据本身**不复制**。

## 缓冲区与四个指针

``` mermaid
flowchart LR
    H["head：缓冲区起点"] --> HR["headroom 预留空间 供之后添加头部"] --> D["data：当前有效数据起点"] --> PL["有效数据 协议头 + 载荷 长度 len"] --> T["tail：有效数据终点"] --> TR["tailroom 尾部空闲"] --> E["end：缓冲区终点"]
```

图中：

  - 缓冲区被 4
    个指针划分：`head`（起点）、`data`（有效数据起点）、`tail`（有效数据终点）、`end`（缓冲区终点）。`data`
    与 `tail` 之间是当前的有效内容。
  - **headroom**（`data - head`）是**预留的头部空间**：发送时 TCP 先写载荷，然后每往下一层，就
    `skb_push()` 把 `data` 向前移，**在 headroom 里直接写入头部**，而不是搬动数据。
  - 接收时相反：`skb_pull()` 把 `data` 向后移，"剥掉"已处理的头部；上层看到的 `data` 就指向自己的协议头。
  - 关键结论：**协议头的增删 = 指针移动**，这就是协议栈零拷贝处理头部的方法。

常用操作（`include/linux/skbuff.h`）：

| 函数                                          | 作用                                  |
| ------------------------------------------- | ----------------------------------- |
| `alloc_skb(size, gfp)`、`netdev_alloc_skb()` | 分配 skb 与数据缓冲                        |
| `skb_reserve(skb, len)`                     | 在 headroom 预留空间（`data`、`tail` 同时后移） |
| `skb_put(skb, len)`                         | 在尾部**追加**数据（`tail` 后移），返回写入起点       |
| `skb_push(skb, len)`                        | 在头部**添加**头（`data` 前移），返回新头位置        |
| `skb_pull(skb, len)`                        | 从头部**剥掉**（`data` 后移）                |
| `skb_trim(skb, len)`                        | 截断尾部                                |
| `skb_headroom()`、`skb_tailroom()`           | 剩余空间                                |
| `kfree_skb()`、`consume_skb()`               | 释放（前者表示丢包，会触发 drop 追踪；后者正常消费）       |

## 结构体要点

``` c
struct sk_buff {
    struct sk_buff      *next, *prev;     // 链表（队列）
    struct sock         *sk;              // 所属套接字
    struct net_device   *dev;             // 收/发设备
    unsigned int         len;             // 总数据长度（含分片 frags）
    unsigned int         data_len;        // 非线性部分长度
    __u16                protocol;        // 网络层协议 ETH_P_IP ...
    unsigned char       *head, *data;
    sk_buff_data_t       tail, end;
    unsigned char        cb[48];          // 控制缓冲区：各层的私有数据（如 TCP 的序号）
    __u32                priority, mark;  // QoS 优先级、防火墙标记
    ktime_t              tstamp;          // 时间戳
    ...
};
```

| 字段                                               | 含义                                                                                   |
| ------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `len` / `data_len`                               | `len` 是整个包长度；`data_len` 是存放在\*\*分片（frags）\*\*中的那部分，线性部分 = `len - data_len`           |
| `protocol`                                       | 以太网类型（IPv4=0x0800、IPv6=0x86DD、ARP=0x0806）                                            |
| `mac_header`/`network_header`/`transport_header` | 各层头相对 `head` 的偏移，便于任意层快速定位头（`ip_hdr(skb)`、`tcp_hdr(skb)`）                            |
| `cb[48]`                                         | 每层可以放自己的临时数据（如 `TCP_SKB_CB(skb)`），**不跨层共享**，层间传递时要小心                                 |
| `mark`                                           | 可由 iptables/nftables 设置，策略路由与防火墙配合使用，见 [防火墙](0271_Tools_Networks_Firewall.md)        |
| `sk`                                             | 与套接字关联，决定内存记账（`sk_wmem_alloc`），见 [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md) |

## 线性与非线性（分片）数据

小包全部放在线性缓冲区；大包（如 TSO/GSO 的 64 KiB、`sendfile`
零拷贝）把载荷放在\*\*页分片（frags）\*\*里，skb
线性部分只放协议头：

``` mermaid
flowchart TD
    S["sk_buff"] --> L["线性区 head 到 end：协议头 以太网 IP TCP"]
    S --> SI["skb_shared_info：位于 end 之后 记录 nr_frags 与 frags 数组 gso_size gso_segs"]
    SI --> F1["frags 0：struct page 偏移 长度"]
    SI --> F2["frags 1：struct page 偏移 长度"]
    SI --> FL["frag_list：串接其他 skb 用于重组或 GRO"]
```

图中：

  - `skb_shared_info`
    紧挨缓冲区末尾，存放**页分片数组**（`skb_frag_t`：页、偏移、长度）与分段信息；大载荷用页分片引用，可以**直接引用用户页/页缓存页**（`sendfile`、`MSG_ZEROCOPY`），不复制数据，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)。
  - `frag_list` 允许把多个 skb 链成一个逻辑大包（IP 分片重组、GRO 聚合）。
  - 访问整个数据时若需要线性视图要 `skb_linearize()`（会复制，应尽量避免）。

## 克隆与拷贝

同一个包常被多方使用（本地接收 + 转发 + tcpdump 抓包），skb 提供三种复制层次：

| 操作            | 复制什么                                      | 开销                                    |
| ------------- | ----------------------------------------- | ------------------------------------- |
| `skb_get()`   | 只增加引用计数                                   | 极低                                    |
| `skb_clone()` | 复制 **skb 头结构**，**共享数据缓冲**（引用计数 `dataref`） | 低；用于抓包、TCP 重传队列（保留已发出的副本）；**克隆的数据只读** |
| `skb_copy()`  | 复制 skb 与**全部数据**                          | 高；需要修改数据时                             |
| `pskb_copy()` | 复制 skb 与线性头部，分片仍共享                        | 中                                     |

TCP 发送把 skb 放进**重传队列**，同时发出一个**克隆**（`tcp_transmit_skb` 里
`skb_clone`），所以丢包重传时无需重新构造，见
[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。

## 包的旅程

接收路径：

``` mermaid
flowchart TD
    A["网卡 DMA 写入接收环 驱动 NAPI poll 构造 skb"] --> B["netif_receive_skb：按 protocol 分发 如 ip_rcv"]
    B --> C["netfilter PREROUTING 路由决定 本机 或 转发"]
    C --> D["ip_local_deliver → tcp_v4_rcv：skb_pull 掉 IP 头 找到 sock"]
    D --> E["加入套接字接收队列 sk_receive_queue 唤醒等待进程"]
    E --> F["应用 recv：skb 数据 copy_to_user 然后 consume_skb 释放"]
```

图中：

  - 每层处理时 `skb->data` 指向本层头；处理完 `skb_pull` 剥掉本层头后交给上层，**始终是同一个 skb**。
  - 发送路径方向相反：应用数据（`sendmsg`）→ TCP 构造 skb 与 TCP 头（`skb_push`）→ IP 头 →
    以太网头 → qdisc → 驱动 → 网卡，见 [socket 与
    TCP](0399_Linux_Kernel_Network_Socket.md)、[网络设备与
    NAPI](0403_Linux_Kernel_Network_NAPI.md)。

## 性能相关

| 机制                | 说明                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------- |
| **GRO/LRO**（接收聚合） | 把属于同一流的多个小 skb 合并成一个大 skb 再上交，减少协议栈处理次数（用 `ethtool -k eth0` 查看 generic-receive-offload）                        |
| **GSO/TSO**（发送分段） | 协议栈生成**一个大 skb**（最多 64 KiB），推迟到驱动/网卡硬件才切成 MTU 大小的包，节省 CPU                                                      |
| 校验和卸载             | 网卡计算/验证校验和                                                                                                     |
| skb 缓存池           | `skbuff_head_cache` slab、每 CPU 的 `napi_alloc_cache`，加速分配，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md) |
| 内存记账              | 每个套接字限制 skb 占用内存（`sk_rcvbuf`/`sk_sndbuf`），`ss -m` 的 `skmem` 可见，见 [ss 详解](0328_Tools_Networks_ss_Detail.md)     |

``` bash
ethtool -k eth0 | grep -E 'generic-receive|generic-segmentation|tcp-segmentation|rx-checksumming'
sudo slabtop -o | grep skbuff
cat /proc/net/softnet_stat                    # 每 CPU 软中断统计，见 丢包与重传分析
sudo bpftrace -e 'kprobe:kfree_skb_reason { @[ksym(arg0)]++ ; }' 2>/dev/null | head      # 丢包位置（版本相关）
sudo perf record -e skb:kfree_skb -a -g -- sleep 5 && sudo perf script | head              # 丢弃的 skb 及调用栈，见 perf record 与 report
```

`skb:kfree_skb` tracepoint 记录**每次因丢弃而释放 skb
的位置**（`location`、`reason`），是定位"包在内核哪里被丢"的利器，见
[tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md)、[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)；工具
`dropwatch`、BCC 的 `tcpdrop` 也基于它。

## 常见问题

1.  **为什么协议栈快**：skb 通过**指针移动**加/剥头、克隆共享数据，避免复制。
2.  **`skb_push` 报 `skb_under_panic`**：headroom
    不足，发送路径没有预留足够头部空间（驱动/封装代码
    bug）。
3.  **`skb_over_panic`**：`skb_put` 超出 tailroom，缓冲区太小。
4.  **抓包看到比 MTU 大的包**：GSO/GRO 聚合后的大 skb；`ethtool -K eth0 gro off tso
    off` 可关闭观察，见 [tcpdump](0273_Tools_Networks_tcpdump.md)。
5.  **想看 skb 占多少内存**：`slabtop` 的 `skbuff_head_cache` 与 `kmalloc-*`、`ss
    -m`、`/proc/net/sockstat` 的 `mem`。
6.  **在驱动里处理 skb**：注意引用计数与所有权，**谁最后用谁释放**；错误路径用 `kfree_skb`，正常用
    `consume_skb`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)
  - [网络设备与 NAPI](0403_Linux_Kernel_Network_NAPI.md)
  - [netfilter 与 iptables](0400_Linux_Kernel_Network_netfilter.md)
  - [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)
