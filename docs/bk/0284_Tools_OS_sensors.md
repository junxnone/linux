-----

| Title     | Tools OS sensors                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:16Z`                               |
| Updated @ | `2026-11-29T16:53:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/284) |

-----

# sensors

`sensors`
读取主板、CPU、显卡、硬盘等的**温度、风扇转速、电压**。服务器过热降频、笔记本风扇狂转、机器无故重启时，查看温度是排查的第一步。它属于
`lm-sensors` 软件包，依赖内核的 **hwmon** 子系统。

## 安装与初始化

``` bash
sudo apt install lm-sensors           # Debian/Ubuntu
sudo dnf install lm_sensors           # RedHat 系
sudo sensors-detect                   # 探测可用的传感器芯片（交互式，多数问题回答默认即可）
sensors                               # 显示读数
```

`sensors-detect` 会询问是否探测各类芯片并最终把需要的内核模块写入 `/etc/modules`；**大部分现代 CPU
的温度（coretemp、k10temp）不需要它**，直接就能用。

## 读数示例

``` text
$ sensors
coretemp-isa-0000
Adapter: ISA adapter
Package id 0:  +52.0°C  (high = +100.0°C, crit = +100.0°C)
Core 0:        +48.0°C  (high = +100.0°C, crit = +100.0°C)
Core 1:        +50.0°C  (high = +100.0°C, crit = +100.0°C)

nct6798-isa-0a20
Adapter: ISA adapter
Vcore:         1.05 V
fan1:         1200 RPM
SYSTIN:       +35.0°C

nvme-pci-0100
Composite:    +41.9°C  (low = -273.1°C, high = +84.8°C)
```

| 部分                        | 含义                        |
| ------------------------- | ------------------------- |
| `coretemp-isa-0000`       | 芯片（Intel CPU 温度传感器）       |
| `Package id 0` / `Core N` | CPU 封装整体温度 / 每个核心温度       |
| `high` / `crit`           | 高温告警阈值 / 临界温度（超过会强制降频或关机） |
| `Vcore`                   | CPU 核心电压                  |
| `fan1: 1200 RPM`          | 风扇转速                      |
| `SYSTIN` 等                | 主板上的温度点（含义依主板而定）          |
| `nvme-pci-*`              | NVMe 固态盘温度                |

AMD CPU 对应 `k10temp`，显示 `Tctl`、`Tdie`。

## 常用选项

``` bash
sensors -f                      # 用华氏温度
sensors -u                      # 原始输出（便于脚本解析）
sensors -j                      # JSON 输出，配合 jq，见 jq 文章
watch -n 2 sensors              # 每 2 秒刷新，见 watch 文章
sensors | grep -E 'Core|Package'
```

## 温度的参考范围

| 部件       | 正常范围    | 需要关注            |
| -------- | ------- | --------------- |
| CPU（空闲）  | 30–50°C | —               |
| CPU（满载）  | 60–85°C | 持续 \> 90°C，可能降频 |
| NVMe SSD | 30–60°C | \> 70°C，开始降速    |
| 机械硬盘     | 25–45°C | \> 50°C 影响寿命    |
| GPU（满载）  | 60–85°C | \> 90°C         |

以上为一般参考，具体上限以厂商规格为准；长期靠近 `high`/`crit` 阈值需要处理散热。

## 过热问题的排查

``` mermaid
flowchart TD
    A[机器卡顿 / 风扇狂转 / 无故重启] --> B["sensors 查看温度"]
    B -->|"温度接近 high / crit"| C["检查散热：灰尘 风扇 硅脂 风道 机房温度"]
    B -->|"温度正常"| D["排查其他原因：负载 内存 电源"]
    C --> E["监测负载来源 top / htop"]
    E --> F["确认频率是否被降低 turbostat 或 lscpu"]
    F --> G["必要时限制功耗 / 调整风扇曲线"]
```

图中：

  - 过热会让 CPU **降频（thermal throttling）**，现象是负载下性能忽高忽低；这是一种保护机制，达到 `crit`
    阈值时会强制关机。
  - 确认降频：对比 `sensors` 温度与实际运行频率，见
    [turbostat](0314_Tools_OS_turbostat.md) 和 [lscpu lsmem
    lsblk](0281_Tools_OS_lscpu.md)；内核日志中有 `Package temperature above
    threshold, cpu clock throttled`，见 [dmesg](0277_Tools_OS_dmesg.md)。
  - 查找负载来源用 [htop](0247_Tools_Process_htop.md)；服务器长期高温应检查机房环境和风道。

## 风扇控制

``` bash
sudo apt install fancontrol
sudo pwmconfig                    # 交互式探测并配置风扇曲线
sudo systemctl enable --now fancontrol     # 见 systemctl 文章
```

笔记本用厂商专用接口（如 `thinkfan`、`nbfc`），并非所有机型都可控制。服务器的风扇由 BMC（IPMI）管理：`ipmitool
sdr`、`ipmitool sensor` 可读取温度、风扇、电源。

## 其他温度读取方法

``` bash
cat /sys/class/thermal/thermal_zone*/temp          # 单位是毫摄氏度，如 52000 = 52°C
cat /sys/class/hwmon/hwmon*/temp*_input
sudo smartctl -A /dev/sda | grep -i temperature    # 磁盘温度，见 SMART 文章
sudo nvme smart-log /dev/nvme0 | grep -i temp
nvidia-smi --query-gpu=temperature.gpu --format=csv   # NVIDIA 显卡
```

`/sys` 下的文件是内核导出的原始接口，见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

## 常见问题

1.  **`No sensors found!`**：先运行 `sudo sensors-detect`；在虚拟机里没有物理传感器。
2.  **读数明显不合理（如 -128°C、200°C）**：不存在的/未接线的传感器通道，可忽略，或在 `/etc/sensors.d/`
    配置里 `ignore`。
3.  **看不到主板风扇/电压**：对应芯片驱动未加载或内核不支持，可能需要 `acpi_enforce_resources=lax`
    等参数，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)。
4.  **温度读数在虚拟机/云主机上为空**：宿主机不暴露。
5.  **想要长期监控和告警**：接入 [netdata](0108_Tools_OS_netdata.md)、Prometheus
    node\_exporter 等。

## 相关文章

  - [硬件信息](0068_Tools_OS_HardwareInfo.md)
  - [OS 工具总览](0122_Tools_OS.md)
  - [lspci lsusb](0282_Tools_OS_lspci.md)
  - [SMART 磁盘健康](0263_Tools_OS_smartctl.md)
