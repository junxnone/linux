-----

| Title     | Tools Process htop                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:43Z`                               |
| Updated @ | `2026-11-29T16:28:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/247) |

-----

# htop

htop 是 [top](0009_Tools_Process_top.md) 的增强版：彩色界面、条形图显示每个 CPU
核和内存、支持鼠标和滚动、可以**直接在界面里搜索、排序、杀进程、改优先级**。日常排查系统负载首选。

## 安装与启动

``` bash
sudo apt install htop       # Debian / Ubuntu
sudo dnf install htop       # RedHat 系（EPEL）
htop                        # 启动
htop -u alice               # 仅显示某用户
htop -p 1234,5678           # 仅显示指定 PID
htop -d 20                  # 刷新间隔，单位 0.1 秒（20 = 2 秒）
```

## 界面解读

``` text
  0[||||||||        32.0%]   Tasks: 210, 890 thr; 2 running
  1[|||             12.5%]   Load average: 1.20 0.90 0.80
Mem[||||||||||||2.1G/7.7G]   Uptime: 3 days, 04:12:33
Swp[|               50M/2G]

  PID USER  PRI NI  VIRT   RES   SHR S CPU% MEM%  TIME+  Command
```

| 区域               | 含义                                                                 |
| ---------------- | ------------------------------------------------------------------ |
| 左上 CPU 条         | 每个逻辑核的使用率；颜色区分用户态、内核态、低优先级、IO 等待、窃取等                               |
| Mem 条            | 绿色：已用；蓝色：缓冲；橙色/黄色：缓存；条尾显示已用/总量                                     |
| Swp 条            | 交换分区使用                                                             |
| Tasks            | 进程数、线程数、运行中数量                                                      |
| Load average     | 1、5、15 分钟平均负载，见 [负载与 load average](0304_Linux_Perf_LoadAverage.md) |
| 进程列表 PRI/NI      | 内核优先级 / nice 值，见 [nice renice](0248_Tools_Process_nice.md)         |
| VIRT / RES / SHR | 虚拟 / 常驻 / 共享内存                                                     |
| S                | 进程状态，见 [ps 与 pstree](0246_Tools_Process_ps.md)                     |
| CPU% / MEM%      | 实时 CPU / 内存占比（CPU% 可超过 100%，表示多核）                                  |

CPU 条的默认颜色：蓝色（低优先级）、绿色（普通用户态）、红色（内核态）、橙色（IRQ）、青色（steal/guest）；以 `F2`
设置中的说明为准。

## 快捷键

| 按键              | 功能                                                         |
| --------------- | ---------------------------------------------------------- |
| `F1` / `h`      | 帮助                                                         |
| `F2` / `S`      | 设置（显示列、颜色、条形样式、是否显示线程）                                     |
| `F3` / `/`      | 搜索进程名                                                      |
| `F4` / `\`      | **过滤**：只显示匹配的进程                                            |
| `F5` / `t`      | 树形视图（按父子关系）                                                |
| `F6` / `<` `>`  | 选择排序列                                                      |
| `F7` / `F8`     | 降低 / 提高 nice 值（`]` `[`）                                    |
| `F9` / `k`      | **杀进程**：选择信号                                               |
| `F10` / `q`     | 退出                                                         |
| `Space`         | 标记进程，用于批量操作                                                |
| `u`             | 只看某用户                                                      |
| `H` / `K`       | 隐藏用户线程 / 内核线程                                              |
| `P` / `M` / `T` | 按 CPU / 内存 / 时间排序                                          |
| `I`             | 反转排序                                                       |
| `l`             | 对选中进程执行 `lsof`                                             |
| `s`             | 对选中进程执行 `strace`（需安装 strace）                               |
| `a`             | 设置 CPU 亲和性（绑定核），见 [taskset](0034_Tools_Process_taskset.md) |

## 典型使用流程

``` mermaid
flowchart TD
    A[启动 htop] --> B{系统很慢}
    B --> C["看 CPU 条与 Load：是否高"]
    C --> D["按 P 排序：找占用高的进程"]
    D --> E["F5 树形视图：确认进程来源"]
    E --> F{处理方式}
    F -->|异常进程| G["F9 终止"]
    F -->|优先级太高| H["F7 / F8 调整 nice"]
    F -->|想知道在做什么| I["按 s 用 strace，按 l 看打开的文件"]
```

图中：

  - 先宏观（CPU、内存、负载），再定位到具体进程，最后决定处理动作。
  - 内存条里的"缓存（黄色）"是文件缓存，可被回收，**不代表内存不足**，判断内存压力看 Swp 与可用内存，见 [free 与
    available](0316_Tools_OS_free.md)。

## 与 top 的区别

| 项目           | top      | htop        |
| ------------ | -------- | ----------- |
| 预装           | 几乎所有系统   | 需安装         |
| 滚动与鼠标        | 有限       | 完整支持        |
| 每核 CPU 显示    | 按 `1` 切换 | 默认显示        |
| 杀进程 / 改 nice | 需输入 PID  | 选中后按键       |
| 树形视图         | 按 `V`    | `F5`        |
| 搜索与过滤        | 有限       | `F3` / `F4` |

## 配置

配置保存在 `~/.config/htop/htoprc`，可通过 `F2` 界面修改：

  - 在 Display options 中打开"Hide userland process threads"可减少线程噪音；
  - 在 Columns 里添加 `IO_RATE`（磁盘 I/O）、`PERCENT_CPU`、`STATE` 等；
  - 在 Meters 里添加网络、磁盘 I/O、电池等条形指示。

## 其他同类工具

| 工具                                  | 特点                    |
| ----------------------------------- | --------------------- |
| [btop](0310_Tools_Process_btop.md)  | 更美观，集成 CPU、内存、磁盘、网络面板 |
| `glances`                           | 综合监控，可网页访问            |
| `atop`                              | 记录历史，事后回放             |
| `nmon`                              | 面向性能分析的菜单式监视器         |
| [netdata](0108_Tools_OS_netdata.md) | 网页实时监控                |

## 常见问题

1.  **杀进程提示 permission denied**：需要 sudo 运行 htop，或进程属于其他用户。
2.  **CPU 总是 100% 却找不到进程**：可能在内核态或 IO 等待，按 `F2` 打开 detailed CPU time
    显示，或使用 [perf top](0339_Tools_Perf_perftop.md)。
3.  **线程让列表很乱**：按 `H` 隐藏用户线程。
4.  **显示颜色错乱**：检查 `TERM` 设置，见 [环境变量与 PATH](0202_Tools_Shell_Env.md)。

## 相关文章

  - [top](0009_Tools_Process_top.md)
  - [进程管理总览](0032_Tools_Process.md)
  - [kill](0019_Tools_Process_kill.md)
