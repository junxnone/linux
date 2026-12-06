-----

| Title     | Linux Driver WifiCfg80211                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:28Z`                               |
| Updated @ | `2026-12-06T04:44:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/883) |

-----

# Wi-Fi 驱动 cfg80211

Wi-Fi 驱动有两种架构：**SoftMAC**（驱动基于 **mac80211**，MAC 逻辑在内核，见 [无线
mac80211](0757_Linux_Kernel_mac80211.md)）与 **FullMAC**（芯片/固件完成
MAC，驱动直接对接 **cfg80211**）。本文讲 **FullMAC / cfg80211
驱动**：驱动实现 **`cfg80211_ops`**，向上被
`nl80211`、`wpa_supplicant`、`iw` 使用。

## 分层对比

``` mermaid
flowchart TD
    U["用户态 wpa_supplicant iw hostapd NetworkManager"] -->|nl80211 netlink| C["cfg80211 配置 监管域 扫描 认证关联 ioctl 替代"]
    C --> S["SoftMAC 路径 mac80211 内核实现 MAC 驱动 ieee80211_ops 如 ath9k mt76 iwlwifi"]
    C --> F["FullMAC 路径 驱动直接实现 cfg80211_ops 固件做 MAC 如 brcmfmac 厂商 SDIO USB"]
    S --> H1["硬件 只做 PHY"]
    F --> H2["硬件固件 完整 MAC 802.11 管理 在 芯片内"]
```

图中：**cfg80211** 是统一的配置接口；SoftMAC 驱动通过 mac80211 间接使用它；**FullMAC 驱动直接实现
cfg80211\_ops**，命令基本转发给固件（命令/事件通道），Linux 侧只做通道与数据路径。

## 关键对象与回调

``` c
static struct cfg80211_ops my_cfg_ops = {
    .scan = my_scan,                       // 触发扫描；完成后 cfg80211_scan_done()
    .connect = my_connect, .disconnect = my_disconnect,      // STA 连接/断开（FullMAC：固件完成认证关联）
    .add_key = my_add_key, .del_key = ..., .set_default_key = ...,
    .set_wiphy_params = ..., .set_tx_power = ..., .get_station = my_get_station,
    .change_virtual_intf = ..., .start_ap = my_start_ap, .stop_ap = ...,       // AP 模式
    .set_power_mgmt = my_set_pm, .set_pmksa = ..., .set_bitrate_mask = ...,
};
wiphy = wiphy_new(&my_cfg_ops, sizeof(struct my_priv));
wiphy->interface_modes = BIT(NL80211_IFTYPE_STATION) | BIT(NL80211_IFTYPE_AP) | BIT(NL80211_IFTYPE_P2P_CLIENT);
wiphy->bands[NL80211_BAND_2GHZ] = &my_band_2ghz; wiphy->bands[NL80211_BAND_5GHZ] = &my_band_5ghz;   // 信道、速率、HT/VHT/HE 能力
wiphy->cipher_suites = my_ciphers; wiphy->n_cipher_suites = ARRAY_SIZE(my_ciphers);
wiphy->flags |= WIPHY_FLAG_HAS_REMAIN_ON_CHANNEL | WIPHY_FLAG_SUPPORTS_FW_ROAM;
wiphy_register(wiphy);                                      // 出现在 iw phy
wdev = &priv->wdev; wdev->wiphy = wiphy; wdev->iftype = NL80211_IFTYPE_STATION;
// net_device：ndev->ieee80211_ptr = wdev; register_netdev(ndev)
```

**事件**从固件到内核：驱动解析固件事件后调用
`cfg80211_connect_result()`、`cfg80211_disconnected()`、`cfg80211_inform_bss_frame()`（扫描结果）、`cfg80211_scan_done()`、`cfg80211_roamed()`、`cfg80211_new_sta()`（AP
有新客户端）、`cfg80211_ready_on_channel()` 等，上层才能得到状态。

