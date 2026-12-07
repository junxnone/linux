-----

| Title     | Linux Perf perfc2c                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:30:13Z`                               |
| Updated @ | `2026-12-07T04:00:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/676) |

-----

# perf c2c 伪共享

**伪共享（False Sharing）**：多个线程修改**位于同一缓存行（通常 64
字节）的不同变量**，导致缓存行在各核之间反复失效与传递（cache
line bouncing），性能急剧下降，而代码上看不出共享。**perf
c2c**（cache-to-cache）通过硬件采样找到这类**缓存行竞争**。

## 现象

``` text
线程 A 写 counter_a，线程 B 写 counter_b；二者相邻，在同一缓存行
→ 每次写都使对方核的缓存行失效（MESI：Modified → Invalid）
→ 双方都在等缓存行传来传去，多线程反而比单线程更慢
```

``` mermaid
flowchart LR
    A["核 0 写 var_a 取得缓存行 M 状态"] --> B["核 1 写 var_b 需要该行 请求失效核 0"]
    B --> C["缓存行从核 0 传到核 1 HITM"]
    C --> A
    D["同一 64 字节缓存行 内含两个变量"] -.-> A
    D -.-> B
```

图中：两个核交替独占同一缓存行，产生大量 **HITM**（Hit Modified，命中另一核已修改的行）事件，是 perf c2c
的核心指标。

## 使用 perf c2c

``` bash
sudo perf c2c record -F 60000 -a -- sleep 10          # 或针对进程：perf c2c record -p <PID> -- sleep 10
sudo perf c2c report --stdio | less
sudo perf c2c report -NN -c pid,iaddr --stdio
```

需要硬件支持（Intel PEBS 的 load latency 与 store，AMD IBS）：`perf mem record`
也依赖这些。虚拟机内通常不可用。

## 读报告

关键表：**Shared Cache Line Distribution Pareto**：

| 列                       | 含义                                   |
| ----------------------- | ------------------------------------ |
| `Rmt Hitm` / `Lcl Hitm` | 跨 socket / 同 socket 的 HITM 次数（越多越严重） |
| `Cacheline` 地址          | 竞争的缓存行                               |
| `Offset`                | 缓存行内的偏移 → 对应哪个变量                     |
| `Source:Line`           | 对应的源码位置（需 `-g`）                      |
| `Tot Hitm %`            | 占全部 HITM 比例                          |

流程：看前几个缓存行 → 看行内各偏移的**读写者与线程** → 对应到结构体字段 →
判断是**真共享**（确实共享的数据，需要无锁/分片）还是**伪共享**（不同字段，只是邻近）。

## 修复伪共享

``` c
// 之前：计数器紧挨着，伪共享
struct stats { long a; long b; };          // a、b 在同一缓存行

// 之后：缓存行对齐/填充
struct stats {
    alignas(64) long a;
    alignas(64) long b;
};
// 或 Linux 内核/GCC：__attribute__((aligned(64)))、____cacheline_aligned_in_smp
// Java：@Contended（需要 -XX:-RestrictContended）；Go：填充 [7]uint64
```

| 方法           | 说明                                                         |
| ------------ | ---------------------------------------------------------- |
| 对齐/填充到 64B   | 最直接，浪费内存                                                   |
| 每线程私有计数，最后汇总 | per-CPU/线程本地变量，见 [per-CPU 变量](0763_Linux_Kernel_PerCPU.md) |
| 把读多写少与写多分开   | 冷热分离                                                       |
| 调整结构体字段顺序    | 常一起写的放一起，不同线程写的分开（`pahole` 查看布局）                           |

``` bash
pahole -C stats ./app                      # 查看结构体偏移与缓存行边界（需要调试信息）
```

## 验证

  - 对比修复前后 `perf stat -e
    cache-misses,LLC-load-misses,mem_load_l3_hit_retired.xsnp_hitm`。
  - 吞吐随线程数应近线性增长。
  - 在多 socket 机器上影响更大（跨 socket HITM 更贵），NUMA 见 [numactl 与 NUMA
    调优](0650_Linux_Perf_numactl.md)。

## 相关

内核同步中的缓存行问题见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[原子操作与内存屏障](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)；PMU
基础见 [CPU 缓存与 perf
计数器](https://junxnone.github.io/xwiki/#/0410_Hardware_PMUs_Perf)。

## Reference

  - [perf-c2c man
    page](https://man7.org/linux/man-pages/man1/perf-c2c.1.html)
  - [Joe Mario: C2C - False Sharing
    Detection](https://joemario.github.io/blog/2016/09/01/c2c-blog/)
