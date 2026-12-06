-----

| Title     | Linux Perf zswap                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:53Z`                               |
| Updated @ | `2026-12-06T03:24:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/653) |

-----

# zswap 与 swappiness 调优

内存紧张时内核把冷页换到 swap。**swappiness** 控制倾向，**zswap**（压缩的 swap
缓存）把要换出的页先**压缩存放在内存池**，命中时无需访问磁盘，显著降低 swap 的
IO 成本。内核机制见 [交换与 zswap](0386_Linux_Kernel_Memory_zswap.md)，添加 swap 见 [增加
Swap](0083_Ubuntu_IncreaseSwap.md)。

## swappiness

``` bash
cat /proc/sys/vm/swappiness        # 默认 60，范围 0–200（5.8+）
sudo sysctl vm.swappiness=10
echo 'vm.swappiness=10' | sudo tee /etc/sysctl.d/99-swap.conf
```

它决定回收时**偏向回收页缓存还是匿名页（换出）**：

| 值   | 倾向                                |
| --- | --------------------------------- |
| 0   | 尽量不 swap（仅在内存即将耗尽时）               |
| 10  | 服务器/数据库常用，优先回收文件缓存                |
| 60  | 默认，均衡                             |
| 100 | 文件页与匿名页一视同仁                       |
| 200 | 更激进换出匿名页（配合 zram/zswap 这类快速 swap） |

注意：`swappiness=0` **不是禁用 swap**；彻底关闭用 `swapoff -a`。

## zswap

``` bash
cat /sys/module/zswap/parameters/enabled
echo Y | sudo tee /sys/module/zswap/parameters/enabled
echo zstd | sudo tee /sys/module/zswap/parameters/compressor      # lz4 速度快，zstd 压缩率高
echo 25  | sudo tee /sys/module/zswap/parameters/max_pool_percent   # 最多使用 25% 内存作压缩池
echo zsmalloc | sudo tee /sys/module/zswap/parameters/zpool
# 启动参数：zswap.enabled=1 zswap.compressor=zstd zswap.max_pool_percent=20
sudo grep -r . /sys/kernel/debug/zswap/                          # stored_pages, pool_total_size, reject_*, written_back_pages
```

``` mermaid
flowchart LR
    A["内存回收 选中冷匿名页"] --> B["zswap 压缩 存入内存池"]
    B --> C{"池已满或压缩率差"}
    C -->|是| D["写回后端 swap 设备 LRU 淘汰"]
    C -->|否| E["留在内存 再次访问 解压 毫秒以下"]
```

图中：zswap 位于内存与 swap 设备之间，作为一层**压缩缓存**；命中时只需解压，避免磁盘 IO；池满后把最冷的页写回 swap。

## zram：另一种方案

``` bash
sudo apt install zram-tools            # 或 systemd-zram-generator
sudo modprobe zram ; echo zstd | sudo tee /sys/block/zram0/comp_algorithm
echo 4G | sudo tee /sys/block/zram0/disksize ; sudo mkswap /dev/zram0 ; sudo swapon -p 100 /dev/zram0
zramctl
```

| 项目        | zswap            | zram                                   |
| --------- | ---------------- | -------------------------------------- |
| 位置        | swap 前的缓存        | 内存里的压缩**块设备**（本身就是 swap）               |
| 需要磁盘 swap | 需要（用于写回）         | 不需要                                    |
| 适合        | 有磁盘 swap 的服务器、桌面 | 无磁盘 swap、嵌入式、低内存设备（Android、Chromebook） |
| 不要同时用     | 两者叠加会重复压缩，建议二选一  |                                        |

## 调优建议

| 场景     | 建议                                                                                      |
| ------ | --------------------------------------------------------------------------------------- |
| 数据库服务器 | `swappiness=1–10`，需要 swap 兜底但避免换出缓冲池                                                    |
| 桌面/开发机 | 默认或 zram + 较高 swappiness                                                                |
| 容器宿主   | 关注 cgroup 内存限制与 swap：`memory.swap.max`，见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md) |
| K8s 节点 | 历史上要求关闭 swap，新版本支持受限 swap                                                               |

## 观察

``` bash
vmstat 1                      # si/so：换入/换出
sar -B 1                      # pgpgin pgpgout pswpin pswpout
free -m ; swapon --show ; cat /proc/<PID>/status | grep VmSwap
cat /proc/pressure/memory     # 内存压力，见 [PSI 压力指标](0643_Linux_Perf_PSI.md)
```

**持续的 `si/so` 非零说明在 swap 颠簸（thrashing）**，要增加内存、降低使用或限制容器，见 [OOM
分析](0320_Linux_Perf_OOM.md)。

## Reference

  - [内核文档 zswap](https://docs.kernel.org/admin-guide/mm/zswap.html)
  - [ArchWiki zram](https://wiki.archlinux.org/title/Zram)
