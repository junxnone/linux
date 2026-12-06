-----

| Title     | Desktop Audio                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:11Z`                               |
| Updated @ | `2026-12-06T03:14:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/598) |

-----

# 声音 PipeWire 与 PulseAudio

Linux 音频栈分层：**内核 ALSA 驱动** → **声音服务器**（PulseAudio 或新的 **PipeWire**）→
应用。PipeWire 统一了音频（替代 PulseAudio 与 JACK）和视频流（屏幕录制），已是 Ubuntu
22.10+、Fedora 的默认。ALSA 驱动见 [ALSA 音频](0454_Driver_Media_ALSA.md)。

## 架构

``` mermaid
flowchart TD
    A["应用 浏览器 播放器 游戏"] --> B["PulseAudio 兼容层 pipewire-pulse"]
    A2["JACK 应用"] --> C["pipewire-jack"]
    B --> D["PipeWire 核心图"]
    C --> D
    D --> E["WirePlumber 会话管理 策略"]
    D --> F["ALSA 内核驱动 声卡 USB 蓝牙"]
```

图中：应用用 Pulse 或 JACK 接口，PipeWire 把它们放进同一个媒体图；**WirePlumber**
决定设备连接、默认输出；底层仍是 ALSA 设备或蓝牙 A2DP。

## 查看与控制

``` bash
pactl info | grep 'Server Name'          # 显示 PulseAudio (on PipeWire x.y)
wpctl status                             # PipeWire/WirePlumber：设备、sink、source、流
wpctl set-default 52                     # 设置默认输出（id 来自 status）
wpctl set-volume @DEFAULT_AUDIO_SINK@ 0.5
wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
pactl list short sinks / sources
pactl set-sink-volume @DEFAULT_SINK@ 60%
pw-cli ls Node ; pw-top                  # 实时负载
pw-record out.wav ; pw-play x.wav
pavucontrol                              # 图形界面
alsamixer -c 0                           # ALSA 层音量与静音
aplay -l                                 # 声卡列表
```

## 常见问题

| 现象      | 处理                                                                                                                                            |
| ------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| 没声音     | `alsamixer` 是否静音；`wpctl status` 默认输出；选对 profile（HDMI/Analog）                                                                                  |
| 前面板耳机无声 | `alsamixer` 选 Auto-Mute Mode；见 [前置耳机无声](0101_Ubuntu_Issues_FrontHeadPhoneNotWorking.md)、[USB 耳机无声](0096_Ubuntu_Issues_USBHeadphoneNoSound.md) |
| 蓝牙音质差   | 切换到 A2DP profile，见 [蓝牙 bluetoothctl](0593_Desktop_Bluetooth.md)                                                                               |
| 爆音/延迟   | 调整 `default.clock.quantum`，或 WirePlumber 禁用 suspend                                                                                           |
| 服务没启动   | `systemctl --user status pipewire pipewire-pulse wireplumber`                                                                                 |
| 应用占用设备  | `fuser -v /dev/snd/*`、`lsof /dev/snd/*`                                                                                                       |

## 重启音频服务

``` bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

## 对比

| 项目      | PulseAudio    | PipeWire                             |
| ------- | ------------- | ------------------------------------ |
| 延迟      | 较高            | 低，可到专业音频级                            |
| JACK 兼容 | 需另装           | 内置                                   |
| 视频/屏幕共享 | 无             | 有（Wayland 屏幕捕获依赖它）                   |
| 配置      | `/etc/pulse/` | `~/.config/pipewire/`、`wireplumber/` |

## Reference

  - [PipeWire](https://pipewire.org/)
  - [ArchWiki PipeWire](https://wiki.archlinux.org/title/PipeWire)
