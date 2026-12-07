-----

| Title     | Linux Driver EthtoolOps                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:43:50Z`                               |
| Updated @ | `2026-12-07T03:45:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/879) |

-----

# ethtool 接口

用户态 [ethtool](0575_Tools_Networks_ethtool.md) 通过 **netlink（ethtool
genl）/旧 ioctl** 调用驱动提供的 **`struct
ethtool_ops`**：查询/设置链路参数、ring、队列、offload、统计、EEPROM、自检。写网卡驱动要实现这些回调，用户才能管理网卡。网卡驱动骨架见
[net\_device 与 NAPI 驱动](0878_Linux_Driver_NetDevNAPI.md)。

## 回调与命令对应

| 用户命令                                                 | 回调                                                     | 说明                                          |
| ---------------------------------------------------- | ------------------------------------------------------ | ------------------------------------------- |
| `ethtool eth0`                                       | `get_link_ksettings`                                   | 速率、双工、自协商、支持/通告模式（`ethtool_link_ksettings`） |
| `ethtool -s eth0 speed 1000 duplex full autoneg off` | `set_link_ksettings`                                   | 配置链路                                        |
| `ethtool -i eth0`                                    | `get_drvinfo`                                          | 驱动名、版本、固件、总线信息                              |
| `ethtool -g/-G`                                      | `get_ringparam/set_ringparam`                          | RX/TX ring 大小                               |
| `ethtool -l/-L`                                      | `get_channels/set_channels`                            | 队列（通道）数                                     |
| `ethtool -c/-C`                                      | `get_coalesce/set_coalesce`                            | 中断合并                                        |
| `ethtool -k/-K`                                      | 通过 `netdev->features`/`hw_features`                    | offload 开关                                  |
| `ethtool -S`                                         | `get_strings` + `get_sset_count` + `get_ethtool_stats` | 驱动私有统计                                      |
| `ethtool -p`                                         | `set_phys_id`                                          | 闪灯定位端口                                      |
| `ethtool -e/-E`                                      | `get_eeprom/set_eeprom`                                | EEPROM                                      |
| `ethtool -m`                                         | `get_module_info/get_module_eeprom`                    | SFP/QSFP 模块 DOM                             |
| `ethtool -t`                                         | `self_test`                                            | 自检                                          |
| `ethtool -x/-X`、`-N`                                 | `get_rxfh/set_rxfh`、`get_rxnfc/set_rxnfc`              | RSS 哈希、流分类                                  |
| `ethtool -a/-A`                                      | `get_pauseparam/set_pauseparam`                        | 以太网流控                                       |
| `ethtool -r`                                         | `nway_reset`                                           | 重新自协商                                       |
| `ethtool -W`                                         | `set_wol`                                              | 魔术包唤醒                                       |
| `ethtool -T`                                         | `get_ts_info`                                          | 时间戳（PTP），见 [PTP 精确时间](0591_Tools_OS_PTP.md) |

## 实现示例

