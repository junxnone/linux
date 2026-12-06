-----

| Title     | Linux Perf CaseDiskIO                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:37Z`                               |
| Updated @ | `2026-12-06T03:33:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/694) |

-----

# 磁盘 IO 打满案例

**现象**：数据库延迟飙升，`iostat` 显示磁盘 `%util` 100%、await 很高。目标：判断**谁产生了
IO**、是否合理、能否优化或隔离。相关工具见 [iostat
详解](0323_Tools_OS_iostat_Detail.md)、[iotop](0324_Tools_OS_iotop.md)。

## 第 1 步：确认现象

``` bash
iostat -xz 1 5
```

``` text
Device  r/s   w/s  rkB/s  wkB/s  r_await w_await aqu-sz %util
nvme0n1 100  8000  400   64000   0.2     35      280    100
```

解读：写 IOPS 8000、**w\_await 35ms（NVMe 正常应 \< 1ms）、aqu-sz 280（队列很深）** →
写入饱和。对 NVMe，`%util` 100 不代表打满，要看 await 与队列，见 [NVMe
调优](0656_Linux_Perf_NVMe.md)。

## 第 2 步：谁在写

``` bash
sudo iotop -oPa -d 2
sudo pidstat -d 1 5
sudo biosnoop | head -20                          # 每个 IO 的进程与延迟
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @[comm] = sum(args->bytes); }'
sudo ext4slower 5 ; sudo fileslower 5            # 慢文件操作
sudo lsof -p <PID> | grep -E 'REG|DEL' | head
```

结果：`postgres` 的 `checkpointer` 与 `walwriter` 占主，同时 `rsyslogd`
因日志风暴大量同步写。

## 第 3 步：区分合理与异常

| 类型      | 特征               | 可能原因                                                                    |
| ------- | ---------------- | ----------------------------------------------------------------------- |
| 数据库检查点  | 周期性写尖峰           | `checkpoint` 过于集中，见 [PostgreSQL 运维](0620_Linux_Deploy_PostgreSQL.md)    |
| 日志风暴    | 大量小同步写           | DEBUG 日志、错误循环，见 [journald 配置与持久化](0587_Tools_OS_journald.md)            |
| 备份/压缩   | 大块顺序读写           | 调度到高峰，见 [3-2-1 备份策略](0609_Linux_Backup_321Rule.md)                      |
| 写放大     | 应用写 1MB 磁盘写 10MB | RAID、COW、日志、SSD GC                                                      |
| swap 抖动 | 读写 `swap`        | 内存不足，`vmstat si so`，见 [zswap 与 swappiness 调优](0653_Linux_Perf_zswap.md) |
| 页缓存回写集中 | 突发写              | `dirty_ratio` 过高后一次性刷盘，见 [页缓存与写回](0393_Linux_Kernel_Writeback.md)       |
| 磁盘故障    | 延迟抖动             | SMART 错误，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md)                      |

## 排查决策

``` mermaid
flowchart TD
    A["await 高 util 高"] --> B["iotop biosnoop 找 进程"]
    B --> C{"IO 来自 业务"}
    C -->|是| D["优化 IO 方式 批量 减少 fsync 加缓存"]
    C -->|否 备份 日志| E["限速 错峰 ionice cgroup io.max"]
    A --> F{"设备本身慢"}
    F -->|是| G["smartctl 查故障 或 RAID 重建 云盘限速"]
```

图中：同时看"谁在产生 IO"和"设备本身是否健康/被限速"；云盘还要查 IOPS/吞吐配额是否触顶。

## 第 4 步：缓解与优化

``` bash
sudo ionice -c3 -p <PID>                                  # 降低备份进程 IO 优先级（对 bfq/cfq 有效）
echo "259:0 wbps=104857600" | sudo tee /sys/fs/cgroup/backup/io.max      # cgroup v2 限速 100MB/s
sudo sysctl -w vm.dirty_background_ratio=5 vm.dirty_ratio=10             # 平滑回写，避免尖峰
```

| 优化        | 说明                                                     |
| --------- | ------------------------------------------------------ |
| 减少同步写     | 合并事务、批量提交，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)   |
| 日志降级、异步日志 |                                                        |
| 数据库参数     | `checkpoint_completion_target=0.9`、增大 `max_wal_size`   |
| 文件系统/挂载   | `noatime`，见 [文件系统挂载选项调优](0658_Linux_Perf_MountOpts.md) |
| 使用更快介质    | SSD/NVMe，WAL 独立盘                                       |
| 隔离        | 数据与日志、备份用不同盘或 cgroup                                   |
| 云盘        | 升配 IOPS/吞吐，关注突发额度                                      |

## 验证

调整后重复 `iostat -xz 1`，w\_await 回落到 ms 级，业务 p99 延迟恢复；加入 PSI/await 告警，见
[PSI 压力指标](0643_Linux_Perf_PSI.md)、[告警与通知](0633_Linux_Ops_Alerting.md)。

## Reference

  - [Linux iostat
    解读](https://www.kernel.org/doc/html/latest/admin-guide/iostats.html)
