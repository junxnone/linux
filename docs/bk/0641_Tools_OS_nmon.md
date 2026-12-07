-----

| Title     | Tools OS nmon                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:29Z`                               |
| Updated @ | `2026-12-07T04:06:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/641) |

-----

# nmon

**nmon**（Nigel's Monitor）是源自 AIX 的轻量性能监控工具：交互界面按键切换
CPU、内存、磁盘、网络、文件系统视图；更常用的是**录制模式**，把数据写成
`.nmon` 文件并用 **nmon analyser**（Excel）或 nmonchart 生成图表，方便事后分析。

## 交互模式

``` bash
sudo apt install nmon
nmon
```

| 键   | 视图            |
| --- | ------------- |
| `c` | CPU（`C` 每核长条） |
| `m` | 内存与 swap      |
| `d` | 磁盘 I/O        |
| `n` | 网络            |
| `t` | 进程（Top）       |
| `k` | 内核（负载、上下文切换）  |
| `j` | 文件系统          |
| `r` | 资源信息          |
| `h` | 帮助            |
| `q` | 退出            |

## 录制模式

``` bash
nmon -f -s 5 -c 720 -m /var/log/nmon          # 每 5 秒采样，共 720 次（1 小时），输出到目录
nmon -f -t -s 10 -c 8640                      # 记录 Top 进程，24 小时
```

| 参数          | 含义          |
| ----------- | ----------- |
| `-f`        | 写文件（后台）     |
| `-s N -c M` | 间隔秒数 / 采样次数 |
| `-t`        | 包含进程信息      |
| `-m DIR`    | 输出目录        |
| `-N`        | 记录 NFS      |
| `-l`        | 每行显示磁盘数     |

生成的文件名形如 `host_240115_1000.nmon`，是逗号分隔的文本。

## 分析与可视化

``` bash
nmonchart host_240115_1000.nmon out.html       # 生成 HTML 图表（nmonchart 工具）
```

Windows/Excel 下使用 **NMON Analyser** 宏导入生成图表（CPU、内存、磁盘繁忙度、网络吞吐）。

## 定时录制

``` text
# /etc/cron.d/nmon
0 0 * * * root /usr/bin/nmon -f -s 60 -c 1440 -m /var/log/nmon
```

定时任务见 [crontab](0071_Tools_TaskSchedule_crontab.md)。

## 数据采集示意

``` mermaid
flowchart LR
    A["/proc/stat meminfo diskstats net/dev"] --> B["nmon 定时读取"]
    B --> C["交互界面 实时"]
    B --> D[".nmon 文件 CSV"]
    D --> E["nmon analyser 或 nmonchart 图表"]
```

图中：数据来自 `/proc`，与
[vmstat](0307_Tools_OS_vmstat.md)、[iostat](0045_Tools_OS_iostat.md)
同源；nmon 的价值在于**同时录制多项指标**并可事后回放。

## 对比

| 工具                                  | 适合                                                          |
| ----------------------------------- | ----------------------------------------------------------- |
| nmon                                | 轻量，**事后分析**、跨 Unix 兼容                                       |
| [sar](0048_Tools_Networks_sar.md)   | 系统级历史（sysstat 自动采集）                                         |
| [glances](0640_Tools_OS_glances.md) | 实时+API                                                      |
| [dstat](0642_Tools_OS_dstat.md)     | 命令行滚动显示                                                     |
| Prometheus                          | 长期监控，见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md) |

## 注意

  - 磁盘视图的繁忙度 (`Busy%`) 对多队列 NVMe 参考价值有限，见 [NVMe
    调优](0656_Linux_Perf_NVMe.md)。
  - 采样间隔太小会增加开销，长时间录制用 30–60 秒。

## Reference

  - [nmon](https://nmon.sourceforge.net/)
