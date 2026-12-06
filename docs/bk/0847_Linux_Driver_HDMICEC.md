-----

| Title     | Linux Driver HDMICEC                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:30:26Z`                               |
| Updated @ | `2026-12-06T04:30:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/847) |

-----

# HDMI 与 CEC

**HDMI** 传输音视频；其辅助通道包括 **DDC（I2C，读 EDID）**、**HPD（热插拔检测）**、**CEC（Consumer
Electronics Control，单线总线，设备间遥控互通：电视开机联动、遥控器透传）**、**HDCP（内容保护）**。Linux 的
HDMI 输出属于 [DRM 与 KMS](0453_Driver_Media_DRM.md)，CEC 有独立的 **CEC
子系统**（`/dev/cec0`）。

## HDMI 信号链

``` mermaid
flowchart LR
    A["GPU 显示控制器 CRTC 编码器"] --> B["HDMI TX PHY TMDS FRL 通道 视频 音频 InfoFrame"]
    B <-->|DDC I2C EDID 读取 SCDC| C["显示器 TV"]
    B <-->|HPD 热插拔 电平| C
    B <-->|CEC 单线 总线| C
    D["ALSA 音频 HDMI codec 通过 hdmi-codec"] --> B
```

图中：视频由 DRM/KMS 模式设置驱动，**EDID** 通过 DDC 读取显示器能力（分辨率、色彩、音频、HDR）；**音频**经
ASoC/ALSA 的 HDMI 编解码接口嵌入同一链路；**CEC** 是独立的控制通道。

## 查看视频与 EDID

``` bash
for c in /sys/class/drm/card*-HDMI-*; do echo "$c $(cat $c/status) $(cat $c/enabled)"; done
modetest -c ; sudo apt install edid-decode ; cat /sys/class/drm/card0-HDMI-A-1/edid | edid-decode
xrandr --verbose | grep -A3 HDMI ; drm_info 2>/dev/null | head -50
# 强制模式/忽略 EDID（内核参数）：video=HDMI-A-1:1920x1080@60e   drm.edid_firmware=HDMI-A-1:edid/1920x1080.bin
dmesg | grep -iE 'hdmi|edid|hpd'
```

HDMI 2.0/2.1 的 **SCDC**（Status and Control Data Channel）用于 4K60、**FRL
高带宽模式**协商、**scrambling**；**HDCP**
需要硬件/固件支持（`/sys/class/drm/.../content_protection`）。

## CEC 使用

``` bash
sudo apt install v4l-utils cec-utils
ls /dev/cec* ; cec-ctl -d /dev/cec0 --info
sudo cec-ctl --playback -p 1.0.0.0 --osd-name 'MyBox'         # 注册为播放设备，物理地址由 EDID 得到
sudo cec-ctl --tv ... ; cec-ctl --show-topology                # 拓扑
cec-ctl --image-view-on --to 0                                  # 开启电视（逻辑地址 0 = TV）
cec-ctl --standby --to 0                                        # 让 TV 待机
cec-ctl --active-source phys-addr=1.0.0.0                       # 切到本设备输入
cec-follower -d /dev/cec0 -v                                    # 作为被控设备，响应 CEC 消息
cec-compliance -d /dev/cec0                                     # 一致性测试
echo 'on 0' | cec-client -s -d 1                                # libcec 的 cec-client（Raspberry Pi）
```

| 概念       | 说明                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------- |
| **逻辑地址** | 设备类型：0 TV、1/2/9 录制、3/6/7/10 调谐器、4/8/11 播放（Playback）、5 音频系统                                                          |
| **物理地址** | 设备在 HDMI 拓扑树中的位置 `1.0.0.0`，从 EDID 中获取，**拓扑变化要更新**                                                                   |
| 常用消息     | `Image View On/Text View On`、`Standby`、`Active Source`、`Routing Change`、`User Control Pressed`（遥控键）、`Give OSD Name` |
| RC 透传    | CEC 遥控键映射为 **input 事件**（`/dev/input/event*`，`CEC_CAP_RC`），见 [input 子系统](0829_Linux_Driver_Input.md)                 |

## 驱动

CEC 可由**显示控制器驱动**实现（`cec_adap_ops`）：

``` c
static const struct cec_adap_ops my_cec_ops = { .adap_enable = my_enable, .adap_log_addr = my_log_addr,
    .adap_transmit = my_transmit, .adap_status = my_status };
adap = cec_allocate_adapter(&my_cec_ops, priv, "my-cec", CEC_CAP_DEFAULTS | CEC_CAP_CONNECTOR_INFO, 1);
cec_register_adapter(adap, dev);
// 收到帧：cec_received_msg(adap, &msg); 发送完成：cec_transmit_done(adap, status, 0,0,0,0);
// 物理地址：cec_s_phys_addr_from_edid(adap, edid)；热插拔 cec_phys_addr_invalidate
```

外部 CEC 控制器：`cec-gpio`（GPIO 位级软件实现，设备树 `cec-gpios`）、`cec-pin` 框架、USB CEC
适配器（Pulse-Eight，`pulse8-cec` 串口驱动）、Raspberry Pi `vc4-hdmi`。GPIO 见
[GPIO](0445_Driver_Hardware_GPIO.md)。

``` dts
cec { compatible = "cec-gpio"; cec-gpios = <&gpio 7 (GPIO_ACTIVE_HIGH | GPIO_OPEN_DRAIN)>; hdmi-phandle = <&hdmi>; };
```

## 常见问题

| 现象          | 原因                                                                                                                                  |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| 插上 HDMI 无画面 | HPD 未检测、EDID 读取失败（DDC/I2C 总线、线缆质量）、分辨率超出；强制 `video=` 参数                                                                             |
| 4K60 花屏/闪   | HDMI 线规格不足（需 HDMI 2.0/2.1 认证线）、带宽/色度子采样（YCbCr 4:2:0）、SCDC 配置                                                                        |
| 没有声音        | 显示器 EDID 不含音频、ALSA HDMI 设备选择（`aplay -l`、`aplay -D plughw:0,3`）、PipeWire profile，见 [声音 PipeWire 与 PulseAudio](0598_Desktop_Audio.md) |
| CEC 无效      | 电视未开启 CEC（厂商命名：Anynet+/Bravia Sync/SimpLink）、线缆未接 CEC 引脚（部分廉价线）、逻辑地址冲突                                                              |
| EDID 异常/错误  | KVM/切换器/扩展坞破坏 EDID；`drm.edid_firmware` 注入固定 EDID                                                                                    |
| 睡眠恢复后丢显示    | 驱动 resume 与热插拔处理，见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)                                                                           |

## Reference

  - [内核文档
    CEC](https://docs.kernel.org/userspace-api/media/cec/cec-api.html)
  - [HDMI 规范](https://www.hdmi.org/)
