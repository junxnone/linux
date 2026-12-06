-----

| Title     | Linux Driver ASoC                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:30:19Z`                               |
| Updated @ | `2026-12-06T04:30:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/846) |

-----

# ASoC 音频

**ASoC（ALSA System on Chip）** 是针对**嵌入式 SoC 音频**的 ALSA
子框架：把一个音频通路拆成**可复用的三类组件**——**平台（Platform/CPU
DAI+DMA）**、**编解码器（Codec）**、**机器（Machine）驱动**，通过 **DAI
链接**组合。避免为每块板子重写整套驱动。桌面 ALSA 见 [ALSA
音频](0454_Driver_Media_ALSA.md)。

## 三类驱动

``` mermaid
flowchart LR
    A["Platform CPU DAI SoC I2S SAI TDM 控制器 + DMA 引擎"] -->|I2S PCM TDM 数字音频线 BCLK LRCLK DATA| B["Codec 驱动 ADC DAC 放大器 混音器 控制 I2C SPI"]
    C["Machine 驱动 板级 把 CPU DAI 与 Codec DAI 链接 路由 时钟 GPIO 耳机检测"] -.配置.-> A
    C -.配置.-> B
    B --> D["喇叭 麦克风 耳机"]
```

图中：**CPU DAI** 与 **Codec DAI** 通过数字音频接口（I2S/TDM/PDM）相连，**Machine
驱动**（或设备树的
`simple-audio-card`/`audio-graph-card`）声明谁连谁、采样率/主从/时钟、DAPM
路由。

| 组件                     | 职责                                                                                                        |
| ---------------------- | --------------------------------------------------------------------------------------------------------- |
| **Platform / CPU DAI** | SoC 上的音频接口控制器（I2S、SAI、PDM）与 DMA（`snd_dmaengine_pcm`）                                                      |
| **Codec**              | 外部/内置编解码器芯片（WM8960、TLV320AIC3x、RT5640、MAX98357A），平台无关，**可复用**；寄存器通过 [regmap](0816_Linux_Driver_Regmap.md) |
| **Machine**            | 板级连接：时钟、功放使能 GPIO、耳机插拔检测（jack）、DAPM 路由                                                                    |
| **DPCM**（Dynamic PCM）  | 动态后端链接，用于 DSP/调制解调器等复杂路由（前端 FE → DSP → 后端 BE）                                                             |

## 设备树（simple-audio-card）

``` dts
sound {
    compatible = "simple-audio-card";
    simple-audio-card,name = "wm8960-audio";
    simple-audio-card,format = "i2s";
    simple-audio-card,bitclock-master = <&dailink_codec>;
    simple-audio-card,frame-master = <&dailink_codec>;
    simple-audio-card,widgets = "Headphone", "Headphone Jack", "Speaker", "Speaker";
    simple-audio-card,routing = "Headphone Jack", "HP_L", "Headphone Jack", "HP_R", "Speaker", "SPK_LP", "Speaker", "SPK_LN";
    simple-audio-card,cpu { sound-dai = <&sai2>; };
    dailink_codec: simple-audio-card,codec { sound-dai = <&wm8960>; clocks = <&mclk>; };
};
&i2c1 { wm8960: codec@1a { compatible = "wlf,wm8960"; reg = <0x1a>; #sound-dai-cells = <0>; clocks = <&mclk>; clock-names = "mclk"; }; };
```

主从（`bitclock-master`/`frame-master`）、MCLK
频率、数据格式（I2S/左对齐/DSP）要**两端一致**，错误会导致无声/噪声/变调。时钟见
[clk 子系统](0818_Linux_Driver_Clk.md)，引脚复用见 [pinctrl
子系统](0817_Linux_Driver_Pinctrl.md)。

## DAPM：动态音频电源管理

DAPM（Dynamic Audio Power Management）把**音频通路**建模为
**widget（电源开关/混音器/放大器）与路由**图，**只给有活动通路的部件上电**，自动省电；输入/输出
widget（Speaker、Mic、Headphone）与路由在 machine/DT 里声明。

