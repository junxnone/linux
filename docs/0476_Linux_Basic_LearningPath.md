---
Title | Linux Basic LearningPath
-- | --
Created @ | `2026-12-06T02:43:21Z`
Updated @| `2026-12-06T02:43:21Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/linux/issues/476)

---
# Linux 学习路线

给零基础或希望系统梳理 Linux 的读者一条由浅入深的路径。本站 [Linux RoadMap](0130_Linux_RoadMap.md) 给出完整条目，这里只提炼主线和每阶段的验证目标。

## 总体路径

```mermaid
flowchart LR
    A["入门 安装 目录 权限"] --> B["命令行 Shell 文本 文件"]
    B --> C["系统管理 进程 服务 磁盘 网络"]
    C --> D["性能与排错"]
    D --> E["内核基础"]
    E --> F["驱动与内核开发"]
    C --> G["云原生与运维"]
    C --> H["安全"]
```

图中：

- 主干从左到右是**由使用到原理**：先会用，再会管，再会查，最后理解内核。
- 分支 G、H 是从"系统管理"出发的**应用方向**，可以与性能内核并行学习。

## 各阶段目标

| 阶段 | 学什么 | 验收标准 |
| -- | -- | -- |
| 1 入门 | 安装发行版、目录结构、权限、用户组、包管理 | 能独立装机并装软件、改权限 |
| 2 命令行 | Shell、grep/sed/awk、find、ssh、tmux | 用一行命令完成日志统计 |
| 3 系统管理 | systemd、磁盘 LVM、网络、防火墙、备份 | 部署一个服务并设置开机自启、备份 |
| 4 性能排错 | USE 方法、top/iostat/perf/strace | 定位一次 CPU 飙高或 IO 慢的根因 |
| 5 内核基础 | 进程、内存、调度、文件系统、网络栈 | 能解释一次 `read` 在内核走过的路径 |
| 6 驱动开发 | 内核模块、字符设备、设备模型 | 写出并加载一个字符设备模块 |

表中"验收标准"是每阶段的自检问题。

## 学习方法建议

1. **动手优先**：每个概念在虚拟机或 [WSL](0195_Linux_Install_WSL.md) 里敲一遍。
2. **man 优先**：养成用 `man`、`--help` 查文档的习惯，见 [帮助系统](0201_Tools_Shell_Help.md)。
3. **写笔记与脚本**：把重复操作写成脚本。
4. **复盘排错**：每次故障记录现象、假设、验证、结论。

## Reference

- [Linux Journey](https://linuxjourney.com/)
- [The Linux Command Line](https://linuxcommand.org/tlcl.php)


