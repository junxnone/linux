-----

| Title     | Linux Driver XDP                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:05Z`                               |
| Updated @ | `2026-12-06T04:44:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/881) |

-----

# XDP 驱动支持

[XDP](0665_Linux_Perf_XDP.md)
程序运行在**网卡驱动收包路径最早位置**，需要驱动**显式支持**（native/driver
模式）：驱动在 NAPI poll 中、构造 `sk_buff` **之前**调用 XDP 程序，并按返回动作处理。为驱动加 XDP
支持是网卡驱动的现代必备功能（同时是 AF\_XDP、eBPF 负载均衡的基础）。

## 收包路径中的位置

``` mermaid
flowchart TD
    A["NAPI poll 取一个 RX 描述符 数据在 page 或 page_pool 缓冲"] --> B["构造 struct xdp_buff data data_end data_meta frame_sz rxq"]
    B --> C["bpf_prog_run_xdp"]
    C -->|XDP_PASS| D["构造 skb 走常规协议栈"]
    C -->|XDP_DROP| E["回收缓冲 到 page_pool 不分配 skb"]
    C -->|XDP_TX| F["把同一缓冲 放到 本网卡 TX ring 发回"]
    C -->|XDP_REDIRECT| G["xdp_do_redirect 到 其他网卡 CPU AF_XDP socket 通过 map"]
    C -->|XDP_ABORTED| H["丢弃 并 触发 tracepoint"]
```

图中：驱动必须保证 XDP 程序拿到的是**原始数据包缓冲**（无 skb），处理完按动作**回收/发送/重定向**；`DROP` 不分配
skb，所以性能极高。

## 驱动需要实现的要点

``` c
static const struct net_device_ops my_ops = { ..., .ndo_bpf = my_xdp, .ndo_xdp_xmit = my_xdp_xmit, .ndo_xsk_wakeup = my_xsk_wakeup /* AF_XDP */ };

static int my_xdp(struct net_device *ndev, struct netdev_bpf *bpf) {
    switch (bpf->command) {
    case XDP_SETUP_PROG: return my_xdp_setup(ndev, bpf->prog, bpf->extack);    // 加载/替换/卸载程序（可能需重建 RX ring）
    case XDP_SETUP_XSK_POOL: return my_xsk_pool(ndev, bpf->xsk.pool, bpf->xsk.queue_id);
    default: return -EINVAL;
    }
}

// NAPI poll 中
xdp_init_buff(&xdp, frame_sz, &rxq->xdp_rxq);
xdp_prepare_buff(&xdp, va, headroom, len, true);                   // 需要 XDP_PACKET_HEADROOM（256B）前置空间
act = bpf_prog_run_xdp(prog, &xdp);
switch (act) {
case XDP_PASS: skb = build_skb_from_xdp(...); break;               // 程序可能改了 data（adjust_head/tail）
case XDP_TX:   my_xdp_tx(ring, &xdp); break;
case XDP_REDIRECT: if (xdp_do_redirect(ndev, &xdp, prog)) recycle(); redirected = true; break;
case XDP_DROP: default: recycle_rx_buffer(); break;
}
// poll 结束前：if (redirected) xdp_do_flush();                    // 批量刷新重定向（必须）
```

## 关键约束

