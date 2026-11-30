-----

| Title     | Driver Media ALSA                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:27:34Z`                               |
| Updated @ | `2026-11-30T03:27:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/454) |

-----

# ALSA 音频

**ALSA（Advanced Linux Sound Architecture）**是 Linux 内核的音频子系统：声卡驱动、PCM
播放录音、混音器、MIDI。桌面上常见的 **PulseAudio / PipeWire** 是**用户态声音服务器**，建立在
ALSA 之上（应用 → PipeWire → ALSA → 声卡），负责混音、多应用共享、蓝牙等。理解 ALSA
对排查"没声音/杂音/设备不识别"很关键。设备节点与驱动绑定见 [总线 设备
驱动](0436_Driver_Model_Bus.md)。

## 层次

``` mermaid
flowchart TD
    A["应用 播放器 浏览器"] --> B["PipeWire 或 PulseAudio 声音服务器 混音 路由"]
    B --> C["alsa-lib 用户态 库 plugin"]
    C --> D["内核 ALSA 核心 dev snd pcmC0D0p controlC0"]
    D --> E["ASoC 或 HD-audio 驱动 声卡 codec 平台 DAI"]
    E --> F["硬件 声卡 编解码器 DAC ADC 麦克风阵列"]
    F --> G["扬声器 耳机 麦克风"]
```

图中：

  - 应用通常调用 PipeWire/PulseAudio，由它**混合多路音频**后一次性写入 ALSA，让多个程序同时发声；直接使用
    ALSA 的程序独占设备。
  - **alsa-lib**（`libasound`）提供用户 API 与插件（`dmix` 软混音、`plug` 格式转换）。
  - 内核节点：`/dev/snd/pcmC<卡>D<设备><p|c>`（播放/采集）、`controlC<卡>`（混音控制）、`timer`、`seq`（MIDI）。

## 重要概念

| 概念                                | 说明                                                            |
| --------------------------------- | ------------------------------------------------------------- |
| 卡（card）/设备（device）/子设备（subdevice） | `hw:0,0` = 卡 0 设备 0；HDMI 音频常是同一卡的另一设备（`hw:0,3`）               |
| PCM                               | 数字音频流；播放（playback）与采集（capture）流是分开的                           |
| 采样率、格式、通道                         | 如 48000 Hz、S16\_LE/S32\_LE、2 ch；硬件通常只支持有限组合                   |
| **period 与 buffer**               | 环形缓冲分成多个 period，每个 period 完成发一次中断；period 越小延迟越低、CPU/中断负载越高    |
| **xrun**                          | 缓冲区\*\*欠载（underrun，播放没数据）/过载（overrun，采集没人取）\*\*导致爆音；是实时性问题的标志 |
| Mixer / Control                   | 音量、静音、输入源选择、增益：`amixer` / `alsamixer`                         |
| UCM / topology                    | 描述复杂声卡（SoC、笔记本数字麦）的使用场景配置文件（`alsa-ucm-conf`）                  |

## 观察与测试

``` bash
aplay -l                                  # 播放设备：card 0: PCH [HDA Intel PCH], device 0: ALC3254 Analog
arecord -l                                # 录音设备
cat /proc/asound/cards ; cat /proc/asound/devices
ls /dev/snd/
cat /proc/asound/card0/pcm0p/sub0/hw_params     # 播放中：当前格式 rate period_size buffer_size
cat /proc/asound/card0/codec#0 | head           # HD-audio codec 信息
amixer -c 0 scontents                           # 所有混音控制
alsamixer -c 0                                  # 交互调音量/取消静音（M 键）
speaker-test -c2 -t wav -D hw:0,0               # 扬声器测试
aplay -D plughw:0,0 test.wav                    # 直接播放
arecord -D hw:0,0 -f S16_LE -r 48000 -c 2 -d 5 out.wav    # 录 5 秒
alsa-info.sh --no-upload                        # 收集系统声音配置信息（报告 bug 用）
pactl list short sinks ; wpctl status           # PulseAudio / PipeWire 视角
```

输出若 `aplay -l` 看不到卡：驱动未加载/固件缺失（笔记本新声卡常需 SOF 固件，见
[固件加载](0449_Driver_Hardware_Firmware.md)）。

## 内核驱动架构

### HD-audio（Intel HDA）

