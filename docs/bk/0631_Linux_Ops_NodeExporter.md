-----

| Title     | Linux Ops NodeExporter                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:20:03Z`                               |
| Updated @ | `2026-12-06T03:20:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/631) |

-----

# node\_exporter

**node\_exporter** 是 Prometheus 官方的**主机指标采集器**：读取 `/proc`、`/sys` 等，暴露
CPU、内存、磁盘、网络、文件系统、负载、systemd 等指标，默认监听 `:9100/metrics`。监控体系见 [Prometheus
与 Grafana](0630_Linux_Ops_Prometheus.md)。

## 安装为 systemd 服务

``` bash
curl -LO https://github.com/prometheus/node_exporter/releases/download/v1.8.2/node_exporter-1.8.2.linux-amd64.tar.gz
tar xzf node_exporter-*.tar.gz && sudo cp node_exporter-*/node_exporter /usr/local/bin/
sudo useradd -rs /usr/sbin/nologin node_exporter
```

``` ini
# /etc/systemd/system/node_exporter.service
[Unit]
Description=Node Exporter
After=network-online.target

[Service]
User=node_exporter
ExecStart=/usr/local/bin/node_exporter \
  --collector.systemd --collector.processes \
  --collector.textfile.directory=/var/lib/node_exporter \
  --web.listen-address=:9100
Restart=on-failure
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true

[Install]
WantedBy=multi-user.target
```

``` bash
sudo systemctl daemon-reload && sudo systemctl enable --now node_exporter
curl -s localhost:9100/metrics | head
```

沙箱指令见 [systemd 服务沙箱加固](0563_Linux_systemd_Hardening.md)。

## 常用指标

| 指标                                       | 含义                                                      |
| ---------------------------------------- | ------------------------------------------------------- |
| `node_cpu_seconds_total{mode}`           | 各模式累计 CPU 时间（user/system/iowait/idle）                   |
| `node_memory_MemAvailable_bytes`         | 可用内存，见 [free 与 available](0316_Tools_OS_free.md)        |
| `node_load1/5/15`                        | 负载，见 [负载与 load average](0304_Linux_Perf_LoadAverage.md) |
| `node_filesystem_avail_bytes`            | 文件系统可用空间                                                |
| `node_disk_io_time_seconds_total`        | 磁盘忙碌时间（util）                                            |
| `node_disk_read_bytes_total` / `written` | 磁盘吞吐                                                    |
| `node_network_receive_bytes_total`       | 网卡流量                                                    |
| `node_network_receive_drop_total`        | 丢包，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)           |
| `node_systemd_unit_state`                | 服务状态                                                    |
| `node_boot_time_seconds`                 | 启动时间                                                    |

## 常用查询与告警

``` text
100 - avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100          # CPU 使用率
(1 - node_filesystem_avail_bytes / node_filesystem_size_bytes) * 100 > 85           # 磁盘使用率
predict_linear(node_filesystem_avail_bytes[6h], 24*3600) < 0                        # 预测 24 小时后写满
rate(node_disk_io_time_seconds_total[5m])                                           # 磁盘 util
node_systemd_unit_state{name="nginx.service", state="active"} == 0
```

## textfile collector：自定义指标

``` bash
cat > /var/lib/node_exporter/backup.prom.$$ <<EOF
# TYPE backup_last_success_timestamp gauge
backup_last_success_timestamp $(date +%s)
EOF
mv /var/lib/node_exporter/backup.prom.$$ /var/lib/node_exporter/backup.prom     # 原子替换
```

脚本类任务（备份、证书过期）可用此方式暴露指标，原子写文件见 [mktemp
与临时文件](0525_Tools_File_mktemp.md)。

## 数据来源

``` mermaid
flowchart LR
    A["/proc/stat meminfo diskstats net/dev"] --> N["node_exporter collectors"]
    B["/sys 硬件 温度 电源"] --> N
    C["systemd D-Bus"] --> N
    D["textfile 目录"] --> N
    N -->|"HTTP :9100/metrics"| P["Prometheus"]
```

图中：node\_exporter 本身不存储数据，只把内核导出的各类统计转为 Prometheus 文本格式，指标语义可对照 [proc 与
sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

## 安全

  - 不要暴露公网：防火墙只允许 Prometheus 访问，或开启 `--web.config.file` TLS 与基本认证。
  - 容器内运行需挂载 `/proc`、`/sys`、`/` 并设置 `--path.rootfs`。

## Reference

  - [node\_exporter](https://github.com/prometheus/node_exporter)