``` c
static int my_get_link_ksettings(struct net_device *ndev, struct ethtool_link_ksettings *cmd) {
    struct my_priv *p = netdev_priv(ndev);
    phy_ethtool_ksettings_get(ndev->phydev, cmd);              // 有 PHY：委托给 phylib，见 [PHY 与 phylib](0880_Linux_Driver_Phylib.md)
    return 0;
}
static void my_get_drvinfo(struct net_device *ndev, struct ethtool_drvinfo *info) {
    strscpy(info->driver, "mydrv", sizeof info->driver);
    strscpy(info->version, "1.0", sizeof info->version);
    strscpy(info->bus_info, dev_name(ndev->dev.parent), sizeof info->bus_info);
}
static const char my_stat_names[][ETH_GSTRING_LEN] = { "rx_fifo_errors", "tx_underrun", "rx_page_alloc_fail" };
static int my_get_sset_count(struct net_device *ndev, int sset) { return sset == ETH_SS_STATS ? ARRAY_SIZE(my_stat_names) : -EOPNOTSUPP; }
static void my_get_strings(struct net_device *ndev, u32 sset, u8 *data) { if (sset == ETH_SS_STATS) memcpy(data, my_stat_names, sizeof my_stat_names); }
static void my_get_stats(struct net_device *ndev, struct ethtool_stats *st, u64 *data) { struct my_priv *p = netdev_priv(ndev); data[0] = p->rx_fifo_errors; data[1] = p->tx_underrun; data[2] = p->rx_alloc_fail; }
static int my_set_ringparam(struct net_device *ndev, struct ethtool_ringparam *ring, struct kernel_ethtool_ringparam *kring, struct netlink_ext_ack *extack) {
    if (ring->rx_pending > MAX_RING || ring->tx_pending > MAX_RING) return -EINVAL;
    /* 重新分配 ring：先 stop，再 realloc，再 start；失败要能回滚 */
    return 0;
}
static const struct ethtool_ops my_ethtool_ops = {
    .supported_coalesce_params = ETHTOOL_COALESCE_USECS | ETHTOOL_COALESCE_MAX_FRAMES,
    .get_drvinfo = my_get_drvinfo, .get_link = ethtool_op_get_link,
    .get_link_ksettings = my_get_link_ksettings, .set_link_ksettings = phy_ethtool_set_link_ksettings,
    .get_strings = my_get_strings, .get_sset_count = my_get_sset_count, .get_ethtool_stats = my_get_stats,
    .get_ringparam = my_get_ringparam, .set_ringparam = my_set_ringparam, .get_channels = my_get_channels, .set_channels = my_set_channels,
};
ndev->ethtool_ops = &my_ethtool_ops;                           // probe 里设置
```

## 流程（netlink 版本）

``` mermaid
flowchart LR
    A["ethtool 命令"] -->|genl 消息 ETHTOOL_MSG_LINKMODES_GET| B["内核 ethtool netlink net/ethtool"]
    B -->|查找 net_device 调用 ethtool_ops 回调| C["驱动 回调 读 写 硬件 或 phylib"]
    C -->|填充 属性 返回| B
    B -->|通知 多播 变化| D["ethtool --monitor 订阅"]
```

图中：新内核用 **ethtool netlink（genl）**，消息结构化、可扩展，并带**通知**机制；老接口 `SIOCETHTOOL`
ioctl 仍兼容。见 [netlink](0755_Linux_Kernel_Netlink.md)。

## 设计要点

| 点                           | 说明                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `-ENOTSUPP/-EOPNOTSUPP`     | 不支持的功能返回，用户态会提示 "Operation not supported"                                                                     |
| `supported_coalesce_params` | 声明支持哪些合并参数，核心会拒绝其他                                                                                            |
| 锁                           | 回调在 `rtnl_lock` 下执行（大多数），可睡眠；`ndo`/`ethtool` 与数据路径要同步                                                         |
| ring/channel 变更             | 需要**暂停设备、释放/重建缓冲、恢复**，失败要回滚到旧配置                                                                               |
| 统计                          | 名字稳定（监控依赖）；用 `u64`；与 `ndo_get_stats64`（标准字段）区分                                                                |
| 链路状态                        | `netif_carrier_on/off`、`phylink`（SFP/PHY 统一框架）报告                                                              |
| 新增特性                        | 通过 `ethtool_ops` 新回调或 `ethtool_netdev_ops` + `ETHTOOL_*` 扩展；文档 `Documentation/networking/ethtool-netlink.rst` |
| 测试                          | `ethtool -d`（寄存器 dump，需 `get_regs`）、kselftest `drivers/net/`                                                  |

## 常用调试

``` bash
ethtool -i eth0 ; ethtool -S eth0 | head ; ethtool --show-ring eth0 ; ethtool --show-channels eth0
ethtool --monitor                                              # 订阅链路/参数变化通知（netlink）
sudo strace -e sendmsg,recvmsg ethtool eth0 2>&1 | head        # 看 netlink 交互
```

PHY 与链路见 [PHY 与 phylib](0880_Linux_Driver_Phylib.md)；网络性能调优中的使用见
[ethtool](0575_Tools_Networks_ethtool.md)、[网卡多队列 RSS RPS
RFS](0663_Linux_Perf_NICQueues.md)。

## Reference

  - [内核文档 ethtool
    netlink](https://docs.kernel.org/networking/ethtool-netlink.html)
  - [ethtool
    驱动接口](https://docs.kernel.org/networking/ethtool-netlink.html)
