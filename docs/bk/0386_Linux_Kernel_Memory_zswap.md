-----

| Title     | Linux Kernel Memory zswap                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:21:52Z`                               |
| Updated @ | `2026-11-30T02:21:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/386) |

-----

# 交换与 zswap

**交换（swap）**是把**不常用的匿名页**（堆、栈，没有磁盘副本）写到磁盘上的交换区，腾出物理内存；之后需要时再读回。它让系统能运行"工作集总和大于物理内存"的程序，并给内存峰值提供缓冲。**zswap**
与 **zram** 则用**压缩**在内存里缓存/充当交换空间，大幅降低换页的磁盘代价。回收整体见 [内存回收与
kswapd](0385_Linux_Kernel_Memory_Reclaim.md)，配置见 [增加
Swap](0083_Ubuntu_IncreaseSwap.md)。

## 交换的流程

``` mermaid
flowchart TD
    A["内存紧张 kswapd 选中冷的匿名页"] --> B["分配 swap 槽位 把页内容写到 swap 设备或文件"]
    B --> C["页表项改为 交换项 记录 swap 位置 Present=0 释放物理页"]
    C --> D["进程再次访问该地址 触发缺页 主缺页"]
    D --> E["do_swap_page：从 swap 读回 到新物理页 恢复页表映射"]
```

图中：

  - 换出只处理**匿名页**；文件页有磁盘副本，直接丢弃或写回即可，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)。
  - 页被换出后，PTE 不再指向物理页，而是记录**交换项**（swap 设备编号+槽位）；再次访问触发 **主缺页**，从磁盘读回，这是
    swap 引起**明显卡顿**的原因，见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。
  - 读回的页会短暂同时存在于内存与 swap（**swap cache**），若之后未被修改可免于再次写出。

## 管理 swap

``` bash
swapon --show                      # 已启用的交换区：类型、大小、已用、优先级
free -h                            # Swap 行
cat /proc/swaps
cat /proc/meminfo | grep -i swap   # SwapTotal SwapFree SwapCached

# 创建 swap 文件
sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile    # 权限必须 600，见 权限 文章
sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab     # 见 mount 与 fstab 文章
sudo swapoff -a                    # 关闭所有（需要有足够内存容纳被换出的内容）
sudo swapon -p 10 /dev/sdb2        # 设优先级：数字大的先用
```

| 选择            | 说明                                                                               |
| ------------- | -------------------------------------------------------------------------------- |
| swap 分区 vs 文件 | 现代内核性能几乎无差别，文件更灵活（Btrfs 需特殊处理：`chattr +C` 或 `btrfs filesystem mkswapfile`）       |
| 多个 swap       | 同优先级轮询使用，不同优先级先用高的                                                               |
| 大小            | 经验：内存小（\< 2 GiB）配 2× 内存；中等配 1× 或更少；大内存服务器几 GiB 作缓冲；\*\*休眠（hibernate）\*\*需 ≥ 内存大小 |
| SSD           | 现代 SSD 可作 swap，注意写入磨损，zswap 能显著减少写入                                              |

## zswap：swap 前的压缩缓存

**zswap** 是内核特性：被换出的页**先压缩放进内存中的池（zpool）**，不立即写磁盘；池满时再把最旧的压缩页写到真正的 swap
设备。

``` mermaid
flowchart LR
    A["要换出的页"] --> B["zswap：压缩 lz4 zstd 放入内存池 约 2 到 3 倍压缩"]
    B -->|"池未满"| C["留在内存 再次访问时 解压 微秒级"]
    B -->|"池满 LRU 最旧的"| D["解压后写到 swap 设备 磁盘 毫秒级"]
```

图中：

  - 压缩换页的代价是 CPU（微秒级），远低于磁盘（毫秒级）；很多"换出"其实**根本没写到磁盘**，读回也只需解压。
  - 压缩比通常 2–3 倍，等于"用 CPU 换内存"，在内存紧张但 CPU 有余时收益明显，也大幅减少 SSD 写入。
  - **zswap 需要后备 swap 设备**才能在池满时有去处。

<!-- end list -->

