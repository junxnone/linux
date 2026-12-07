-----

| Title     | Linux Practice TroubleFlow                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:16Z`                               |
| Updated @ | `2026-12-07T03:35:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/946) |

-----

# 排错速查流程图

遇到“机器有问题”时的统一排查顺序：先**确认现象和范围**，再按 CPU、内存、磁盘、网络分层定位，最后查应用日志。

``` mermaid
flowchart TD
    A[现象: 慢 / 不通 / 崩溃] --> B{是否整机问题}
    B -- 是 --> C[uptime 看 load]
    C --> D{CPU 高?}
    D -- 是 --> D1[top/pidstat 找进程, perf 看热点]
    D -- 否 --> E{iowait 高?}
    E -- 是 --> E1[iostat -x, iotop, 查磁盘/文件系统]
    E -- 否 --> F{内存紧张?}
    F -- 是 --> F1[free/slabtop/dmesg OOM, 查泄漏]
    F -- 否 --> G[网络: ss/sar/tcpdump]
    B -- 否 --> H[看应用日志与依赖]
    H --> I[systemctl status / journalctl]
    I --> J[配置变更? 回滚]
```

上图是按资源分层的决策流程：根节点是现象，先判断是否整机问题，再依次排除 CPU、IO、内存、网络。

## 每层的第一条命令

| 层   | 命令                                          | 关注点                  |
| --- | ------------------------------------------- | -------------------- |
| 总览  | \`uptime; dmesg -T                          | tail\`               |
| CPU | `top`、`mpstat -P ALL 1`                     | 用户/系统/steal/软中断      |
| 内存  | `free -h`、`vmstat 1`                        | `si/so` 换页、available |
| 磁盘  | `iostat -x 1`                               | `await`、`%util`      |
| 网络  | `sar -n DEV 1`、`ss -s`、`nstat`              | 丢包、重传、TIME\_WAIT     |
| 服务  | `systemctl --failed`、`journalctl -p err -b` | 启动失败原因               |

## 原则

1.  先问：什么时候开始？有什么变更？影响范围？
2.  一次只改一个变量，改前备份、改后记录。
3.  先止血（回滚、限流、重启）再根因。

案例详见 [CPU
案例](0692_Linux_Perf_CaseCPU.md)、[内存泄漏案例](0693_Linux_Perf_CaseMemLeak.md)、[丢包案例](0695_Linux_Perf_CasePacketLoss.md)、[磁盘
IO 案例](0694_Linux_Perf_CaseDiskIO.md)。

## Reference

  - Brendan Gregg 的 USE 方法
