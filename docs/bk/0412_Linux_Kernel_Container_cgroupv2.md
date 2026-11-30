-----

| Title     | Linux Kernel Container cgroupv2                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:41:36Z`                               |
| Updated @ | `2026-11-30T02:41:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/412) |

-----

# cgroup v2

**cgroup**（control groups）是 Linux
内核的**资源控制与统计**机制：把进程分组，对每组**限制、核算、隔离**CPU、内存、I/O、进程数等资源。它与
[namespace](0411_Linux_Kernel_Container_Namespace.md)（隔离"看到什么"）合起来构成容器；systemd
用它来跟踪与管理每个服务的所有进程。**cgroup v2** 是统一层次的新版本，现代发行版（Ubuntu
22.04+、Fedora、RHEL 9、Debian 11+）默认使用。具体控制器见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)、[cgroup CPU
控制](0376_Linux_Kernel_Sched_cgroupCPU.md)。

## v1 与 v2 的区别

| 对比             | cgroup v1                                                                        | cgroup v2                                          |
| -------------- | -------------------------------------------------------------------------------- | -------------------------------------------------- |
| 层次结构           | **每个控制器一棵独立的树**（`/sys/fs/cgroup/cpu/`、`/memory/`、`/blkio/`…），同一进程在各树中的位置可不同，管理混乱 | **统一的单一层次树**，一个进程只属于一个 cgroup，所有控制器作用于同一棵树         |
| 控制器启用          | 挂载各自控制器                                                                          | 通过 `cgroup.subtree_control` 在树的节点上启用               |
| 进程放置           | 可放在任意层级节点（含非叶节点）                                                                 | **"无内部进程"规则**：非根的有子组的节点，不能同时含进程（进程只放叶子），简化资源分配语义   |
| 内存/IO 记账       | 页缓存回写的 IO 不能正确归属                                                                 | 支持**回写归属**（cgroup writeback），内存与 IO 协同             |
| 压力指标           | 无                                                                                | **PSI**（`*.pressure`）                              |
| 委托（delegation） | 复杂不安全                                                                            | 明确的委托模型，支持 rootless 容器                             |
| 接口             | 各控制器命名不一                                                                         | 文件命名统一（`cpu.max`、`memory.max`、`io.max`、`pids.max`） |

``` bash
stat -fc %T /sys/fs/cgroup/                # cgroup2fs 表示 v2；tmpfs 表示 v1（或混合）
mount | grep cgroup
cat /sys/fs/cgroup/cgroup.controllers       # 本层可用的控制器：cpuset cpu io memory hugetlb pids rdma misc
cat /proc/self/cgroup                       # 本进程所属 cgroup：v2 为单行 0::/user.slice/...
```

## 目录即 cgroup

cgroup v2 通过伪文件系统 `cgroupfs` 暴露为目录树：**目录 = cgroup，创建目录 = 创建 cgroup，把 PID
写入 `cgroup.procs` = 移动进程**。

``` mermaid
flowchart TD
    R["/sys/fs/cgroup 根 cgroup"] --> S1["system.slice 系统服务"]
    R --> U["user.slice 用户会话"]
    R --> M["machine.slice 虚拟机 容器"]
    S1 --> A["nginx.service"]
    S1 --> B["sshd.service"]
    U --> U1["user-1000.slice → session-1.scope"]
    M --> D["docker-abc123.scope"]
```

图中：

  - 树的根由内核提供；systemd 默认建立
    `system.slice`（服务）、`user.slice`（用户会话）、`machine.slice`（虚拟机/容器）三大分支，每个服务是一个
    `.service` cgroup，每个会话是 `.scope`。
  - **资源限制沿树向下约束**：父组的限额是其所有子组总和的上限；子组的限制不会超出父组。
  - `systemd-cgls` 与 `systemd-cgtop` 分别显示树结构和实时资源使用，见
    [systemctl](0186_Tools_OS_systemctl.md)。

<!-- end list -->

``` bash
systemd-cgls | head -30                     # 树形显示 cgroup 与进程
systemd-cgtop                               # 实时按 cgroup 的 CPU/内存/IO，类似 top
ls /sys/fs/cgroup/system.slice/
cat /sys/fs/cgroup/system.slice/sshd.service/cgroup.procs        # 该 cgroup 内的 PID
```

## 常用接口文件