| 约束                                        | 说明                                                                                               |
| ----------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **headroom（`XDP_PACKET_HEADROOM = 256`）** | 缓冲前预留，使程序能 `bpf_xdp_adjust_head` 加封装头（隧道/负载均衡）                                                   |
| **单页一帧（传统）/ 多缓冲（multi-buff，5.18+）**       | 默认 XDP 要求包在单个线性缓冲（MTU ≤ \~3.5KB），jumbo/GRO 需 multi-buffer 支持                                     |
| **page\_pool**                            | 推荐的 RX 缓冲管理：XDP 回收（`xdp_return_frame`）、DMA 映射复用、`xdp_rxq_info_reg_mem_model(MEM_TYPE_PAGE_POOL)` |
| `xdp_rxq_info`                            | 每 RX 队列注册（`xdp_rxq_info_reg`），使程序可读 `ingress_ifindex`、`rx_queue_index`                           |
| **XDP TX 队列**                             | 通常要每 CPU 一条专用 TX 队列（避免与协议栈竞争锁），驱动需额外配置（队列数 ≥ CPU 数，或共享+加锁）                                       |
| 关闭/冲突特性                                   | 加载 XDP 时可能需关闭 LRO、限制 MTU、重配 ring（`ethtool -L combined` 可能必须调整，`ethtool -K eth0 rx-gro-hw off`）   |
| `ndo_xdp_xmit`                            | 作为 **redirect 目标**接收其他设备的 XDP 帧（`xdp_frame`）                                                     |
| 元数据                                       | `bpf_xdp_metadata_rx_hash/timestamp/vlan`（kfunc，需驱动实现 `xdp_metadata_ops`，6.3+）                   |
| 卸载（offload）                               | 智能网卡（Netronome）XDP\_OFFLOAD；`XDP_FLAGS_HW_MODE`                                                  |

## 查看支持情况

``` bash
ethtool -i eth0 ; ip link show eth0 | grep xdp
sudo ip link set dev eth0 xdpdrv obj prog.o sec xdp         # native 模式（驱动支持），失败说明驱动不支持/条件不满足
sudo ip link set dev eth0 xdpgeneric obj prog.o sec xdp     # generic（SKB 模式，所有驱动可用，性能差，仅测试）
sudo bpftool net list ; sudo bpftool feature probe | grep -i xdp
cat /sys/kernel/debug/bpf/... ; sudo xdp-loader features eth0       # xdp-tools：列出设备支持的 XDP 特性（basic/redirect/ndo-xmit/xsk-zerocopy/hw-offload/rx-sg/ndo-xmit-sg）
```

主线支持 native XDP
的驱动：`mlx5/mlx4`、`ixgbe/i40e/ice/igb/igc`、`bnxt`、`nfp`、`virtio_net`、`veth`、`tun`、`ena`、`gve`、`mvneta`、`qede`、`sfc`、`stmmac`、`mt76`...
有的支持 AF\_XDP **零拷贝**（`xsk-zerocopy`，需驱动实现 XSK pool）。

## 调试与性能

``` bash
sudo xdp-bench drop eth0 ; sudo perf top -C 2 ; sudo bpftool prog profile id N duration 5 cycles instructions
sudo bpftrace -e 'tracepoint:xdp:xdp_exception { @[args->ifindex, args->act] = count(); }'     # XDP_ABORTED/异常
sudo cat /proc/net/softnet_stat ; ethtool -S eth0 | grep -i xdp                                # 驱动 xdp_drop/tx/redirect 计数
```

| 现象                                    | 原因                                                                    |
| ------------------------------------- | --------------------------------------------------------------------- |
| native 加载失败 `Operation not supported` | 驱动不支持；或 MTU 太大（需 multi-buff）、`rx-gro-hw`/LRO 开启                       |
| 重定向后不发送                               | 目标设备无 `ndo_xdp_xmit`、没配置 `devmap`；忘记 `xdp_do_flush`                   |
| XDP\_TX 性能差                           | 与协议栈共享 TX 队列加锁；配置专用 XDP 队列                                            |
| 回环/veth                               | veth 支持 XDP，但路径含软件 NAPI，见 [veth 与网桥](0756_Linux_Kernel_VethBridge.md) |
| 数据对齐/越界错误                             | 忘记检查 `data_end`，见 [eBPF verifier](0782_Linux_Kernel_BPFVerifier.md)   |

整体网卡驱动见 [net\_device 与 NAPI
驱动](0878_Linux_Driver_NetDevNAPI.md)；`page_pool`/DMA 见
[DMA](0442_Driver_Hardware_DMA.md)。

## Reference

  - [内核文档 XDP](https://docs.kernel.org/networking/xdp-rx-metadata.html)
  - [xdp-project 驱动支持表](https://github.com/xdp-project/xdp-project)
