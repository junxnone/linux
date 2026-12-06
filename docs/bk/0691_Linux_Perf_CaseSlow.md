-----

| Title     | Linux Perf CaseSlow                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:17Z`                               |
| Updated @ | `2026-12-06T03:33:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/691) |

-----

# 服务器卡顿排查案例

**现象**：一台应用服务器用户反馈"响应慢、偶尔超时"，SSH 登录也有延迟。下面按
[排错流程](0302_Linux_Perf_Troubleshooting.md) 和 [USE
方法](0300_Linux_Perf_USE.md) 一步步定位。

## 第 1 步：60 秒快速体检

``` bash
uptime                         # load average: 28.5, 25.1, 18.2   ← 远大于核数 8
dmesg -T | tail                # 有无 OOM、I/O error、tcp drop
vmstat 1 5                     # r b swpd si so bi bo cs us sy id wa
mpstat -P ALL 1 3
pidstat 1 3
iostat -xz 1 3
free -m ; sar -n DEV,TCP 1 3
```

``` text
vmstat: r=26 b=14  us=15 sy=10 id=5 wa=70    ← 大量进程阻塞，iowait 70%
iostat: sda  r_await 120ms  w_await 340ms  aqu-sz 45  %util 100
```

**结论**：load 高但 CPU 用户态不高，**iowait 70%、磁盘 `%util` 100%、await 达数百毫秒** →
瓶颈在磁盘 I/O。

## 第 2 步：找谁在读写

``` bash
sudo iotop -oPa                                    # 累计 IO 最多的进程
sudo pidstat -d 1 5                                # 每进程读写 KB/s
sudo biosnoop | head -30                           # 每个 IO 的进程、延迟（BCC）
sudo lsof +D /var/lib/mysql | head                 # 打开了哪些文件
```

发现 `mysqld` 与一个 `logrotate`/备份脚本 `tar` 同时在大量写；`rsync` 备份在业务高峰运行。

## 第 3 步：深入原因

``` bash
cat /proc/pressure/io                              # some avg10=65%  full avg10=48%   ← IO 压力大
sudo ext4slower 10                                 # 超过 10ms 的文件操作
sudo smartctl -a /dev/sda | grep -iE 'realloc|pending|error'      # 磁盘健康，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md)
cat /sys/block/sda/queue/scheduler ; lsblk -d -o NAME,ROTA,TYPE
```

  - 磁盘为机械盘（ROTA=1），随机 IO 能力约 150 IOPS。
  - 备份脚本在业务时段做全量读，与数据库争抢磁盘。
  - 数据库缓冲池较小，读多命中磁盘。

## 判断链

``` mermaid
flowchart TD
    A["用户反馈慢"] --> B["load 高"]
    B --> C{"CPU 忙吗"}
    C -->|否 id 低 wa 高| D["磁盘瓶颈"]
    C -->|是 us sy 高| E["CPU 瓶颈 见 CPU 飙高案例"]
    D --> F["iostat await util"]
    F --> G["iotop pidstat -d 找进程"]
    G --> H["备份 与 数据库 争抢 磁盘"]
```

图中：load average 高并不等于 CPU 忙，要结合 `vmstat` 的 `wa` 与 `r/b`
判断是**运行**还是**阻塞**，见 [负载与 load
average](0304_Linux_Perf_LoadAverage.md)。

## 第 4 步：处理与验证

| 措施   | 说明                                                                                             |
| ---- | ---------------------------------------------------------------------------------------------- |
| 立即缓解 | 暂停/限速备份：`ionice -c3 -p <PID>`，`kill -STOP`；`rsync --bwlimit`                                   |
| 调度   | 备份移到夜间；`ionice`/cgroup `io.max` 限制备份 IO，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md) |
| 数据库  | 增大 `innodb_buffer_pool_size` 减少磁盘读，见 [MySQL 与 MariaDB](0621_Linux_Deploy_MySQL.md)             |
| 硬件   | 换 SSD/NVMe，见 [NVMe 调优](0656_Linux_Perf_NVMe.md)                                                |
| 监控   | 为 iowait、await、磁盘使用率、PSI 增加告警，见 [告警与通知](0633_Linux_Ops_Alerting.md)                            |

处理后再看 `iostat -xz 1`：await 降到 \< 10ms，`wa` \< 5%，业务延迟恢复。

## 复盘要点

  - 根因：**备份与数据库争抢低性能磁盘**，缺少 IO 隔离与监控。
  - 改进：备份限速并错峰、升级存储、增加告警，见 [性能问题复盘模板](0639_Linux_Perf_Postmortem.md)。

## 通用经验

1.  不要凭 load 判断 CPU；先分清运行队列还是阻塞队列。
2.  一次只改一个变量，改完用同一指标验证。
3.  记录命令输出，便于复盘。
4.  若 `iostat` 不高而卡顿，继续查内存（swap/PSI）、网络、锁、DNS 等。

## Reference

  - [Linux Performance Analysis in 60,000
    Milliseconds](https://netflixtechblog.com/linux-performance-analysis-in-60-000-milliseconds-accc10403c55)
