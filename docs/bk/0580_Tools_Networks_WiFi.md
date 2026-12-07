-----

| Title     | Tools Networks WiFi                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:12Z`                               |
| Updated @ | `2026-12-07T04:05:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/580) |

-----

# Wi-Fi iw 与 wpa\_supplicant

Linux 无线栈由内核的 **cfg80211/mac80211** 与用户态工具组成。`iw`
查看与配置无线设备，**wpa\_supplicant**
负责关联和认证（WPA/WPA2/WPA3、802.1X）。`NetworkManager`、`iwd`
都是它们的上层。内核实现见 [无线 mac80211](0757_Linux_Kernel_mac80211.md)。

## 栈结构

``` mermaid
flowchart TD
    A["NetworkManager nmcli 或 iwd"] --> B["wpa_supplicant 认证 密钥协商"]
    B --> C["nl80211 netlink 接口"]
    C --> D["cfg80211 配置框架"]
    D --> E["mac80211 软 MAC"]
    E --> F["无线驱动 iwlwifi ath9k"]
    F --> G["Wi-Fi 网卡 固件"]
```

图中：iw 与 wpa\_supplicant 通过 nl80211 与内核通信；NetworkManager
等封装它们。驱动与固件缺失（`/lib/firmware`）是 Wi-Fi
不工作的常见原因。

## iw

``` bash
iw dev                              # 无线接口
iw dev wlan0 link                   # 当前连接：SSID、信号、速率
iw dev wlan0 scan | grep -E 'SSID|signal|freq'
iw dev wlan0 station dump           # 连接统计
iw phy                              # 设备能力：频段、模式
iw reg get                          # 监管域
sudo iw reg set CN
sudo iw dev wlan0 set power_save off
sudo iw dev wlan0 set type monitor  # 监听模式（抓包）
iw list | grep -A10 'Supported interface modes'
```

## wpa\_supplicant 手动连接

``` bash
sudo ip link set wlan0 up
wpa_passphrase "MySSID" "password" | sudo tee /etc/wpa_supplicant/wpa_supplicant.conf
```

``` text
# wpa_supplicant.conf
ctrl_interface=/run/wpa_supplicant
update_config=1
network={
    ssid="MySSID"
    psk=64位十六进制
    key_mgmt=WPA-PSK
}
```

``` bash
sudo wpa_supplicant -B -i wlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
sudo dhclient wlan0                 # 或 dhcpcd / systemd-networkd 自动获取地址
wpa_cli -i wlan0 status
wpa_cli -i wlan0 scan_results
```

企业网络（802.1X EAP-PEAP）：`key_mgmt=WPA-EAP eap=PEAP identity=...
password=... phase2="auth=MSCHAPV2"`。

## 排错

| 现象          | 检查                                                               |
| ----------- | ---------------------------------------------------------------- |
| 没有 wlan0    | `lspci -k`/`lsusb` 看驱动；`dmesg \| grep -i firmware`；`rfkill list` |
| 被 rfkill 阻塞 | `sudo rfkill unblock wifi`                                       |
| 连接慢/断       | `iw dev wlan0 link` 信号；关闭省电；换 2.4/5 GHz                          |
| 看不到 5G 信道   | 监管域 `iw reg get`（DFS 信道）                                         |
| 认证失败        | `journalctl -u wpa_supplicant` 、`wpa_supplicant -d`              |

## 创建热点

``` bash
nmcli device wifi hotspot ifname wlan0 ssid MyAP password "12345678"
# 或 hostapd + dnsmasq，见 [DHCP 与 dnsmasq](0583_Tools_Networks_DHCPdnsmasq.md)
```

## 抓包

``` bash
sudo airmon-ng start wlan0     # 或 iw 设置 monitor 模式
sudo tcpdump -i wlan0mon -e
```

仅限自己的网络或获得授权的环境，见 [Wireshark](0274_Tools_Networks_Wireshark.md)。配置的高层工具见
[nmcli](0579_Tools_Networks_nmcli.md)。

## Reference

  - [Linux Wireless 文档](https://wireless.docs.kernel.org/)
  - `man iw`、`man wpa_supplicant`