## 数据与固件通路

| 通路       | 说明                                                                                                                               |
| -------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **总线**   | **SDIO**（嵌入式常见，如 Broadcom `brcmfmac`、Marvell `mwifiex`）、**USB**、**PCIe**；带宽/延迟/唤醒特性不同                                            |
| 控制通道     | 驱动与固件的命令/事件（`fweh`、`MSGBUF`、`BCDC`、`HTC/WMI`（ath10k/11k 属 SoftMAC 变体））                                                           |
| 数据通道     | `skb` 经 `ndo_start_xmit` → 总线 DMA/FIFO → 固件；RX 反向                                                                                |
| **固件加载** | `request_firmware("brcm/brcmfmac43455-sdio.bin")` + `nvram` 板级校准文件，见 [固件加载](0449_Driver_Hardware_Firmware.md)                    |
| 电源       | SDIO 中断/`WOWL`（Wake-on-WLAN）、省电 `set_power_mgmt`，见 [SD 与 MMC](0833_Linux_Driver_SDMMC.md)、[系统睡眠流程](0799_Linux_Kernel_Suspend.md) |

## 监管域

cfg80211
统一管理**监管域（regulatory）**：`wireless-regdb`（`/lib/firmware/regulatory.db`）规定**各国允许的信道/功率/DFS**；驱动声明
`REGULATORY_STRICT_REG` / `REGULATORY_WIPHY_SELF_MANAGED`（固件自己管理，如
Intel）。

``` bash
iw reg get ; sudo iw reg set CN ; iw phy phy0 info | grep -A20 Frequencies ; iw dev wlan0 info
```

## 调试

``` bash
iw list ; iw dev ; iw dev wlan0 scan | head ; iw event -t                 # nl80211 事件流
sudo wpa_supplicant -d -i wlan0 -c wpa.conf                                # 详细认证过程，见 [Wi-Fi iw 与 wpa_supplicant](0580_Tools_Networks_WiFi.md)
dmesg | grep -iE 'brcmf|cfg80211|wlan|firmware'
sudo trace-cmd record -e cfg80211 -e brcmfmac sleep 5 ; echo 'module brcmfmac +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
sudo cat /sys/kernel/debug/ieee80211/phy0/* 2>/dev/null ; sudo cat /sys/kernel/debug/brcmfmac/*/* 2>/dev/null
```

| 现象                                                | 原因                                                                                  |
| ------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 固件加载失败 `brcmf_fw_alloc_request: ... no such file` | 缺固件/nvram，板型专用 NVRAM（`.txt`/`.clm_blob`），见 [固件加载](0449_Driver_Hardware_Firmware.md) |
| 扫描无结果                                             | 监管域限制信道、固件未就绪、天线/射频、`rfkill`                                                        |
| 连接后掉线/漫游问题                                        | 固件省电、`ndo`/事件处理 bug、WPA3/PMF 兼容；更新固件                                                |
| SDIO 通信错误 `-110`、`mmc1: error`                    | 时钟速率/信号完整性，降速，见 [SD 与 MMC](0833_Linux_Driver_SDMMC.md)                              |
| AP 模式问题                                           | 固件不支持特定模式；`iw list` 的 *supported interface modes* 与 *valid interface combinations*  |
| 吞吐低                                               | 总线瓶颈（SDIO 25–50MB/s）、聚合、信道                                                          |

SoftMAC 与 FullMAC 对比选择：新芯片以
SoftMAC（主线驱动）居多（Intel、MediaTek、Realtek、Qualcomm
Atheros）；FullMAC
常见于**嵌入式模组**（Broadcom/Cypress/Infineon、Marvell），固件闭源，功能受固件限制。

## Reference

  - [内核文档
    cfg80211](https://docs.kernel.org/driver-api/80211/cfg80211.html)
  - [Linux Wireless](https://wireless.docs.kernel.org/)
