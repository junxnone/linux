-----

| Title     | Linux Perf CgroupMemory                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:13:32Z`                               |
| Updated @ | `2026-11-29T17:13:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/321) |

-----

# cgroup 内存限制

cgroup（control groups）是 Linux 内核提供的**资源控制机制**：把一组进程放进一个
cgroup，就能限制、统计和隔离它们使用的 CPU、内存、I/O
等资源。**内存控制器**让你给容器或服务设定内存上限，防止某个应用吃光整机内存——超过限制时，只有该
cgroup 内的进程会被 OOM 杀掉，而不会影响其他服务。cgroup 的整体原理见 [cgroup
v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 概念

``` mermaid
flowchart TD
    R["根 cgroup /sys/fs/cgroup"] --> S1["system.slice 系统服务"]
    R --> U["user.slice 用户会话"]
    S1 --> A["myapp.service memory.max = 2G"]
    S1 --> B["db.service memory.max = 8G"]
    A --> P1["进程 1 进程 2 ..."]
```

图中：

  - cgroup 是**树形层次**：每个节点（如 `myapp.service`）可以单独设置资源限制，子节点受父节点限制约束。
  - systemd 为每个服务、用户会话、容器自动创建 cgroup，因此对服务设置限制其实就是写这些 cgroup 的参数；Docker
    的 `--memory` 同理。
  - 关键结论：一个 cgroup 内所有进程**合计**的内存受限，而不是单个进程。

## cgroup v2 的内存接口

在 cgroup v2（统一层次，现代发行版默认）中，每个 cgroup 目录下的文件控制它的内存：

``` bash
mount | grep cgroup2                                  # 确认使用 cgroup v2
cat /sys/fs/cgroup/cgroup.controllers                 # 可用的控制器：cpu io memory pids ...
systemd-cgls                                          # 树形查看 cgroup 与进程
cat /proc/<pid>/cgroup                                # 进程所属的 cgroup
```

| 文件                          | 含义                                              |
| --------------------------- | ----------------------------------------------- |
| `memory.current`            | 当前内存使用量（字节），含页缓存                                |
| `memory.max`                | **硬上限**：超过后触发该 cgroup 内回收，回收不了就 OOM；`max` 表示无限制 |
| `memory.high`               | **软上限（限流线）**：超过后会被强制回收并被减速（throttle），但不会直接 OOM  |
| `memory.min` / `memory.low` | 内存保护：低于 min 的内存不会被回收；low 是尽力保护                  |
| `memory.swap.max`           | 交换空间上限，设为 0 禁止使用交换                              |
| `memory.swap.current`       | 当前交换使用量                                         |
| `memory.stat`               | 详细统计（anon、file、slab、pgfault、pgmajfault 等）       |
| `memory.events`             | 事件计数：`low`、`high`、`max`、`oom`、`oom_kill`        |
| `memory.pressure`           | PSI 压力信息                                        |
| `memory.oom.group`          | 为 1 时 OOM 整组一起杀                                 |

## 限制的作用层次

``` mermaid
flowchart LR
    U["使用量增长"] --> L{"达到 memory.low"}
    L -->|超过 low| N["正常使用 低于 low 受保护"]
    N --> H{"超过 memory.high"}
    H -->|是| T["强制回收 + 减速 throttle 不杀进程"]
    T --> M{"达到 memory.max"}
    M -->|是 回收失败| O["cgroup 内 OOM：杀死进程"]
```

图中：

  - 内存使用沿着 `low → high → max` 逐级升高，压力逐级增大：`high` 之后进程变慢但存活，`max` 之后才会被
    OOM Kill。
  - 因此**推荐同时设置 `high`（略低）与 `max`**：`high` 给应用"减速信号"，避免直接被杀；`max` 是最后的保险。
  - 触发 OOM 的细节与排查见 [OOM 分析](0320_Linux_Perf_OOM.md)。

## systemd 服务设置

``` bash
sudo systemctl set-property myapp.service MemoryMax=2G MemoryHigh=1800M     # 运行时立即生效并持久化
systemctl show myapp -p MemoryMax,MemoryHigh,MemoryCurrent
systemd-cgtop                                                               # 实时按 cgroup 显示资源，类似 top
```

或者在 unit 文件里（见 [unit 文件编写](0254_Linux_systemd_Unit.md)）：

``` ini
[Service]
MemoryHigh=1800M
MemoryMax=2G
MemorySwapMax=0          # 不允许使用交换
OOMPolicy=stop           # 被 OOM 杀后的处理
OOMScoreAdjust=200
```

``` bash
sudo systemctl daemon-reload && sudo systemctl restart myapp
cat /sys/fs/cgroup/system.slice/myapp.service/memory.max
```

## Docker / 容器

``` bash
docker run -d --memory=512m --memory-swap=512m --name app myimage       # 限制 512M，且不允许额外 swap
docker run -d --memory=1g --memory-reservation=512m myimage              # reservation 类似软限制
docker stats --no-stream                                                 # 使用量与限制
docker inspect app | jq '.[0].HostConfig.Memory'                         # 见 jq 文章
docker inspect -f '{{.State.OOMKilled}}' app
```

Docker 的 `--memory` 对应 `memory.max`；`--memory-swap` 是内存+交换的总上限。容器基础见
[Docker 基础](0295_Linux_Container_Docker.md)。

## 手动创建 cgroup（演示）

``` bash
sudo mkdir /sys/fs/cgroup/demo
echo "+memory" | sudo tee /sys/fs/cgroup/cgroup.subtree_control      # 在根下启用 memory 控制器（视情况）
echo 100M | sudo tee /sys/fs/cgroup/demo/memory.max
echo $$ | sudo tee /sys/fs/cgroup/demo/cgroup.procs                    # 把当前 Shell 放进去
stress-ng --vm 1 --vm-bytes 200M -t 10s                                # 超过 100M，将被 OOM 杀死，见 stress-ng 文章
cat /sys/fs/cgroup/demo/memory.events                                  # oom_kill 计数增加
```

实验后清理：把进程移回、`rmdir /sys/fs/cgroup/demo`。压测工具见
[stress-ng](0334_Tools_Benchmark_stressng.md)。

## 查看使用与排错

``` bash
cat /sys/fs/cgroup/system.slice/myapp.service/memory.stat | head -20
# anon       匿名内存（堆栈）  file  页缓存  shmem  共享内存  slab  内核 slab
# pgfault / pgmajfault  缺页
cat /sys/fs/cgroup/system.slice/myapp.service/memory.events
# high 45  max 3  oom 1  oom_kill 1
cat /sys/fs/cgroup/system.slice/myapp.service/memory.pressure
journalctl -k | grep -i 'memory cgroup out of memory'
```

| 现象                                           | 解读                                                      |
| -------------------------------------------- | ------------------------------------------------------- |
| `memory.events` 的 `high` 持续增加                | 应用在被限流，延迟变大；增大 `MemoryHigh` 或优化内存                       |
| `max` 增加但 `oom_kill` 为 0                     | 触顶后回收成功，没有被杀                                            |
| `oom_kill` \> 0                              | 该 cgroup 发生过 OOM 杀死进程                                   |
| `memory.current` 接近 `memory.max` 但主要是 `file` | 页缓存占用，可被回收，不一定有问题                                       |
| `anon` 持续增长                                  | 应用匿名内存增长，可能泄漏，见 [内存泄漏排查](0318_Linux_Perf_MemoryLeak.md) |

注意：**`memory.current` 包含页缓存**，因此监控应用真实内存要看 `memory.stat` 的 `anon`，否则会误判。

## cgroup v1 与 v2

| 项目     | v1                                                    | v2                             |
| ------ | ----------------------------------------------------- | ------------------------------ |
| 层次     | 每个控制器一棵树                                              | 统一的单一树                         |
| 内存限制文件 | `memory.limit_in_bytes`、`memory.memsw.limit_in_bytes` | `memory.max`、`memory.swap.max` |
| 软限制    | `memory.soft_limit_in_bytes`                          | `memory.high`/`memory.low`     |
| 检查版本   | `stat -fc %T /sys/fs/cgroup` 为 `cgroup2fs` 即 v2       |                                |

新系统（Ubuntu 22.04+、RHEL 9、Fedora）默认 v2。

## 容器内为什么看不到限制

在容器里运行 `free` 看到的是**宿主机**内存（见 [free 与
available](0316_Tools_OS_free.md)），应用据此自行设置缓存/堆大小就会超过 cgroup
限制而被杀。Java、Go 等运行时新版本能识别 cgroup 限制（如 JVM 的
`-XX:+UseContainerSupport`），需确认使用的版本支持；在容器内读取
`/sys/fs/cgroup/memory.max` 才是真实限制。

## 常见问题

1.  **设置了 `memory.max` 仍被杀**：页缓存占用在回收，匿名内存超限才会 OOM；调整应用堆大小，使其小于限制并留出余量。

2.  **`echo` 到 `memory.max` 报错**：未启用 memory
    控制器（`cgroup.subtree_control`）或层次约束（父级未启用）。

3.  **swap 仍被使用**：设置 `memory.swap.max=0` 或 `MemorySwapMax=0`。

4.  **想限制的是单个进程**：cgroup 以组为单位；单进程放到专属 cgroup（`systemd-run --scope -p
    MemoryMax=1G cmd`）：
    
    ``` bash
    systemd-run --scope -p MemoryMax=1G -p MemorySwapMax=0 ./heavy_job
    ```

5.  **限制后性能下降**：`memory.high` 触发回收与限流，观察 `memory.pressure` 与 `high`
    事件，适当调大。

6.  **与内核内存、socket 缓冲**：v2 中 `memory.current`
    也包含内核内存（slab、socket）的计入，注意大量连接的服务。

## 相关文章

  - [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)
  - [OOM 分析](0320_Linux_Perf_OOM.md)
  - [unit 文件编写](0254_Linux_systemd_Unit.md)
  - [Docker 基础](0295_Linux_Container_Docker.md)
