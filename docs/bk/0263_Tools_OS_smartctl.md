-----

| Title     | Tools OS smartctl                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:22Z`                               |
| Updated @ | `2026-11-29T16:40:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/263) |

-----

# SMART

SMART（Self-Monitoring, Analysis and Reporting Technology）是硬盘/SSD
内置的**自我监测**功能：磁盘持续记录自身状态（重分配扇区数、温度、通电时间、磨损程度等），`smartctl`
读取这些数据，可以在磁盘彻底损坏**之前**发现征兆。

## 安装与基本使用

``` bash
sudo apt install smartmontools          # Debian / Ubuntu
sudo dnf install smartmontools          # RedHat 系
sudo smartctl -i /dev/sda               # 设备信息，确认型号与 SMART 是否支持/开启
sudo smartctl -H /dev/sda               # 健康总评：PASSED 或 FAILED
sudo smartctl -a /dev/sda               # 全部信息（属性、错误日志、自检记录）
sudo smartctl -A /dev/sda               # 仅属性表
sudo smartctl -s on /dev/sda            # 开启 SMART
sudo smartctl --scan                    # 扫描可检测的设备
```

NVMe 盘：

``` bash
sudo smartctl -a /dev/nvme0             # smartctl 支持 NVMe
sudo nvme smart-log /dev/nvme0          # nvme-cli 提供
```

USB 转接盒内的磁盘可能需要 `-d sat` 指定设备类型：`sudo smartctl -a -d sat /dev/sdb`。设备命名见
[fdisk parted](0259_Tools_OS_fdisk.md)。

## 关键属性（机械硬盘）

`-A` 输出每行一个属性，列包括
ID、名称、当前值（VALUE）、最差值（WORST）、阈值（THRESH）、原始值（RAW\_VALUE）：

| ID  | 属性                         | 含义与判断                          |
| --- | -------------------------- | ------------------------------ |
| 5   | Reallocated\_Sector\_Ct    | **已重映射的坏扇区数**，大于 0 且增长是明确的坏盘信号 |
| 9   | Power\_On\_Hours           | 累计通电小时数，反映使用年限                 |
| 10  | Spin\_Retry\_Count         | 主轴启动重试，非 0 表示电机问题              |
| 187 | Reported\_Uncorrect        | 无法纠正的读取错误，非 0 要警惕              |
| 188 | Command\_Timeout           | 命令超时次数                         |
| 194 | Temperature\_Celsius       | 温度，长期超过 50°C 缩短寿命              |
| 196 | Reallocation\_Event\_Count | 重映射事件次数                        |
| 197 | Current\_Pending\_Sector   | **待映射的可疑扇区**，非 0 要尽快备份         |
| 198 | Offline\_Uncorrectable     | 离线扫描发现的不可纠正扇区                  |
| 199 | UDMA\_CRC\_Error\_Count    | 接口 CRC 错误，多为数据线/接口问题而非盘本身      |

## 关键指标（NVMe / SSD）

| 指标                              | 含义                    |
| ------------------------------- | --------------------- |
| Percentage Used                 | 已消耗的寿命百分比，接近 100% 需更换 |
| Available Spare                 | 剩余备用块百分比，低于阈值告警       |
| Media and Data Integrity Errors | 介质与数据完整性错误数，应为 0      |
| Critical Warning                | 严重警告位，非 0 要处理         |
| Data Units Written              | 累计写入量，可对比厂商 TBW 额定值   |
| Temperature                     | 温度                    |

## 判断流程

``` mermaid
flowchart TD
    A["smartctl -H"] --> B{"整体评估"}
    B -->|FAILED| C["立即备份并更换磁盘"]
    B -->|PASSED| D["smartctl -A 查看关键属性"]
    D --> E{"5 / 197 / 198 非 0 且增长"}
    E -->|是| F["高风险：备份、监控、计划更换"]
    E -->|否| G["运行自检 -t short / long"]
    G --> H["smartctl -l selftest 查看结果"]
```

图中：

  - 整体评估 `PASSED` 只代表**没有越过厂商阈值**，并不保证健康；很多坏盘在彻底损坏前仍显示 PASSED。
  - 所以要看具体属性的**原始值及其变化趋势**，尤其是 5、197、198。
  - 关键结论：一旦关键属性出现增长，立刻备份，不要等待 FAILED。

## 自检

``` bash
sudo smartctl -t short /dev/sda          # 短自检，约 2 分钟
sudo smartctl -t long /dev/sda           # 长自检，扫描整个盘面，数小时
sudo smartctl -l selftest /dev/sda       # 查看自检结果
sudo smartctl -l error /dev/sda          # 错误日志
sudo smartctl -X /dev/sda                # 中止自检
```

自检在后台由磁盘固件执行，不影响数据，但会增加负载；`Completed without error` 表示通过，`Completed:
read failure` 表示发现读取错误。

## 持续监控：smartd

``` bash
sudo systemctl enable --now smartmontools     # 服务名在 Debian 系是 smartmontools，RedHat 系是 smartd
```

`/etc/smartd.conf` 示例：

``` text
# 监控所有磁盘；短自检每天 2 点、长自检每周六 3 点；温度超过 55°C 告警；出问题发邮件
DEVICESCAN -a -o on -S on -s (S/../.././02|L/../../6/03) -W 4,45,55 -m admin@example.com
```

其中：

  - `-a`：启用所有检查；`-o on` 开启离线数据收集；`-S on` 启用属性自动保存。
  - `-s (S/../.././02|L/../../6/03)`：自检计划，`S` 短自检、`L` 长自检，后面是时间规则。
  - `-W 4,45,55`：温度变化 4°C、45°C 提示、55°C 严重。
  - `-m`：邮件通知地址。

服务管理见 [systemctl](0186_Tools_OS_systemctl.md)，日志见
[journalctl](0257_Tools_OS_journalctl.md)。

## 与其他工具配合

  - RAID 阵列中的磁盘要逐块检查：`for d in /dev/sd[b-e]; do sudo smartctl -H $d;
    done`，见 [RAID](0262_FileSystem_RAID.md)。
  - 系统日志中出现 `ata`、`I/O error`、`blk_update_request` 时先查 SMART，日志见
    [dmesg](0277_Tools_OS_dmesg.md)。
  - 性能异常用 [iostat 详解](0323_Tools_OS_iostat_Detail.md) 排查，区分是磁盘慢还是应用问题。

## 常见问题

1.  **`SMART support is: Unavailable`**：USB 盒子不透传 SMART，尝试 `-d
    sat`；虚拟机中的虚拟盘没有 SMART。
2.  **温度属性读数怪异**：原始值常编码为多个字段，以 `-A` 中 VALUE/RAW 的说明为准。
3.  **SSD 的 `Wear_Leveling_Count`**：不同厂商含义不同，参照厂商文档。
4.  **PASSED 但磁盘有异响或卡顿**：不要等待，备份并更换。
5.  **`UDMA_CRC_Error_Count` 增长**：先换 SATA 线和接口，通常不是盘的问题。
6.  **更换时机**：机械盘 197/198 非 0 即换；SSD 寿命消耗 \>90% 即换。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [iostat](0045_Tools_OS_iostat.md)
  - [硬件信息](0068_Tools_OS_HardwareInfo.md)
  - [LUKS 磁盘加密](0264_FileSystem_LUKS.md)
