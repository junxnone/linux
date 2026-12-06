-----

| Title     | Linux Kernel CgroupV1V2                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:58:51Z`                               |
| Updated @ | `2026-12-06T03:58:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/769) |

-----

# cgroup v1 与 v2 对比

cgroup（control groups）限制并统计进程组的资源。**v1**
每个控制器（cpu、memory、blkio…）有**独立层级树**；**v2**
采用**统一层级**，行为一致、接口简化，是现在的默认（systemd 247+、Fedora 31+、Ubuntu 21.10+）。v2
详细见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 结构差异

``` mermaid
flowchart TD
    subgraph V1["v1 多层级"]
        A1["cpu 树"] 
        A2["memory 树"]
        A3["blkio 树"]
        A4["同一进程在每棵树里 位置可以不同"]
    end
    subgraph V2["v2 统一层级"]
        B1["一棵树 /sys/fs/cgroup"] --> B2["子 cgroup 同时启用 cpu memory io pids"]
    end
```

图中：v1 里进程在 cpu 树与 memory 树的位置可以不同，难以统一管理；v2 一棵树，一个进程只属于一个
cgroup，资源控制器按需开启（`cgroup.subtree_control`）。

## 对比

| 项目    | v1                                                       | v2                                                                                                |
| ----- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| 层级    | 每个控制器独立                                                  | **统一**                                                                                            |
| 进程放置  | 可在内部节点                                                   | **"无内部进程"规则**：启用控制器的非叶节点不能直接含进程                                                                   |
| 内存控制  | `memory.limit_in_bytes`、`soft_limit`、独立 kmem/tcp、`memsw` | `memory.max/high/low/min`、统一 kmem、`swap.max`，见 [内存 cgroup 限流排查](0654_Linux_Perf_MemcgThrottle.md) |
| IO    | `blkio` 只控制 direct IO（缓冲写不计）                             | `io` 控制器能计入**缓冲写**（配合页缓存回写）                                                                       |
| CPU   | `cpu.shares`、`cfs_quota_us/period_us`                    | `cpu.weight`、`cpu.max`，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md)                    |
| 压力信息  | 无                                                        | **PSI**：`memory.pressure` 等，见 [PSI 压力指标](0643_Linux_Perf_PSI.md)                                  |
| 委托    | 复杂                                                       | 安全委托给非特权用户（`systemd --user`）                                                                      |
| 事件/监控 | eventfd                                                  | `memory.events`、`cgroup.events` + inotify                                                         |
| OOM   | 每 cgroup                                                 | `memory.oom.group` 整组杀                                                                            |

## 查看当前版本

``` bash
stat -fc %T /sys/fs/cgroup            # cgroup2fs = v2；tmpfs = v1 或混合
mount | grep cgroup
cat /proc/self/cgroup                  # 0::/user.slice/... 为 v2
# 启动参数切换：systemd.unified_cgroup_hierarchy=0 回到 v1（逐渐被移除）；cgroup_no_v1=all
```

## 常见文件映射

| v1                                 | v2                               |
| ---------------------------------- | -------------------------------- |
| `cpu.cfs_quota_us / cfs_period_us` | `cpu.max`（`200000 100000` 即 2 核） |
| `cpu.shares`                       | `cpu.weight`（1–10000，默认 100）     |
| `memory.limit_in_bytes`            | `memory.max`                     |
| `memory.soft_limit_in_bytes`       | `memory.high` / `memory.low`     |
| `memory.memsw.limit_in_bytes`      | `memory.swap.max`                |
| `blkio.throttle.read_bps_device`   | `io.max`（`8:0 rbps=...`）         |
| `pids.max`                         | `pids.max`（相同）                   |
| `cpuset.cpus`                      | `cpuset.cpus`（+ partition 支持）    |

``` bash
# v2 示例：限制 2 核 + 1GB
sudo mkdir /sys/fs/cgroup/demo
echo "+cpu +memory +io" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
echo "200000 100000" | sudo tee /sys/fs/cgroup/demo/cpu.max
echo 1G | sudo tee /sys/fs/cgroup/demo/memory.max
echo $$ | sudo tee /sys/fs/cgroup/demo/cgroup.procs
systemd-run --scope -p CPUQuota=200% -p MemoryMax=1G ./app       # 见 [systemd-run 与 scope](0561_Linux_systemd_Run.md)
```

## 迁移注意

  - **容器运行时**：Docker 20.10+、containerd、runc、Podman、Kubernetes 1.25+ 都支持
    v2；老版本只认 v1。
  - 监控与工具：cAdvisor、`docker stats`、旧脚本里读取 `/sys/fs/cgroup/memory/...`
    路径要改。
  - JVM 需 8u372+/11.0.16+/15+ 才正确识别 v2 限额。
  - 部分 v1 独有特性（`net_cls`、`net_prio`、`devices` 控制器）v2 用
    eBPF（`BPF_PROG_TYPE_CGROUP_DEVICE`）替代。
  - 迁移建议先在测试节点启用 v2，验证内存/CPU 限额行为（`memory.high` 的限流语义不同）。

## Reference

  - [cgroup v2 文档](https://docs.kernel.org/admin-guide/cgroup-v2.html)
  - [Kubernetes 关于 cgroup
    v2](https://kubernetes.io/docs/concepts/architecture/cgroups/)
