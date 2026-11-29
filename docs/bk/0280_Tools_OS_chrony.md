-----

| Title     | Tools OS chrony                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:47:24Z`                               |
| Updated @ | `2026-11-29T16:47:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/280) |

-----

# NTP 与 chrony

NTP（Network Time Protocol，网络时间协议）让机器通过网络与标准时间源同步，把误差控制在毫秒级甚至更小。Linux
上主要的实现有 **chrony**（RedHat 系默认、推荐）、**systemd-timesyncd**（Ubuntu
默认的轻量 SNTP 客户端）和传统的 **ntpd**。时区与基础概念见 [时区与
timedatectl](0279_Tools_OS_timedatectl.md)。

## 为什么需要持续校时

计算机的晶振会有漂移（每天可能差零点几秒到几秒），虚拟机挂起后更严重。若不校准，证书校验、日志对齐、Kerberos
认证、分布式一致性都会出问题。

## NTP 的层级

``` mermaid
flowchart TD
    A["Stratum 0：原子钟 / GPS 授时设备"] --> B["Stratum 1：直连 Stratum 0 的时间服务器"]
    B --> C["Stratum 2：从 Stratum 1 同步"]
    C --> D["Stratum 3：你的服务器 / 内网 NTP 服务器"]
    D --> E["Stratum 4：内网客户端"]
```

图中：

  - Stratum（层）表示与时间源的"距离"：数字越小越接近原始时间源；每经过一层，误差会略有累积。
  - 普通服务器同步到公共池（`pool.ntp.org`）或公司内部时间服务器即可，大型内网可自建一台对外同步、对内分发的 NTP
    服务器，减少外网依赖。
  - 关键结论：不需要追求最低的层级，**稳定、多个时间源互相校验**更重要。

## 实现对比

| 实现                | 特点                                | 适用            |
| ----------------- | --------------------------------- | ------------- |
| chrony            | 收敛快，适应断网、虚拟机、休眠场景；既是客户端也可做服务器；精度高 | 推荐，大多数场景      |
| systemd-timesyncd | 极简 SNTP 客户端，只做客户端，不做服务器，不校验多源     | 桌面、对精度要求不高的机器 |
| ntpd              | 经典实现，功能完整，配置复杂                    | 遗留系统          |

## chrony 安装与配置

``` bash
sudo apt install chrony              # Debian/Ubuntu（会替代 timesyncd）
sudo dnf install chrony              # RedHat 系，通常已预装
sudo systemctl enable --now chrony   # Debian 服务名 chrony，RedHat 系 chronyd，见 systemctl 文章
```

配置文件：`/etc/chrony/chrony.conf`（Debian）或 `/etc/chrony.conf`（RedHat）：

``` text
pool ntp.aliyun.com iburst maxsources 4          # 使用时间源池
server ntp1.example.com iburst prefer            # 指定服务器，prefer 优先使用
makestep 1.0 3                                   # 前 3 次更新中偏差超过 1 秒则直接跳变校正
rtcsync                                          # 同步硬件时钟
driftfile /var/lib/chrony/chrony.drift           # 记录晶振漂移，重启后快速恢复准确
allow 192.168.0.0/16                             # 允许该网段把本机当 NTP 服务器
# local stratum 10                               # 断网时作为本地时间源（谨慎使用）
```

| 指令                | 含义                               |
| ----------------- | -------------------------------- |
| `server` / `pool` | 上游时间源；`pool` 解析出多个地址             |
| `iburst`          | 启动时快速发送多个请求，加快首次同步               |
| `prefer`          | 优先使用该源                           |
| `makestep S N`    | 前 N 次更新中，若偏差大于 S 秒，直接"跳变"而不是缓慢调整 |
| `rtcsync`         | 定期把系统时间写入 RTC                    |
| `driftfile`       | 保存频率漂移补偿值                        |
| `allow` / `deny`  | 允许/拒绝客户端访问本机作为服务器                |
| `bindcmdaddress`  | 控制命令接口监听地址                       |

修改后：

``` bash
sudo systemctl restart chrony
```

## 查看同步状态

