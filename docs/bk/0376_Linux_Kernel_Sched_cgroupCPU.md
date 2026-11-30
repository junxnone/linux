-----

| Title     | Linux Kernel Sched cgroupCPU                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:14:55Z`                               |
| Updated @ | `2026-11-30T02:14:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/376) |

-----

# cgroup CPU 控制

cgroup（control groups）可以把一组进程放在一起，对它们的 **CPU
使用**做**限额、加权和隔离**。这是容器（Docker/Kubernetes）与
systemd 服务限制 CPU 的底层机制。cgroup 的整体概念见 [cgroup
v2](0412_Linux_Kernel_Container_cgroupv2.md)，内存控制见 [cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)。本文基于 **cgroup
v2**（现代发行版默认）。

## 三种控制方式

| 方式             | 接口（v2）                      | 语义                                                                             |
| -------------- | --------------------------- | ------------------------------------------------------------------------------ |
| **权重（weight）** | `cpu.weight`                | **相对份额**：CPU 竞争时按权重比例分配；CPU 空闲时不限制                                             |
| **带宽上限（max）**  | `cpu.max`                   | **绝对上限**：每个周期内最多使用 `quota` 微秒 CPU，超出被**限流（throttle）**                          |
| **cpuset**     | `cpuset.cpus`、`cpuset.mems` | 限定只能使用**哪些 CPU/内存节点**，见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md) |

关键区别：**权重只在争用时起作用，上限无论是否空闲都限制。** 想"保证最低份额又允许空闲时多用"用权重；想"绝不超过"用 max。

## cpu.weight：相对份额

``` bash
cat /sys/fs/cgroup/system.slice/myapp.service/cpu.weight        # 默认 100，范围 1–10000
echo 200 | sudo tee /sys/fs/cgroup/system.slice/myapp.service/cpu.weight    # 与同级中权重 100 的组相比，获得 2 倍份额
```

在同一个父 cgroup 下，各子组在竞争 CPU 时按权重比例分配：

$$ \\text{share}\_i = \\frac{w\_i}{\\sum\_j w\_j} $$

其中：

  - $w\_i$：子组 $i$ 的 `cpu.weight`。
  - $\\sum\_j w\_j$：**当前有可运行任务**的兄弟组权重之和（空闲的组不参与分配）。
  - 例：A 权重 100、B 权重 300 同时满载，A 约占 25%、B 约占 75%；若 B 空闲，A 可以用满。

底层通过**组调度**实现：每个 cgroup 对应调度器中的一个"调度实体"，组之间按权重分配，组内的任务再用 [CFS 与
EEVDF](0372_Linux_Kernel_Sched_CFS.md) 分配。

> cgroup v1 对应 `cpu.shares`（默认 1024）；Docker 的 `--cpu-shares=512` 是 v1
> 概念，在 v2 上被转换为 `cpu.weight`。

## cpu.max：带宽上限（CFS bandwidth control）

``` bash
cat /sys/fs/cgroup/.../cpu.max            # 默认 "max 100000"
echo "50000 100000" | sudo tee /sys/fs/cgroup/.../cpu.max        # 每 100 ms 周期内最多用 50 ms → 相当于 0.5 个 CPU
echo "200000 100000" | sudo tee .../cpu.max                       # 200ms/100ms → 最多 2 个 CPU（可用多核并行）
echo "max 100000" | sudo tee .../cpu.max                          # 取消限制
```

格式：`quota period`（微秒）。允许使用的 CPU 数：

$$ \\text{CPUs} = \\frac{\\text{quota}}{\\text{period}} $$

其中：

  - $\\text{quota}$：每个周期内，该组所有任务**合计**可用的 CPU 时间（微秒）。
  - $\\text{period}$：周期长度（默认 100000 μs = 100 ms）。
  - 比值即为"可以使用的 CPU 核数"，可以大于 1（如 2.5 个 CPU）。

### 限流的机制与副作用

``` mermaid
flowchart TD
    A["周期开始 quota 补满"] --> B["组内任务运行 消耗 quota"]
    B --> C{"本周期 quota 用完?"}
    C -->|"否"| B
    C -->|"是"| D["限流 throttle：组内所有任务被挂起 直到下一个周期"]
    D --> A
```

图中：

  - 在每个周期里，组内所有 CPU 上的任务共享 quota，**用完就整体被暂停**到周期结束，即使此时 CPU 其他核是空闲的。
  - 这会造成**延迟毛刺**：一个多线程服务在周期前半段用完
    quota（多核并行消耗得快），后半段被"冻结"，请求延迟可能增加几十毫秒（最多接近一个周期长度）。
  - 因此对**延迟敏感**的服务，限额不宜过紧，或调小 `period`（如 10 ms，毛刺上限变小但开销稍增），或改用**权重 +
    cpuset** 代替硬上限。

<!-- end list -->

``` bash
cat /sys/fs/cgroup/.../cpu.stat
# usage_usec 123456789        累计 CPU 时间
# user_usec / system_usec
# nr_periods 12000            已经过的周期数
# nr_throttled 350            被限流的周期数 ← 重点
# throttled_usec 8120000      被限流的总时长
```

