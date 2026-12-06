-----

| Title     | Tools OS glances                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:22Z`                               |
| Updated @ | `2026-12-06T03:23:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/640) |

-----

# glances

**glances** 是跨平台的系统监控工具：一屏显示 CPU、内存、负载、磁盘、网络、进程、传感器、容器，并有颜色阈值提示；支持 Web
界面、REST API、导出到 Prometheus/InfluxDB。相当于 `top`+`iostat`+`sar` 的集合。

## 安装与使用

``` bash
sudo apt install glances        # 或 pip install 'glances[all]'
glances                          # 终端界面
glances -t 2                     # 刷新间隔 2 秒
glances -w                       # Web 服务器 http://host:61208
glances -s                       # 服务器模式
glances -c server_ip             # 客户端连接
glances --export csv --export-csv-file out.csv
glances --export prometheus      # 暴露 :9091 指标
glances -C ~/.config/glances/glances.conf
glances --stdout cpu.user,mem.used,load     # 以文本输出，适合脚本
```

## 界面快捷键

| 键                     | 功能                      |
| --------------------- | ----------------------- |
| `1`                   | 展开每核 CPU                |
| `m` / `c` / `i` / `p` | 按内存 / CPU / IO / 名称排序进程 |
| `d`                   | 磁盘 I/O 面板开关             |
| `n`                   | 网络面板                    |
| `f`                   | 文件系统                    |
| `s`                   | 传感器                     |
| `D`                   | Docker 容器               |
| `a`                   | 自动排序                    |
| `t` `u`               | 网络累计 / 单位               |
| `h`                   | 帮助                      |
| `q`                   | 退出                      |

## 颜色含义

绿色（OK）、蓝色（CAREFUL）、紫色（WARNING）、红色（CRITICAL），阈值在配置文件 `[cpu]`、`[mem]`
等段中调整，如 `user_careful=50 user_warning=70 user_critical=90`。

## 架构

``` mermaid
flowchart LR
    A["glances 采集 psutil"] --> B["终端界面 curses"]
    A --> C["Web 服务 与 REST API"]
    A --> D["导出 CSV InfluxDB Prometheus Kafka"]
    E["远程 client"] -->|XML-RPC 或 REST| C
```

图中：数据由 Python 的 `psutil` 库采集，可通过多种方式输出。远程监控时要注意认证（`--password`）和端口暴露。

## 对比

| 工具             | 特点                                                                          |
| -------------- | --------------------------------------------------------------------------- |
| `top`/`htop`   | 进程为中心，见 [top](0009_Tools_Process_top.md)、[htop](0247_Tools_Process_htop.md) |
| `btop`         | 更美观的终端监控，见 [htop 与 btop](0310_Tools_Process_btop.md)                        |
| `glances`      | **全局概览** + API/导出                                                           |
| `nmon`、`dstat` | 轻量，见 nmon、dstat                                                             |
| `netdata`      | 实时 Web 仪表盘，见 [netdata](0108_Tools_OS_netdata.md)                            |

## 注意

  - Python 实现，本身占用比 top 高。
  - Web/API 模式默认无认证，勿暴露公网。
  - 容器监控需要 `docker` Python 库与 socket 权限。

## Reference

  - [glances](https://nicolargo.github.io/glances/)