``` bash
chronyc tracking                      # 当前同步状态与误差
chronyc sources -v                    # 时间源列表（-v 带说明）
chronyc sourcestats                   # 各源的统计
chronyc clients                       # 作为服务器时的客户端（需 root）
chronyc makestep                      # 立即强制校正
timedatectl                           # 看 "System clock synchronized: yes"
```

`chronyc tracking` 关键字段：

``` text
Reference ID    : 5DB8D822 (ntp.example.com)
Stratum         : 3
System time     : 0.000012345 seconds fast of NTP time
Last offset     : -0.000008123 seconds
RMS offset      : 0.000020000 seconds
Frequency       : 12.345 ppm slow
Leap status     : Normal
```

| 字段                       | 含义                     |
| ------------------------ | ---------------------- |
| Reference ID             | 当前同步到的时间源              |
| Stratum                  | 本机所在层级                 |
| System time              | 系统时间与 NTP 时间的偏差（快/慢多少） |
| Last offset / RMS offset | 最近一次 / 均方根偏移，反映稳定性     |
| Frequency                | 本机晶振的频率误差，ppm = 百万分之一  |
| Leap status              | 闰秒状态，`Normal` 为正常      |

`chronyc sources` 中源状态：`^*` 当前使用的最佳源；`^+` 可用的备选；`^-` 被排除；`^?` 不可达；`^x`
被判定为错误。

## systemd-timesyncd

``` bash
timedatectl timesync-status           # 状态
sudo vim /etc/systemd/timesyncd.conf
```

``` ini
[Time]
NTP=ntp.aliyun.com time.cloudflare.com
FallbackNTP=pool.ntp.org
```

``` bash
sudo systemctl restart systemd-timesyncd
sudo timedatectl set-ntp true
```

它只是 SNTP 客户端，只向**一个**服务器查询并盲目信任，精度和健壮性不如 chrony；服务器和对时间要求严格的场景建议用
chrony。

## 内网 NTP 服务

``` mermaid
flowchart LR
    P[外网 NTP 池] --> S["内网 NTP 服务器 chrony allow 10.0.0.0/8"]
    S --> C1[客户端 1]
    S --> C2[客户端 2]
    S --> C3[客户端 N]
```

图中：

  - 只有内网 NTP 服务器访问外网，其他机器都指向它，减少外网流量，也便于统一管理。
  - 服务器端 `allow` 开放网段，防火墙放行 UDP 123，见
    [防火墙](0271_Tools_Networks_Firewall.md)。
  - 客户端配置：`server ntp.internal.example iburst`。

没有外网时，可让一台机器的 `local stratum 10` 作为内部基准，全部机器相对一致即可（绝对时间可能偏差）。

## 虚拟机与云环境

  - 虚拟机应关闭由宿主机强制同步与 NTP 冲突的设置，或使用 `ptp_kvm`/`PTP` 设备作为 chrony 的
    `refclock`（云厂商提供的时间服务更精确）。
  - 虚拟机恢复/迁移后，用 `chronyc makestep` 立即校正。

## 常见问题

1.  **`System clock synchronized: no`**：NTP 服务未运行、网络不通、UDP 123 被防火墙拦截，查看
    `chronyc sources`。
2.  **chrony 与 timesyncd 同时运行**：只保留一个，安装 chrony 时 timesyncd 通常被自动禁用。
3.  **时间偏差很大（几分钟）**：`makestep` 允许首次直接跳变，或手动 `chronyc makestep`，见
    [date](0024_Tools_date.md)。
4.  **服务启动时时间未同步造成应用异常**：让依赖时间的服务 `After=time-sync.target`，见
    [服务依赖与排错](0258_Linux_systemd_Troubleshooting.md)。
5.  **内网无法同步**：检查是否设置了 `allow`，以及服务器 Stratum 是否正常，`local stratum` 是否被启用。
6.  **时间突然回拨**：NTP 重新校正；对依赖单调时钟的应用应使用 `CLOCK_MONOTONIC`。

## 相关文章

  - [时区与 timedatectl](0279_Tools_OS_timedatectl.md)
  - [date](0024_Tools_date.md)
  - [网络工具总览](0060_Tools_Networks.md)
  - [systemctl](0186_Tools_OS_systemctl.md)
