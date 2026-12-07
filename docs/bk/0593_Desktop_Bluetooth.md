-----

| Title     | Desktop Bluetooth                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:13:35Z`                               |
| Updated @ | `2026-12-07T03:37:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/593) |

-----

# 蓝牙 bluetoothctl

Linux 蓝牙协议栈是 **BlueZ**，由内核蓝牙驱动 + `bluetoothd` 守护进程组成，命令行工具为
`bluetoothctl`。音频设备通过 PipeWire/PulseAudio 接入，见 [声音 PipeWire 与
PulseAudio](0598_Desktop_Audio.md)。

## 准备

``` bash
sudo apt install bluez
sudo systemctl enable --now bluetooth
rfkill list bluetooth ; sudo rfkill unblock bluetooth
lsusb | grep -i bluetooth ; dmesg | grep -i bluetooth
```

## 配对连接

``` bash
bluetoothctl
[bluetooth]# power on
[bluetooth]# agent on
[bluetooth]# default-agent
[bluetooth]# scan on                 # 搜索，记下 MAC
[bluetooth]# pair AA:BB:CC:DD:EE:FF
[bluetooth]# trust AA:BB:CC:DD:EE:FF # 信任后可自动重连
[bluetooth]# connect AA:BB:CC:DD:EE:FF
[bluetooth]# devices / info AA:BB:CC:DD:EE:FF
[bluetooth]# disconnect / remove AA:BB:CC:DD:EE:FF
```

| 命令                       | 作用           |
| ------------------------ | ------------ |
| `power on/off`           | 开关控制器        |
| `scan on/off`            | 开始/停止扫描      |
| `pair` `trust` `connect` | 配对 / 信任 / 连接 |
| `remove`                 | 删除配对（排错常用）   |
| `devices` `info`         | 列表 / 详情      |

## 排错

  - **连接后没声音**：检查 profile（A2DP 高音质 / HSP/HFP 通话），用 `pavucontrol` 或
    `wpctl status` 切换。
  - **无法配对**：`remove` 后重新配对；重启 `bluetooth` 服务；`btmon` 抓取 HCI 日志。
  - **休眠后不工作**：`sudo systemctl restart bluetooth`，或在
    `/etc/bluetooth/main.conf` 设置 `AutoEnable=true`。
  - 驱动固件缺失：`dmesg` 提示 firmware，安装 `linux-firmware`。

<!-- end list -->

``` mermaid
flowchart LR
    A["bluetoothctl"] --> B["bluetoothd BlueZ D-Bus"]
    B --> C["内核 HCI 蓝牙驱动"]
    C --> D["蓝牙芯片"]
    B --> E["PipeWire A2DP 音频"]
```

图中：bluetoothctl 通过 D-Bus 控制 bluetoothd，后者调用内核 HCI 层；音频由 PipeWire 作为 A2DP
sink/source 处理。

## Reference

  - [BlueZ](http://www.bluez.org/)
  - [ArchWiki Bluetooth](https://wiki.archlinux.org/title/Bluetooth)