``` bash
cat /sys/module/zswap/parameters/enabled              # Y / N
echo Y | sudo tee /sys/module/zswap/parameters/enabled
cat /sys/module/zswap/parameters/compressor           # lzo / lz4 / zstd
echo zstd | sudo tee /sys/module/zswap/parameters/compressor
cat /sys/module/zswap/parameters/max_pool_percent     # 池最多占内存比例（默认 20）
sudo grep -r . /sys/kernel/debug/zswap/ 2>/dev/null   # pool_total_size stored_pages written_back_pages 等（debugfs）
# 永久启用：内核启动参数 zswap.enabled=1 zswap.compressor=zstd，见 内核启动参数
```

## zram：压缩的内存块设备

**zram** 创建一个**内存中的压缩块设备**（`/dev/zram0`），把它当 swap 用：页换出到 zram 就是压缩后存在
RAM 里，**不需要任何磁盘**。

``` bash
sudo modprobe zram
echo zstd | sudo tee /sys/block/zram0/comp_algorithm
echo 4G  | sudo tee /sys/block/zram0/disksize           # 虚拟大小（压缩后实际占用更少）
sudo mkswap /dev/zram0 && sudo swapon -p 100 /dev/zram0  # 高优先级优先使用
zramctl                                                  # 查看压缩比、占用
```

## zswap 与 zram 对比

| 对比  | zswap                          | zram                                |
| --- | ------------------------------ | ----------------------------------- |
| 形态  | swap 的**前端缓存**，需要真实 swap 设备作后备 | 独立的**压缩内存块设备**，可单独作 swap            |
| 池满时 | 最旧页写回真实 swap（LRU 淘汰，冷数据落盘）     | 无处可去，满了就满了（可再配磁盘 swap 但不会自动迁移冷页）    |
| 磁盘  | 需要                             | 不需要（适合无盘/嵌入式/手机/ChromeOS、Fedora 默认） |
| 适用  | 服务器、有 SSD/HDD 作 swap 的桌面       | 无盘、低内存设备、想完全避免磁盘 swap               |
| 注意  | 两者不要同时作用于同一场景（二次压缩），择一         |                                     |

## 对性能的影响与判断

| 现象                        | 解读                                                                   |
| ------------------------- | -------------------------------------------------------------------- |
| swap 有少量已用、`si/so` 为 0    | 正常：冷页被换出，腾出缓存空间                                                      |
| `si`/`so` 持续非零、`wa` 高、响应慢 | **抖动**：工作集超出内存，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md) |
| `SwapCached`              | 已换入但仍在 swap 里有副本的页                                                   |
| 想让应用内存不被换出                | 降低 `swappiness`、`mlock`、cgroup 的 `memory.swap.max=0`                 |
| swap 用满                   | 之后只能 OOM，见 [OOM 分析](0320_Linux_Perf_OOM.md)                          |

``` bash
vmstat 1                       # si so 列
sar -S 1                       # swap 使用率历史，见 sar 文章
sudo smem -s swap -r | head    # 哪些进程用了 swap，见 slabtop 与 smem
grep VmSwap /proc/<pid>/status
```

## 加密与休眠

  - swap 可能包含**敏感数据**（密码、密钥片段）。可用 [LUKS 磁盘加密](0264_FileSystem_LUKS.md)
    加密 swap 分区，或 `cryptswap`（每次启动随机密钥）。
  - **休眠（hibernate）** 把全部内存写入 swap 再断电；需要足够大且固定的 swap，并配置 `resume=`；加密
    swap 与休眠配合需要持久密钥。

## 常见问题

1.  **要不要完全关闭 swap**：不建议；少量 swap（或
    zswap）提供缓冲并让内核更好地利用缓存；对延迟极敏感的专用服务可关并严格限内存。
2.  **swap 用了很多但系统不慢**：多为长期不用的冷页，正常。
3.  **容器/K8s 与 swap**：默认可能禁止 swap；cgroup v2 的 `memory.swap.max` 控制，见
    [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md)。
4.  **`swapoff` 卡很久**：要把 swap 内容全读回内存，内存不足会失败/触发 OOM。
5.  **swap 文件权限警告**：必须 `chmod 600`，否则 `swapon` 警告 insecure permissions。

## 相关文章

  - [增加 Swap](0083_Ubuntu_IncreaseSwap.md)
  - [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)
  - [free 与 available](0316_Tools_OS_free.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
