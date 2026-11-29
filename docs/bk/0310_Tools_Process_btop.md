-----

| Title     | Tools Process btop                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:06:48Z`                               |
| Updated @ | `2026-11-29T17:06:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/310) |

-----

# htop 与 btop

[htop](0247_Tools_Process_htop.md) 和 btop 都是比传统 `top`
更友好的**终端系统监视器**。htop
专注于进程列表与交互操作；**btop**（btop++）则是新一代的"全能仪表盘"，在同一个界面里集成
CPU、内存、磁盘、网络和进程，图形化程度更高，还带有历史曲线。本文对比二者并介绍 btop 的用法。

## btop 是什么

btop 是 bashtop/bpytop 的 C++ 重写版本，特点：

  - **多面板**：CPU（总体与每核曲线、温度）、内存与交换、磁盘使用与 I/O、网络上下行速率与曲线、进程列表。
  - **图形化显示**：用字符绘制折线图、条形图，支持历史走势，一眼看到趋势。
  - **鼠标与菜单**：可点击选择、排序、过滤、杀进程，设置通过菜单完成。
  - **主题**：内置多种配色，可自定义。
  - 比 Python 版本更快、占用更低。

## 安装与启动

``` bash
sudo apt install btop            # Ubuntu 22.04+ 仓库已有
sudo snap install btop           # 或 snap，见 snap 文章
sudo dnf install btop            # Fedora / EPEL
btop                             # 启动
btop --utf-force                 # 终端不识别 UTF-8 时强制
btop -lc                         # 使用低色彩模式（终端色彩有限时）
```

## 界面

``` mermaid
flowchart TD
    subgraph btop 界面
      C["CPU 面板：总体 + 每核 + 温度 + 负载"]
      M["内存 面板：已用 缓存 可用 交换"]
      N["网络 面板：上传 下载 速率曲线"]
      D["磁盘 面板：各挂载点用量与读写"]
      P["进程 面板：排序 过滤 树形 详情"]
    end
```

图中：

  - 上方是总览类面板（CPU、内存、网络、磁盘），可通过快捷键单独显示或隐藏；下方的进程面板是列表与操作区。
  - 面板数据来自 `/proc` 和 `/sys`，因此与
    [vmstat](0307_Tools_OS_vmstat.md)、[mpstat](0308_Tools_OS_mpstat.md)、`free`
    等命令的数据是同源的。
  - 关键结论：btop 适合**打开后一直观察趋势**，htop 适合**快速定位并处理进程**。

## 常用快捷键

| 按键                   | 功能                                                |
| -------------------- | ------------------------------------------------- |
| `Esc` / `m`          | 主菜单                                               |
| `h` / `F1`           | 帮助                                                |
| `q` / `Ctrl+C`       | 退出                                                |
| `1` `2` `3` `4`      | 切换显示 CPU / 内存 / 网络 / 进程 面板                        |
| `5`                  | 磁盘（新版本）                                           |
| `o`                  | 选项（设置）                                            |
| 进程区：`↑↓` `PgUp/PgDn` | 选择进程                                              |
| `f`                  | 过滤进程名                                             |
| `r`                  | 反转排序                                              |
| `←` `→`              | 切换排序列（CPU/内存/PID 等）                               |
| `e`                  | 树形视图                                              |
| `k`                  | 发送信号（杀死进程），见 [信号详解](0249_Tools_Process_Signal.md) |
| `t`                  | 正常终止（SIGTERM）                                     |
| `Enter`              | 查看选中进程的详细信息                                       |
| `+` / `-`            | 调整刷新间隔                                            |
| `b` `n`（网络区）         | 切换网卡                                              |
| `z`                  | 重置网络总流量计数                                         |

快捷键以当前版本的帮助界面（`h`）为准。

## 配置

配置文件 `~/.config/btop/btop.conf`，可在菜单 `o` 里修改，主要选项：

