-----

| Title     | Tools Networks sar                                  |
| --------- | --------------------------------------------------- |
| Created @ | `2019-05-09T02:19:13Z`                              |
| Updated @ | `2026-12-01T07:54:50Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/linux/issues/48) |

-----

# sar 查看网络状况

> 查看网络状况

`sar`（System Activity Reporter，来自 `sysstat` 软件包）按固定间隔采样系统的各类统计，**网络部分用
`-n` 选项**。适合观察**网卡吞吐随时间的变化**，也可以回看历史数据。更详细的网络指标见《[sar
网络指标](/0329_Tools_Networks_sar_Network)》。

## 安装

``` bash
sudo apt install sysstat      # Ubuntu / Debian
sudo yum install sysstat      # CentOS / RHEL
```

## 基本用法

``` 
sar -n DEV 1 100 
```

含义：每 **1 秒**采样一次，共采样 **100** 次，显示各网卡的收发统计。

### 输出字段（`-n DEV`）

    IFACE   rxpck/s   txpck/s    rxkB/s    txkB/s   rxcmp/s   txcmp/s  rxmcst/s   %ifutil
    eth0     1200.00    980.00    850.20    420.10      0.00      0.00      0.00      0.70

| 字段                    | 含义                      |
| --------------------- | ----------------------- |
| `IFACE`               | 网卡名                     |
| `rxpck/s` / `txpck/s` | 每秒接收 / 发送的包数            |
| `rxkB/s` / `txkB/s`   | 每秒接收 / 发送的 KB 数         |
| `rxcmp/s` / `txcmp/s` | 每秒接收 / 发送的压缩包数（多数网卡为 0） |
| `rxmcst/s`            | 每秒接收的组播包数               |
| `%ifutil`             | 网卡带宽利用率（对以太网网卡有效）       |

表中两列：「字段」，「含义」。

链路利用率的估算：

$$ \\text{util} = \\frac{(\\text{rxkB/s} + \\text{txkB/s}) \\times
8}{\\text{link speed (kbit/s)}} \\times 100% $$

其中：

  - $\\text{rxkB/s}$、$\\text{txkB/s}$：每秒收、发的 KB 数，乘 8 换算成 kbit；
  - $\\text{link speed}$：网卡速率，如 1 GbE 是 $10^6$
    kbit/s；全双工时收发各自占满一个方向，所以更准确的做法是分别看
    `rxkB/s` 和 `txkB/s` 相对线速的比例；
  - 平均包长可用 $\\text{rxkB/s}\\times1024 / \\text{rxpck/s}$
    估算，**包很小而包速率很高**时，瓶颈往往在 pps 而不是带宽。

## 常用选项

| 选项                                    | 作用                                               |
| ------------------------------------- | ------------------------------------------------ |
| `sar -n DEV 1 5`                      | 网卡吞吐，每秒一次共 5 次，末尾给出平均值                           |
| `sar -n EDEV 1`                       | 网卡错误：`rxerr/s`、`txerr/s`、`rxdrop/s`、`txdrop/s` 等 |
| `sar -n TCP,ETCP 1`                   | TCP 统计：主动 / 被动连接数、重传 `retrans/s` 等               |
| `sar -n SOCK 1`                       | 套接字使用量                                           |
| `sar -n ALL 1`                        | 全部网络统计                                           |
| `sar -n DEV -f /var/log/sysstat/sa15` | 查看某一天的历史数据（需 sysstat 采集服务开启）                     |
| `sar -n DEV -s 10:00:00 -e 11:00:00`  | 只看某个时间段                                          |

表中两列：「选项」，「作用」。

## 注意

  - 第一条输出是自开机（或自采样开始）的平均，排查时看后续每秒的数据；
  - 要看到**历史数据**，需要启用 sysstat 的定时采集（Ubuntu 在 `/etc/default/sysstat` 里设置
    `ENABLED="true"`）；
  - 抓具体的包和连接用 [tcpdump](/0273_Tools_Networks_tcpdump) 与
    [ss](/0266_Tools_Networks_ss)，`sar` 只给汇总趋势。

## Reference

  - [sysstat](https://github.com/sysstat/sysstat)
  - `man sar`