``` bash
aplay -l ; arecord -l ; cat /proc/asound/cards ; ls /proc/asound/card0/
amixer -c 0 contents | head -40 ; alsamixer -c 0                       # 混音控件：音量、开关、路由（codec 提供）
amixer -c 0 cset name='Headphone Playback Volume' 100
sudo cat /sys/kernel/debug/asoc/*/dapm/*                               # 各 widget 电源状态（debugfs）
sudo cat /sys/kernel/debug/asoc/dais ; sudo cat /sys/kernel/debug/asoc/components
aplay -D hw:0,0 -f S16_LE -r 48000 -c 2 test.wav ; speaker-test -D hw:0 -c 2 -t sine
cat /proc/asound/card0/pcm0p/sub0/{hw_params,sw_params,status}         # 播放时的实际参数
```

## 驱动要点

``` c
static const struct snd_soc_dai_ops my_dai_ops = { .hw_params = my_hw_params, .set_fmt = my_set_fmt, .set_sysclk = my_set_sysclk, .trigger = my_trigger };
static struct snd_soc_dai_driver my_dai = { .name = "my-hifi",
    .playback = { .stream_name = "Playback", .channels_min = 2, .channels_max = 2, .rates = SNDRV_PCM_RATE_8000_96000, .formats = SNDRV_PCM_FMTBIT_S16_LE | SNDRV_PCM_FMTBIT_S24_LE },
    .capture  = { .stream_name = "Capture",  .channels_min = 1, .channels_max = 2, .rates = SNDRV_PCM_RATE_8000_96000, .formats = SNDRV_PCM_FMTBIT_S16_LE },
    .ops = &my_dai_ops };
static const struct snd_soc_component_driver my_codec = { .controls = my_controls, .num_controls = ARRAY_SIZE(my_controls),
    .dapm_widgets = my_widgets, .num_dapm_widgets = ARRAY_SIZE(my_widgets), .dapm_routes = my_routes, .num_dapm_routes = ARRAY_SIZE(my_routes) };
devm_snd_soc_register_component(dev, &my_codec, &my_dai, 1);
```

`SOC_SINGLE_TLV`、`SOC_DOUBLE_R_TLV`
定义音量控件；`SND_SOC_DAPM_DAC/ADC/MIXER/OUTPUT/INPUT/SUPPLY`
定义电源 widget。

## 常见问题

| 现象     | 原因                                                                                                                 |
| ------ | ------------------------------------------------------------------------------------------------------------------ |
| 没有声卡   | 设备树链接错、codec/平台未 probe（EPROBE\_DEFER，见 [延迟探测 EPROBE\_DEFER](0823_Linux_Driver_EprobeDefer.md)）、缺 `sound-dai-cells` |
| 无声音    | 混音器路由没开（`amixer` 的 "Left Output Mixer PCM Playback Switch"）、功放使能 GPIO、静音、DAPM 路径没有激活                               |
| 噪声/爆音  | 时钟/采样率不匹配、主从错误、**POP 噪声**（上电顺序，DAPM 排序、`regulator`/`gpio` 时序）                                                      |
| 变速/变调  | MCLK 与采样率分频关系错误                                                                                                    |
| 录音只有一侧 | TDM slot、`format`（I2S vs LJ）、通道映射                                                                                  |
| 耳机不切换  | jack 检测（`snd_soc_card_jack_new`、GPIO/codec 中断）、`headphone` 路由                                                      |
| 休眠后失声  | codec 寄存器缓存回写（`regcache_sync`），见 [regmap](0816_Linux_Driver_Regmap.md)、[系统睡眠流程](0799_Linux_Kernel_Suspend.md)      |

用户态现代音频服务（PipeWire）见 [声音 PipeWire 与
PulseAudio](0598_Desktop_Audio.md)，ASoC 暴露的就是标准 ALSA 声卡。

## Reference

  - [内核文档 ASoC](https://docs.kernel.org/sound/soc/index.html)
