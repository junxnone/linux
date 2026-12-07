---
Title | Linux Perf LittleLaw
-- | --
Created @ | `2026-12-06T03:22:54Z`
Updated @| `2026-12-07T03:58:01Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/linux/issues/636)

---
# Little 定律与排队论

系统性能的许多现象（延迟随负载突增、队列堆积、连接池大小）都能用**排队论**解释。其中最实用的是 **Little 定律**。

## Little 定律

$$L = \lambda \cdot W$$

其中：

- $L$ 为系统中的平均请求数（并发度，包含排队与处理中的）；
- $\lambda$ 为请求到达率（吞吐，单位时间请求数）；
- $W$ 为每个请求在系统中的平均停留时间（响应时间）。

该定律与到达分布、服务时间分布、调度策略无关，只要系统稳定就成立。

**应用**：

| 问题 | 计算 |
| -- | -- |
| 平均延迟 50ms、要支撑 2000 QPS，需要多大并发？ | $L = 2000 \times 0.05 = 100$ 个并发 |
| 连接池大小 | 并发 ≈ QPS × 平均耗时，再留余量 |
| 数据库每查询 10ms、单连接最大 QPS | $1/0.01 = 100$ |
| 线程池大小（CPU 密集） | ≈ 核数；IO 密集 ≈ 核数 × (1 + 等待/计算) |

## 利用率与延迟的关系

对简单的 M/M/1 队列，平均响应时间：

$$W = \frac{S}{1 - \rho}$$

其中：

- $S$ 为平均服务时间（处理一个请求所需时间）；
- $\rho = \lambda S$ 为服务器利用率（0 到 1）；
- 当 $\rho \to 1$，$W \to \infty$。

| 利用率 ρ | 响应时间相对 S |
| -- | -- |
| 50% | 2 倍 |
| 80% | 5 倍 |
| 90% | 10 倍 |
| 95% | 20 倍 |

```mermaid
flowchart LR
    A["到达率 λ 上升"] --> B["利用率 ρ 上升"]
    B --> C["队列长度非线性增长"]
    C --> D["延迟曲线 膝盖 后急剧上升"]
    D --> E["超时 重试 进一步增加 λ 雪崩"]
```

图中：利用率接近 100% 时延迟呈**非线性**飙升；超时重试又提高到达率，形成正反馈（雪崩）。所以容量规划通常让关键资源利用率保持在 60%–70% 以下。

## 对 Linux 排错的启示

- **load average** 反映队列长度（运行队列 + D 状态），见 [负载与 load average](0304_Linux_Perf_LoadAverage.md)、[运行队列与调度延迟](0313_Linux_Perf_RunQueue.md)。
- **iostat 的 `aqu-sz`**（平均队列长度）与 `await` 满足 Little 定律：`aqu-sz ≈ IOPS × await`，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)。
- CPU 利用率 80% 时用户已经能感觉到卡顿，不是"还有 20% 余量"。
- 多队列 / 多服务器（M/M/c）比单个更快的服务器在高利用率下延迟更好。
- 限流、背压、有界队列用于防止队列无限增长。

## 小结

Little 定律用来**估算并发与容量**，M/M/1 模型用来**解释延迟拐点**。真实系统服务时间不是指数分布，但趋势一致，参见 [延迟与吞吐](0301_Linux_Perf_LatencyThroughput.md)、[容量规划](0637_Linux_Perf_Capacity.md)。

## Reference

- Neil Gunther, *Analyzing Computer System Performance with Perl::PDQ*
- [Little's law](https://en.wikipedia.org/wiki/Little%27s_law)