| 文件                                            | 作用                                             |
| --------------------------------------------- | ---------------------------------------------- |
| `cgroup.procs`                                | 列出/写入进程 PID（写入 = 移动进程，整个线程组）                   |
| `cgroup.threads`                              | 线程级（threaded 模式）                               |
| `cgroup.controllers`                          | 本 cgroup 可用的控制器                                |
| `cgroup.subtree_control`                      | 对子 cgroup 启用/禁用控制器：`echo "+cpu +memory" > ...` |
| `cgroup.events`                               | `populated`（是否有进程）、`frozen`                    |
| `cgroup.freeze`                               | 写 1 冻结整个 cgroup 的进程（类似 SIGSTOP 但对整组、对进程透明）     |
| `cgroup.kill`                                 | 写 1 **杀死**组内所有进程（5.14+，比逐个 kill 可靠）            |
| `cgroup.max.depth` / `cgroup.max.descendants` | 限制树深度/后代数                                      |
| `cgroup.stat`                                 | 后代统计                                           |
| `cgroup.type`                                 | `domain`（默认）/ `threaded` / `domain threaded`   |

## 控制器

| 控制器                              | 主要文件                                                                                         | 功能                                                                                                             |
| -------------------------------- | -------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **cpu**                          | `cpu.weight`、`cpu.max`、`cpu.stat`、`cpu.pressure`                                             | 权重与带宽上限，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)                                                |
| **memory**                       | `memory.max/high/low/min`、`memory.swap.max`、`memory.stat`、`memory.events`、`memory.oom.group` | 内存限制与 OOM，见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)、[OOM killer](0390_Linux_Kernel_Memory_OOMKiller.md) |
| **io**                           | `io.max`、`io.weight`、`io.latency`、`io.stat`、`io.cost.*`                                      | 块设备带宽/IOPS 限制与权重，见 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)                                               |
| **pids**                         | `pids.max`、`pids.current`                                                                    | 限制 cgroup 内**进程/线程数**（防 fork bomb）                                                                             |
| **cpuset**                       | `cpuset.cpus`、`cpuset.mems`、`cpuset.cpus.partition`                                          | 限定 CPU 与 NUMA 内存节点，见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md)                                    |
| **hugetlb**                      | `hugetlb.2MB.max`                                                                            | 大页限额，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)                                                         |
| **rdma**、**misc**                |                                                                                              | RDMA 资源、杂项资源（如 SEV 密钥槽）                                                                                        |
| **freezer**（内置于 `cgroup.freeze`） |                                                                                              | 冻结                                                                                                             |
| **perf\_event**                  | （自动）                                                                                         | 按 cgroup 过滤 `perf`（`perf stat --cgroup`）                                                                       |

### 启用控制器与创建 cgroup（手动演示）

``` bash
sudo mkdir /sys/fs/cgroup/demo                                     # 创建
echo "+cpu +memory +pids" | sudo tee /sys/fs/cgroup/cgroup.subtree_control      # 在父级启用，子组才有这些接口
echo 50M | sudo tee /sys/fs/cgroup/demo/memory.max
echo "20000 100000" | sudo tee /sys/fs/cgroup/demo/cpu.max
echo 20 | sudo tee /sys/fs/cgroup/demo/pids.max
echo $$ | sudo tee /sys/fs/cgroup/demo/cgroup.procs                # 把当前 Shell 放进去（之后它的子进程都在此组内）
cat /proc/self/cgroup                                              # 0::/demo
echo 1 | sudo tee /sys/fs/cgroup/demo/cgroup.kill                  # 杀掉组内所有进程（包括当前 Shell）
sudo rmdir /sys/fs/cgroup/demo                                     # 空组才能删除
```

注意"无内部进程"规则：若 `demo` 下还要创建子组并给子组启用控制器，需先把 `demo` 里的进程移到叶子。

## 通过 systemd 使用（推荐）

systemd 是 cgroup 的**单一写入者**（single-writer），手工直接改系统管理的 cgroup 可能被覆盖；推荐通过
systemd 设置：

``` bash
sudo systemctl set-property myapp.service MemoryMax=1G CPUQuota=150% TasksMax=200 IOWeight=200
systemd-run --scope -p MemoryMax=500M -p CPUQuota=50% ./heavy_job         # 临时 cgroup 里运行
systemd-run --user --scope -p MemoryMax=1G ./job                          # 用户级（需委托）
systemctl show myapp -p MemoryMax,CPUQuotaPerSecUSec,TasksMax,ControlGroup
```

