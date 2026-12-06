-----

| Title     | Linux Driver NetDevNAPI                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:43:43Z`                               |
| Updated @ | `2026-12-06T04:43:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/878) |

-----

# net\_device 与 NAPI 驱动

网卡驱动的核心是 **`struct net_device`** 与一组 **`net_device_ops`**，收包用
**NAPI**（中断 + 轮询混合）避免高包率下的**中断风暴**。内核视角见 [网络设备与
NAPI](0403_Linux_Kernel_Network_NAPI.md)、[sk\_buff](0398_Linux_Kernel_Network_SKB.md)。

## 骨架

``` c
struct my_priv { struct napi_struct napi; void __iomem *base; struct net_device *ndev; /* rx/tx ring */ };

static netdev_tx_t my_start_xmit(struct sk_buff *skb, struct net_device *ndev) {
    struct my_priv *p = netdev_priv(ndev);
    dma_addr_t da = dma_map_single(&p->pdev->dev, skb->data, skb->len, DMA_TO_DEVICE);   // 见 [DMA](0442_Driver_Hardware_DMA.md)
    /* 写 TX 描述符，通知硬件 doorbell */
    if (ring_full(p)) netif_stop_queue(ndev);                  // 队列满，暂停上层发送
    return NETDEV_TX_OK;                                       // 注意：返回 OK 后 skb 所有权归驱动，完成时 dev_kfree_skb
}
static const struct net_device_ops my_ops = { .ndo_open = my_open, .ndo_stop = my_stop, .ndo_start_xmit = my_start_xmit,
    .ndo_set_rx_mode = my_set_rx_mode, .ndo_set_mac_address = eth_mac_addr, .ndo_validate_addr = eth_validate_addr,
    .ndo_get_stats64 = my_get_stats64, .ndo_tx_timeout = my_tx_timeout };

probe():
    ndev = devm_alloc_etherdev_mqs(&pdev->dev, sizeof(struct my_priv), NTXQ, NRXQ);
    ndev->netdev_ops = &my_ops; ndev->ethtool_ops = &my_ethtool_ops; ndev->watchdog_timeo = 5 * HZ;
    ndev->features = NETIF_F_SG | NETIF_F_IP_CSUM | NETIF_F_RXCSUM | NETIF_F_TSO;       // 卸载能力，见 [TSO GSO GRO 卸载](0664_Linux_Perf_Offload.md)
    netif_napi_add(ndev, &p->napi, my_poll);                   // 6.1+ 默认 weight 64
    eth_hw_addr_random(ndev) 或 从 DT/EEPROM 读 MAC;  SET_NETDEV_DEV(ndev, &pdev->dev);
    register_netdev(ndev);                                     // 出现 eth0
```

## NAPI 流程

``` mermaid
flowchart TD
    A["硬件 收到 包 触发 RX 中断"] --> B["中断处理 关闭 RX 中断 napi_schedule 加入轮询列表"]
    B --> C["软中断 NET_RX 调用 napi poll 函数"]
    C --> D["poll 最多处理 budget 个包 从 RX ring 取描述符 构造 skb napi_gro_receive"]
    D --> E{"处理数 小于 budget 没有更多包"}
    E -->|是| F["napi_complete_done 重新使能 RX 中断"]
    E -->|否 还有包| C
```

图中：低流量时每包一次中断（延迟低）；高流量时**关中断改轮询**，在软中断里**批量**处理，降低中断开销与上下文切换；`budget`
防止单个设备饿死别的设备。

``` c
static int my_poll(struct napi_struct *napi, int budget) {
    struct my_priv *p = container_of(napi, struct my_priv, napi);
    int done = 0;
    while (done < budget && rx_desc_ready(p)) {
        struct sk_buff *skb = napi_alloc_skb(napi, len);
        /* dma_sync_single_for_cpu 后拷贝或使用 page_pool 零拷贝，填充 */
        skb->protocol = eth_type_trans(skb, p->ndev);
        skb->ip_summed = hw_csum_ok ? CHECKSUM_UNNECESSARY : CHECKSUM_NONE;
        napi_gro_receive(napi, skb);                           // 经 GRO 合并后送协议栈
        done++;
    }
    refill_rx_ring(p);
    if (done < budget && napi_complete_done(napi, done))
        enable_rx_irq(p);                                      // 注意先 complete 再开中断，避免竞态
    return done;
}
static irqreturn_t my_isr(int irq, void *id) { disable_rx_irq(p); napi_schedule(&p->napi); return IRQ_HANDLED; }
// open：napi_enable + 使能硬件 + netif_start_queue；stop：netif_stop_queue + napi_disable + 关硬件
```

## 关键点

| 点                                                  | 说明                                                                                                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `netdev_priv`                                      | 私有数据紧随 `net_device` 分配                                                                                                               |
| `netif_stop/wake_queue`（多队列 `netif_tx_stop_queue`） | **流控**：ring 满时停，TX 完成中断里 `netif_wake_queue`                                                                                          |
| TX 完成                                              | 回收描述符，`dev_kfree_skb_any`/`napi_consume_skb`；BQL：`netdev_tx_sent_queue`/`completed_queue`，见 [qdisc 队列规则](0754_Linux_Kernel_Qdisc.md) |
| RX 缓冲                                              | `page_pool`（高性能，支持 XDP）或 `netdev_alloc_skb`；对齐 `NET_IP_ALIGN`                                                                        |
| 校验和/分段卸载                                           | `features`、`skb->ip_summed`、`skb_is_gso`                                                                                             |
| 多队列                                                | 每队列独立 NAPI + 中断，`netif_set_real_num_tx_queues`，RSS 见 [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md)                               |
| 统计                                                 | `ndo_get_stats64`（`ip -s link`）、ethtool 统计，见 ethtool 接口                                                                              |
| 超时                                                 | `ndo_tx_timeout` 重置硬件（`watchdog_timeo`）                                                                                              |
| 并发                                                 | TX 有 `HARD_TX_LOCK`；RX 在 NAPI 软中断（同一 NAPI 不并发）；配置路径靠 `rtnl_lock`                                                                     |

## 调试

``` bash
ip -s -s link show eth0 ; ethtool -S eth0 ; cat /proc/net/softnet_stat ; cat /sys/class/net/eth0/{statistics/rx_dropped,carrier,operstate}
sudo trace-cmd record -e napi -e net -e skb sleep 3 ; sudo perf trace -e 'net:*' -a -- sleep 1
sudo bpftrace -e 'tracepoint:napi:napi_poll { @[args->work] = count(); }'          # budget 使用分布
dmesg | grep -iE 'eth0|NETDEV WATCHDOG|tx timeout'
```

`NETDEV WATCHDOG: eth0: transmit queue 0 timed out` →
发送卡住：硬件挂死/中断丢失/ring 管理错误；丢包与重传分析见
[丢包与重传分析](0332_Linux_Perf_PacketLoss.md)、[网络丢包案例](0695_Linux_Perf_CasePacketLoss.md)。

## Reference

  - [内核文档 NAPI](https://docs.kernel.org/networking/napi.html)
  - [net\_device 文档](https://docs.kernel.org/networking/netdevices.html)