PC 上的主流声卡标准：控制器（`snd_hda_intel`）+ **codec**（Realtek ALC、Conexant）通过 HDA
总线连接；codec 描述其**节点图（widget）**，驱动据此构建 PCM 与混音。**每个笔记本的接线不同**，需要
**quirk（补丁）**，在 `sound/pci/hda/patch_realtek.c` 中按 PCI 子系统 ID
匹配，这就是"新笔记本没声音，升级内核就好了"的原因。

``` bash
cat /proc/asound/card0/codec#0 | grep -E 'Codec|Vendor Id|Subsystem Id'
echo 'options snd-hda-intel model=auto' | sudo tee /etc/modprobe.d/alsa.conf   # 试不同 model quirk
```

### ASoC（嵌入式 SoC 音频）

\*\*ASoC（ALSA System on Chip）\*\*把声卡拆成可复用的部件：

| 部件               | 说明                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------- |
| **Platform（平台）** | SoC 的 DMA 与 I2S 控制器，见 [DMA](0442_Driver_Hardware_DMA.md)                                |
| **CPU DAI**      | SoC 侧数字音频接口（I2S/PCM/TDM）                                                                |
| **Codec**        | 外部编解码器芯片（经 I2C/SPI 控制，经 I2S 传音频），见 [I2C](0443_Driver_Hardware_I2C.md)                   |
| **Machine（板级）**  | 把 CPU DAI 与 codec DAI 链接，设定时钟/格式，在设备树/ACPI 中描述，见 [设备树](0439_Driver_Model_DeviceTree.md) |
| **DAPM**         | 动态音频电源管理：只对信号路径上的部件上电，见 [电源管理](0448_Driver_Hardware_PowerManagement.md)                 |

x86 新机型常用 **SOF（Sound Open Firmware）**：DSP 固件处理音频，驱动
`snd_sof_pci_intel_*`，加载 `/lib/firmware/intel/sof/`、`sof-tplg/`。

## 调试"没声音"

``` bash
# 1. 内核识别了吗？
aplay -l ; dmesg -T | grep -iE 'snd|audio|sof|hda'       # 见 dmesg 文章
# 2. 混音器是否静音？
amixer -c 0 sget Master ; amixer -c 0 sset Master unmute
# 3. 选对输出设备（耳机/HDMI/扬声器）
wpctl status ; pactl list sinks short ; pactl set-default-sink <名称>
# 4. 服务器是否运行
systemctl --user status pipewire pipewire-pulse wireplumber       # 见 systemctl
# 5. 内核是否有该机型 quirk / 固件
lspci -nnk | grep -A3 -i audio                                     # 见 lspci
ls /lib/firmware/intel/sof* 2>/dev/null
```

| 现象                | 原因                                                                             |
| ----------------- | ------------------------------------------------------------------------------ |
| 只有 `Dummy Output` | 驱动未加载或未识别；固件缺失                                                                 |
| 扬声器无声而耳机有声        | Quirk/pin 配置，`hda-verb` 调试，或升级内核                                               |
| 爆音/断续             | xrun：缓冲太小/CPU 抢占；加大 period，实时优先级，见 [调度策略](0373_Linux_Kernel_Sched_RealTime.md) |
| 麦克风无声             | 输入源未选择/静音；隐私开关；数字麦需要 SOF 固件                                                    |
| 蓝牙耳机延迟大           | 编解码器（SBC/AAC/LDAC）与链路，不属于 ALSA                                                 |

## 常见问题

1.  **PulseAudio 与 PipeWire 区别**：PipeWire 是后继者，同时处理音频与视频流，兼容
    PulseAudio/JACK API；多数新发行版默认使用。
2.  **`Device or resource busy`**：某程序独占 `hw:` 设备；`fuser -v /dev/snd/*`，见
    [lsof](0252_Tools_Process_lsof.md)。
3.  **应用选哪个设备名**：`default`（走服务器）、`hw:X,Y`（直接硬件，格式必须完全匹配）、`plughw:`（自动转换）。
4.  **HDMI 音频不工作**：显卡驱动提供 HDMI 音频 codec，需显示器连接且开启；`aplay -l` 看 HDMI 设备。
5.  **低延迟专业音频**：JACK/PipeWire + 实时调度 + 小 period + `threadirqs`；见
    [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。
6.  **用户权限**：用户通过 `logind` 自动获得设备访问；旧环境需在 `audio` 组，见 [用户组与
    id](0205_Linux_Group.md)。

## 相关文章

  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [固件加载](0449_Driver_Hardware_Firmware.md)
  - [电源管理](0448_Driver_Hardware_PowerManagement.md)