unit 中
`Slice=`、`MemoryMax=`、`CPUWeight=`、`IOWeight=`、`TasksMax=`、`Delegate=yes`（把子树委托给服务自己管理，如容器运行时），见
[unit 文件编写](0254_Linux_systemd_Unit.md)。

## 委托与 rootless

  - cgroup v2 允许把一个子树**委托**给普通用户：给用户的 `user@.service` 委托 `cpu io memory
    pids` 控制器，用户进程就能在自己的子树内创建 cgroup 并限制资源。
  - 这是 **rootless 容器**（Podman、rootless Docker）在 v2 上能设置资源限制的基础，见 [Docker
    基础](0295_Linux_Container_Docker.md)。

<!-- end list -->

``` bash
cat /sys/fs/cgroup/user.slice/user-$(id -u).slice/user@$(id -u).service/cgroup.controllers
```

## PSI：压力指标

每个 cgroup（以及系统级 `/proc/pressure/`）提供**压力停顿信息**：

``` bash
cat /sys/fs/cgroup/system.slice/myapp.service/memory.pressure
# some avg10=0.50 avg60=0.20 avg300=0.10 total=1234567
# full avg10=0.00 ...
cat /proc/pressure/cpu /proc/pressure/io /proc/pressure/memory
```

  - `some`：**至少一个**任务因该资源停顿的时间百分比；`full`：**所有**非空闲任务同时停顿的百分比。
  - PSI 比使用率更能反映**资源争用**，`systemd-oomd`、`earlyoom` 据此在内核 OOM 前采取行动，见
    [OOM 分析](0320_Linux_Perf_OOM.md)、[USE
    方法](0300_Linux_Perf_USE.md)。可通过写入 `memory.pressure`
    注册**阈值事件**，用 `poll/epoll` 等待，见
    [epoll](0401_Linux_Kernel_Network_epoll.md)。

## 与 v1 的迁移

``` bash
# 启用 v2（若系统仍是 v1/混合）：内核参数
#   systemd.unified_cgroup_hierarchy=1   （可加 cgroup_no_v1=all）
# 见 内核启动参数 文章
```

迁移注意：旧版 Docker/Kubernetes/Java（\< JDK 15）、监控工具对 v2 支持不完整；需确认运行时版本（Docker
≥ 20.10、runc ≥ 1.0、containerd 1.4+、Kubernetes 1.25+ 稳定支持 v2）。路径与文件名与 v1
不同（`cpu.shares` → `cpu.weight`，`memory.limit_in_bytes` →
`memory.max`，`blkio` → `io`）。

## 观察与调试

``` bash
cat /proc/<pid>/cgroup                                # 进程所属
find /sys/fs/cgroup -name memory.events | xargs grep -H oom_kill 2>/dev/null | grep -v ' 0$'     # 哪些组发生过 OOM kill，见 find 文章
sudo bpftrace -e 'tracepoint:cgroup:cgroup_attach_task { printf("%s -> %s\n", comm, str(args->path)); }'     # 谁在移动进程，见 eBPF 与 bpftrace
journalctl -u myapp -g 'oom'                          # 见 journalctl 文章
```

## 常见问题

1.  **写 `cgroup.procs` 报 `Device or resource busy`/`Operation not
    supported`**：违反"无内部进程"规则，或目标不是叶子；或控制器未在父级启用。
2.  **子 cgroup 没有 `memory.max` 等文件**：父级的 `cgroup.subtree_control`
    没启用该控制器。
3.  **手工设置被 systemd 覆盖**：用 `systemctl set-property`；或把子树 `Delegate=yes`。
4.  **删除 cgroup 失败**：里面还有进程或子组；先 `cgroup.kill`/清空再 `rmdir`。
5.  **容器里的 cgroup 看到的是根**：Cgroup 命名空间的效果，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)。
6.  **v1 工具/脚本失效**：路径与文件名不同，重新适配。
7.  **想统计一个服务全部进程的资源**：`systemd-cgtop`、`cpu.stat`/`memory.stat`，比逐进程汇总准确，因为包含已退出子进程的累计。

## 相关文章

  - [namespace](0411_Linux_Kernel_Container_Namespace.md)
  - [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)
  - [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)
  - [Docker 基础](0295_Linux_Container_Docker.md)
