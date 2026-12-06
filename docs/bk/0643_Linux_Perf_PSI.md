-----

| Title     | Linux Perf PSI                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:43Z`                               |
| Updated @ | `2026-12-06T03:23:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/643) |

-----

# PSI 压力指标

**PSI（Pressure Stall Information，Linux 4.20+）** 直接度量"**任务因为缺少 CPU、内存、IO
资源而被迫等待**的时间占比"，比 CPU 利用率、load average 更直接地反映资源**饱和度**（USE 方法中的
S）。方法论见 [USE 方法](0300_Linux_Perf_USE.md)。

## 文件

``` bash
cat /proc/pressure/cpu
# some avg10=2.50 avg60=1.20 avg300=0.80 total=123456789
cat /proc/pressure/memory
# some avg10=0.00 avg60=0.00 avg300=0.00 total=0
# full avg10=0.00 avg60=0.00 avg300=0.00 total=0
cat /proc/pressure/io
cat /proc/pressure/irq       # 5.x+，需要开启
```

| 字段             | 含义                             |
| -------------- | ------------------------------ |
| `some`         | **至少有一个**任务在等该资源的时间占比（%）       |
| `full`         | **所有非空闲任务**同时在等待（该资源完全停摆）的时间占比 |
| `avg10/60/300` | 最近 10/60/300 秒的滑动平均            |
| `total`        | 累计停顿微秒数                        |

CPU 只有 `some`（因为总有任务在运行时就不算"全部停摆"）。

## 解读

| 表现                         | 含义                                                              |
| -------------------------- | --------------------------------------------------------------- |
| `cpu some avg10` \> 10–20% | CPU 争抢，任务等运行队列，见 [运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)       |
| `memory some` 持续 \> 0      | 正在直接回收/换页，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md) |
| `memory full` \> 0         | 所有任务都卡在内存回收，系统几乎无响应，**即将 OOM**                                  |
| `io full` 高                | 磁盘忙，任务全在等 IO，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)      |

``` mermaid
flowchart LR
    A["任务等待资源 CPU 内存 IO"] --> B["内核按调度域统计 stall 时间"]
    B --> C["/proc/pressure 滑动平均"]
    C --> D["监控告警 与 用户态 OOM 决策"]
    C --> E["cgroup 级 PSI 每个容器独立"]
```

图中：PSI 在内核里按等待事件累计 stall 时间，系统全局与每个 cgroup 都有独立统计，因此能区分"哪个容器受压"。

## cgroup 级 PSI

``` bash
cat /sys/fs/cgroup/system.slice/nginx.service/memory.pressure
cat /sys/fs/cgroup/<group>/{cpu,io,memory}.pressure
```

见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 触发器（poll）

``` c
int fd = open("/proc/pressure/memory", O_RDWR | O_NONBLOCK);
write(fd, "some 150000 1000000", ...);   // 1 秒窗口内 stall 超过 150ms 就触发
poll(fd)  // 收到 POLLPRI 事件
```

**应用**：`systemd-oomd`、`oomd`、Android `lmkd`、`earlyoom` 的内核辅助版，基于 PSI
提前处理内存压力，避免系统整体卡死，见 [OOM 分析](0320_Linux_Perf_OOM.md)。

## 与传统指标对比

| 指标           | 局限                                                                      |
| ------------ | ----------------------------------------------------------------------- |
| CPU 利用率      | 100% 不一定有等待；不反映排队                                                       |
| load average | 混合 R 与 D 状态，无法区分资源，见 [负载与 load average](0304_Linux_Perf_LoadAverage.md) |
| `MemFree`    | 受页缓存影响                                                                  |
| **PSI**      | **直接度量因资源不足造成的延迟占比**                                                    |

## 监控

`node_exporter` 提供 `node_pressure_cpu_waiting_seconds_total` 等指标，可用
`rate()` 计算占比，见 [node\_exporter](0631_Linux_Ops_NodeExporter.md)。

## 注意

  - 内核需 `CONFIG_PSI=y`；部分发行版需 `psi=1` 启动参数。
  - 阈值要结合业务，有的批处理系统本来就持续 CPU 压力。

## Reference

  - [内核文档 PSI](https://docs.kernel.org/accounting/psi.html)