`nr_throttled/nr_periods` 比例高、`throttled_usec` 持续增长，说明**该组被限速**，应用会变慢但
`top` 里 CPU 看起来"不高"（容器常见的"CPU 不满却很慢"原因）。与
[运行队列与调度延迟](0313_Linux_Perf_RunQueue.md) 中的 `cpu.stat`
排查一致。

## cpu.pressure：PSI

``` bash
cat /sys/fs/cgroup/.../cpu.pressure
# some avg10=5.00 avg60=2.10 avg300=0.80 total=123456
```

`some`：至少有一个任务因等待 CPU 而停顿的时间百分比；是衡量 CPU **饱和**的好指标（比使用率更能反映等待），见 [USE
方法](0300_Linux_Perf_USE.md)。

## 通过 systemd 设置（推荐）

``` bash
sudo systemctl set-property myapp.service CPUWeight=200 CPUQuota=150%    # 150% = 1.5 个 CPU
systemctl show myapp -p CPUWeight,CPUQuotaPerSecUSec,AllowedCPUs
systemd-cgtop -c                                                          # 按 cgroup 实时显示 CPU，见 systemctl 文章
```

unit 文件中（见 [unit 文件编写](0254_Linux_systemd_Unit.md)）：

``` ini
[Service]
CPUWeight=200            # 相对份额（默认 100）
CPUQuota=150%            # 绝对上限
AllowedCPUs=4-7          # cpuset
CPUAffinity=4-7          # 仅设置亲和性（taskset 方式），不是 cgroup
Nice=5
```

同样适用于 **slice**：对 `user.slice`/`system.slice` 设置权重，实现"桌面优先于后台任务"等策略。

## Docker / Kubernetes

``` bash
docker run --cpus=1.5 myimage                     # cpu.max = 150000 100000
docker run --cpu-shares=512 myimage               # 相对份额（默认 1024）
docker run --cpuset-cpus=0-3 myimage              # 绑定 CPU
docker stats --no-stream                           # CPU% 以宿主机核数为 100% 基准
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/cpu.max     # 在宿主机查看
```

| Kubernetes                     | cgroup                            |
| ------------------------------ | --------------------------------- |
| `resources.requests.cpu: 500m` | `cpu.weight`（按 request 比例，保证最低份额） |
| `resources.limits.cpu: 1`      | `cpu.max`（硬上限，会被限流）               |

K8s 中常见建议：**对延迟敏感的服务谨慎设置 CPU limit**（限流毛刺），可只设 request；详见 [Docker
基础](0295_Linux_Container_Docker.md)。

## 层次结构与规则

  - 父组的限制约束所有子组（子组总和不能超过父组的 `cpu.max`）。
  - 控制器必须在父组的 `cgroup.subtree_control` 中启用（`+cpu`）才能在子组使用。
  - cgroup v2 的"**无内部进程**"规则：同时有子组和进程的非叶节点，只有叶子能放进程（根组例外）。
  - RT 任务在 cgroup 里需要特别处理（`CONFIG_RT_GROUP_SCHED`）：见 [实时调度 FIFO RR
    DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)。

## 实验演示

``` bash
sudo mkdir /sys/fs/cgroup/demo
echo "+cpu" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
echo "50000 100000" | sudo tee /sys/fs/cgroup/demo/cpu.max          # 限制 0.5 核
echo $$ | sudo tee /sys/fs/cgroup/demo/cgroup.procs                  # 把当前 Shell 放进去
stress-ng --cpu 4 --timeout 20s &                                    # 四个满载进程，见 stress-ng 文章
top -b -n1 | head -12                                                # 合计 CPU 约 50%
cat /sys/fs/cgroup/demo/cpu.stat                                     # nr_throttled 增长
```

结束后把进程移回（`echo $$ > /sys/fs/cgroup/cgroup.procs`）并 `rmdir
/sys/fs/cgroup/demo`。

## 常见问题

1.  **容器 CPU 使用率不高但很慢**：被 `cpu.max` 限流；看 `cpu.stat` 的
    `nr_throttled`/`throttled_usec`，提高 limit 或调整 period。
2.  **容器里 `nproc`/`top` 显示宿主机核数**：看不到限额，应用据此创建过多线程（如 JVM、Go 的
    `GOMAXPROCS`），导致限流；新版运行时能识别 cgroup 限额，或手动设置线程数。
3.  **权重设置了没有效果**：只在**CPU 争用**时才起作用，机器空闲时不会限制。
4.  **`cpu.max` 写入报错**：未启用 cpu 控制器（`cgroup.subtree_control`），或值格式不对。
5.  **多核应用 quota 很快用完**：8 个线程并行，50 ms quota 约 6 ms 就耗尽，然后被冻结；考虑 `period`
    调小或限额放宽。
6.  **cgroup v1 与 v2 混用**：现代系统统一用 v2，检查 `stat -fc %T /sys/fs/cgroup`，见
    [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)。

## 相关文章

  - [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)
  - [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)
  - [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)
  - [nice renice](0248_Tools_Process_nice.md)
