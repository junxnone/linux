-----

| Title     | Linux Kernel mac80211                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:05Z`                               |
| Updated @ | `2026-12-07T03:55:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/757) |

-----

# 无线 mac80211

Linux 无线子系统分层：**cfg80211**（配置 API 与监管域）、**mac80211**（**软 MAC**：实现 802.11
MAC 层的大部分逻辑）、**驱动**（芯片相关）、**nl80211**（给用户态的 netlink 接口）。用户态工具见 [Wi-Fi iw
与 wpa\_supplicant](0580_Tools_Networks_WiFi.md)。

## 分层

``` mermaid
flowchart TD
    A["用户态 iw wpa_supplicant hostapd"] -->|nl80211 netlink| B["cfg80211 配置 监管域 扫描 连接管理"]
    B --> C["mac80211 软 MAC 帧收发 速率控制 聚合 加密 电源管理 管理帧"]
    C --> D["驱动 iwlwifi ath9k mt76 通过 ieee80211_ops"]
    D --> E["硬件 射频 基带 固件"]
```

图中：**FullMAC** 芯片自己做 MAC 逻辑，驱动直接接 cfg80211；**SoftMAC** 芯片只做 PHY 和少量
MAC，其余由 **mac80211** 在内核实现，绝大多数常见 Wi-Fi 芯片是 SoftMAC。

## 关键角色

| 层              | 职责                                                                                                           |
| -------------- | ------------------------------------------------------------------------------------------------------------ |
| **cfg80211**   | 注册无线设备（`wiphy`）、接口类型（STA/AP/monitor/mesh/P2P）、扫描/认证/关联命令、监管域（regdb）                                          |
| **mac80211**   | 管理帧（beacon/probe/auth/assoc）、数据帧收发、**速率控制算法（minstrel\_ht）**、A-MPDU 聚合、QoS/WMM、加密（CCMP/GCMP，可硬件卸载）、省电、漫游、mesh |
| **驱动**         | 实现 `struct ieee80211_ops`：`tx`、`start/stop`、`config`、`sta_add`、`set_key`、`ampdu_action`、`sw_scan_*`          |
| **regulatory** | `wireless-regdb` 与 CRDA/内核 regdb，决定允许的信道、功率、DFS                                                              |

``` bash
iw phy                                          # wiphy 能力
iw reg get ; sudo iw reg set CN
iw dev wlan0 info ; iw dev wlan0 station dump   # 速率 minstrel 信息：tx bitrate、signal
sudo cat /sys/kernel/debug/ieee80211/phy0/netdev:wlan0/stations/*/rc_stats     # minstrel_ht 速率统计
cat /sys/kernel/debug/ieee80211/phy0/hwflags
ls /sys/class/ieee80211/ ; lsmod | grep -E 'mac80211|cfg80211|iwlwifi|ath|mt76'
dmesg | grep -iE 'wlan|iwlwifi|firmware'
```

## 帧收发路径（STA 模式，简）

``` mermaid
flowchart LR
    A["应用 socket 发送"] --> B["协议栈 netdev wlan0 ndo_start_xmit"]
    B --> C["mac80211 ieee80211_subif_start_xmit 转 802.11 帧 加 QoS WMM 选速率"]
    C --> D["驱动 ops->tx 提交硬件队列"]
    E["射频收到帧"] --> F["驱动 ieee80211_rx"] --> G["mac80211 解密 去聚合 转 802.3 交给协议栈"]
```

图中：mac80211 把 802.3 以太帧**转换为 802.11
帧**（加地址、QoS、加密），选择**速率**与**聚合**，交驱动发送；接收做逆过程。

## 速率控制与聚合

  - **minstrel\_ht**：对每个对端探测各速率（MCS）的成功率，选**期望吞吐最高**的速率；`rc_stats`
    展示每个速率的尝试/成功。
  - **A-MPDU/A-MSDU 聚合**：把多个 MPDU 聚合为一个物理帧，减少前导开销，是高吞吐的关键（需 Block Ack
    会话）。
  - 吞吐低时看：信号（`signal`）、速率、重传、信道占用（airtime），`iw dev wlan0 survey dump`。

## 调试

``` bash
sudo iw dev wlan0 set type monitor ; sudo ip link set wlan0 up
sudo tcpdump -i wlan0 -e -y IEEE802_11_RADIO          # 抓 802.11 帧（Radiotap），见 [Wireshark](0274_Tools_Networks_Wireshark.md)
sudo trace-cmd record -e mac80211 -e cfg80211 sleep 5
echo 'module mac80211 +p' | sudo tee /sys/kernel/debug/dynamic_debug/control      # 动态调试，见 [dynamic debug](0460_Driver_Debug_DynamicDebug.md)
sudo bpftrace -e 'kprobe:ieee80211_rx_napi { @rx = count(); }'
iw event -t                                           # 监听 nl80211 事件：关联、断开、漫游
```

## 开发新驱动的骨架

``` c
static const struct ieee80211_ops my_ops = {
    .tx = my_tx, .start = my_start, .stop = my_stop,
    .add_interface = my_add_if, .remove_interface = my_rm_if,
    .config = my_config, .configure_filter = my_filter,
    .set_key = my_set_key, .sta_add = my_sta_add, .ampdu_action = my_ampdu,
};
struct ieee80211_hw *hw = ieee80211_alloc_hw(sizeof(struct my_priv), &my_ops);
/* 设置 hw->wiphy->bands 支持的频段/速率，hw->flags */
ieee80211_register_hw(hw);                 // 注册后出现 wlan0
```

与 [Wi-Fi 驱动 cfg80211](0883_Linux_Driver_WifiCfg80211.md) 的 FullMAC
方式对比；固件加载见 [固件加载](0449_Driver_Hardware_Firmware.md)。

## 常见问题

| 现象           | 方向                                                                 |
| ------------ | ------------------------------------------------------------------ |
| 没有 5GHz/信道缺失 | 监管域、DFS，`iw reg get`                                               |
| 频繁断开         | 省电、漫游、固件 bug，`dmesg`、关闭 `power_save`                               |
| 速率低          | 信号、冲突、聚合、WPA 加密硬件卸载、驱动/固件版本                                        |
| AP 模式问题      | `hostapd`、信道选择、`nl80211` 能力（`iw list` 的 supported interface modes） |

## Reference

  - [Linux Wireless 文档](https://wireless.docs.kernel.org/)
  - [内核文档
    mac80211](https://docs.kernel.org/driver-api/80211/mac80211.html)