``` ini
color_theme = "Default"             # 主题，themes/ 目录下
update_ms = 2000                    # 刷新间隔
proc_sorting = "cpu lazy"           # 进程排序依据
proc_tree = False                   # 是否默认树形
show_swap = True
show_disks = True
net_auto = True                     # 网络图自动缩放
cpu_graph_upper = "total"           # 上方 CPU 图显示什么
```

## btop 与 htop 对比

| 项目      | htop                               | btop                      |
| ------- | ---------------------------------- | ------------------------- |
| 定位      | 进程管理器（增强 top）                      | 综合系统仪表盘                   |
| 界面      | 简洁：顶部条形图 + 进程表                     | 丰富：多面板 + 历史曲线             |
| 网络/磁盘监控 | 无（需额外 meter）                       | **内置**                    |
| 历史曲线    | 无                                  | 有（CPU、内存、网络）              |
| 资源占用    | 很低                                 | 略高，但仍较轻                   |
| 终端要求    | 普通终端即可                             | 需较好的 UTF-8/色彩支持，小终端窗口显示受限 |
| 进程操作    | 搜索、过滤、杀进程、renice、设置亲和性、strace、lsof | 过滤、杀进程、查看详情；高级操作少         |
| 可定制性    | 中等                                 | 主题与布局丰富                   |
| 适合      | 远程 SSH 快速定位问题                      | 本机常驻监控、观察趋势               |

表后说明：二者都能满足日常使用，常见搭配是 **服务器上装 htop（轻量、稳定），桌面/工作站上用 btop 做常驻仪表盘**。

## 其他同类工具

| 工具                                  | 特点                                           |
| ----------------------------------- | -------------------------------------------- |
| [top](0009_Tools_Process_top.md)    | 所有系统自带，最基础                                   |
| [htop](0247_Tools_Process_htop.md)  | 交互式进程管理                                      |
| `glances`                           | Python，综合监控，可通过浏览器/API 远程查看，可导出到数据库          |
| `atop`                              | 记录历史，事后可回放，适合追溯事故                            |
| `nmon`                              | 菜单式，面向性能分析                                   |
| `bottom (btm)`                      | Rust 编写的类似 btop 的工具                          |
| `iftop` / `nethogs`                 | 网络流量（按连接/按进程）                                |
| `iotop`                             | 磁盘 I/O 按进程，见 [iotop](0324_Tools_OS_iotop.md) |
| [netdata](0108_Tools_OS_netdata.md) | 网页实时监控，适合长期                                  |

## 局限与注意

  - btop 的"历史曲线"只存在于内存里，退出后消失；要保留历史用
    [sar](0048_Tools_Networks_sar.md)、atop 或监控系统，见
    [基线与对比](0303_Linux_Perf_Baseline.md)。
  - 终端窗口太小时，面板会被省略；在 `tmux`/`screen` 中使用要确保 `TERM` 支持 256 色，见
    [tmux](0051_Tools_Remote_tmux.md)、[环境变量与
    PATH](0202_Tools_Shell_Env.md)。
  - 在容器或受限环境中，温度、磁盘、网络等信息可能不完整。
  - 它是**观察**工具；定位问题的流程应遵循 [USE 方法](0300_Linux_Perf_USE.md) 与
    [排错流程](0302_Linux_Perf_Troubleshooting.md)，而不是只盯着仪表盘。

## 常见问题

1.  **界面乱码、边框错位**：终端字体不支持盒绘字符或未设为 UTF-8，加 `--utf-force` 或使用 `-t`（TTY
    模式）。
2.  **没有温度显示**：需要 `sensors` 相关支持，见 [sensors
    温度](0284_Tools_OS_sensors.md)，或权限不足。
3.  **进程 CPU% 与 top 不同**：btop 默认可按"lazy"方式平滑，单位和刷新间隔不同；趋势一致。
4.  **无法杀死进程**：权限不足，用 `sudo btop`；系统关键进程需谨慎。
5.  **网络面板选错网卡**：按 `b`/`n` 切换。

## 相关文章

  - [htop](0247_Tools_Process_htop.md)
  - [top](0009_Tools_Process_top.md)
  - [netdata](0108_Tools_OS_netdata.md)
  - [进程管理总览](0032_Tools_Process.md)
