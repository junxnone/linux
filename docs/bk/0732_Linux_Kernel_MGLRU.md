-----

| Title     | Linux Kernel MGLRU                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:26Z`                               |
| Updated @ | `2026-12-07T03:52:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/732) |

-----

# MGLRU

**MGLRU（Multi-Gen LRU，6.1+）** 是新的页面回收算法，用**多代（generation）**取代传统的
active/inactive 双链表，更准确地识别**冷热页**，显著降低回收时的 CPU
开销和"错杀热页"。Android、ChromeOS、Google 数据中心率先验证，在内存紧张时延迟和
OOM 更少。回收基础见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。

## 传统 LRU 的问题

  - 只有 **active / inactive** 两级，靠 reference bit 反复晋升降级，**冷热区分粗**。
  - 回收时通过 **rmap 反向映射**逐页扫描页表检查访问位，**开销大**（尤其大内存）。
  - 容易误回收热页或扫描大量冷页，导致 swap 抖动、kswapd 占用 CPU。

## MGLRU 设计

``` mermaid
flowchart LR
    A["最年轻代 gen N 最近被访问"] --> B["gen N-1"]
    B --> C["gen N-2"]
    C --> D["最老代 gen min 回收候选"]
    E["aging 扫描页表 批量检查访问位 页晋升到最年轻代"] --> A
    D --> F["eviction 从最老代回收 并 可用 PID 控制器 调整 文件页 匿名页 比例"]
```

图中：页面按**最近访问时间分代**（通常 4 代）；**aging** 阶段以**页表遍历**（批量、按进程）更新访问位，比逐页 rmap
高效；回收只从最老一代取，减少对热页的误伤。

| 机制            | 说明                                    |
| ------------- | ------------------------------------- |
| 多代            | 用代号表示年龄，粒度比 active/inactive 细         |
| 页表遍历          | 对大量映射的页批量检查访问位，局部性好                   |
| **反馈控制（PID）** | 根据 refault（刚被回收又被访问）决定回收匿名页还是文件页      |
| **tier**      | 对通过文件描述符多次访问的页（如缓存）单独分层保护             |
| 工作集保护         | `min_ttl_ms`，防止最近 N 毫秒内访问过的页被回收（保护交互） |

## 启用与配置

``` bash
grep MGLRU /boot/config-$(uname -r)                     # CONFIG_LRU_GEN=y, CONFIG_LRU_GEN_ENABLED=y
cat /sys/kernel/mm/lru_gen/enabled                      # 0x0007 表示全部功能启用
echo y | sudo tee /sys/kernel/mm/lru_gen/enabled        # 开启  （n 关闭）
echo 1000 | sudo tee /sys/kernel/mm/lru_gen/min_ttl_ms  # 1 秒内用过的页不回收，触发 OOM 前保护工作集
sudo cat /sys/kernel/debug/lru_gen                       # 各代页数（需 debugfs）
```

`lru_gen` debugfs 还能**手动 aging/eviction**，用于测试与用户态内存管理（如 DAMON/Android
lmkd）。

## 效果（官方与厂商数据）

| 场景               | 改善                           |
| ---------------- | ---------------------------- |
| 内存紧张的 Chromebook | 减少 OOM kill 与卡顿              |
| Android          | 冷启动与后台应用保活更好                 |
| 数据中心             | 回收 CPU 开销下降（kswapd 占用降低约几十%） |
| 数据库/缓存混合         | 对 `workingset_refault` 更低    |

使用 [PSI 压力指标](0643_Linux_Perf_PSI.md) 与 `vmstat`/`sar -B` 对比开关前后的回收与
swap 行为：

``` bash
vmstat 1 ; sar -B 1                       # pgscan pgsteal  比例 pgsteal/pgscan 越高说明回收效率越高
grep -E 'pgscan|pgsteal|workingset_refault|pgmajfault' /proc/vmstat
```

## 注意

  - 与 cgroup 内存限额集成（每个 memcg 也有多代 LRU），见 [memcg
    实现](0740_Linux_Kernel_Memcg.md)。
  - 对大量**顺序流式访问**（备份、日志读）页的处理更好（不污染工作集）。
  - 5.x 旧内核无此特性；开启后若行为异常，可 `lru_gen/enabled=n` 回退。
  - 与 zswap、swappiness 调优协同：[zswap 与 swappiness
    调优](0653_Linux_Perf_zswap.md)。

## Reference

  - [内核文档
    multigen\_lru](https://docs.kernel.org/admin-guide/mm/multigen_lru.html)
