-----

| Title     | Linux Kernel KSM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:34Z`                               |
| Updated @ | `2026-12-06T03:49:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/733) |

-----

# KSM 内存合并

**KSM（Kernel Samepage Merging）**
周期性扫描进程的匿名页，发现**内容相同**的页就合并为一个**只读共享页**（写时复制），节省内存。适合运行大量相似虚拟机（KVM）或相同容器的主机。

## 原理

``` mermaid
flowchart TD
    A["ksmd 内核线程 周期扫描 madvise MADV_MERGEABLE 的区域"] --> B["对页内容计算校验 放入 不稳定树"]
    B --> C{"找到内容相同的页"}
    C -->|是| D["合并为 一个 KSM 页 稳定树 各进程 PTE 指向它 只读"]
    D --> E["任何进程写 触发 COW 复制 解除合并"]
```

图中：只有**被应用 `madvise(MADV_MERGEABLE)` 标记**的内存才被扫描（QEMU/KVM
默认标记客户机内存）；合并后的页是写时复制，写入即分裂。

## 启用与监控

``` bash
cat /sys/kernel/mm/ksm/run                         # 0 停止 1 运行 2 停止并取消合并
echo 1 | sudo tee /sys/kernel/mm/ksm/run
echo 200 | sudo tee /sys/kernel/mm/ksm/pages_to_scan      # 每次醒来扫描页数
echo 20  | sudo tee /sys/kernel/mm/ksm/sleep_millisecs     # 间隔
grep . /sys/kernel/mm/ksm/*
```

关键统计：

| 文件                    | 含义                                                 |
| --------------------- | -------------------------------------------------- |
| `pages_shared`        | 共享的 KSM 页数（被合并后的实际页）                               |
| `pages_sharing`       | 指向共享页的映射数（**节省 = pages\_sharing − pages\_shared**） |
| `pages_unshared`      | 唯一但被扫描过的页                                          |
| `pages_volatile`      | 频繁变化无法合并的页                                         |
| `full_scans`          | 完整扫描轮数                                             |
| `general_profit`（6.x） | 节省的字节数（扣除开销）                                       |

节省内存 ≈ `(pages_sharing - pages_shared)
× 4KB`。`ksmtuned`（Fedora/RHEL）会按内存压力动态调节。

## 应用与按进程启用

``` bash
# 程序内
madvise(addr, len, MADV_MERGEABLE);
# 5.19+ 进程级：对整个进程启用（不用改代码）
prctl(PR_SET_MEMORY_MERGE, 1, 0, 0, 0);
# 容器/systemd：MemoryKSM=yes （unit 设置）
```

KVM：`virsh` 或 QEMU `-machine mem-merge=on`（默认开）。见 [KVM 与
QEMU](0298_Linux_Virtualization_KVM.md)。

## 取舍

| 优点                   | 缺点                                                                  |
| -------------------- | ------------------------------------------------------------------- |
| 相似 VM 可节省 20%–50% 内存 | `ksmd` 占 CPU（扫描 + 哈希比较）                                             |
| 超卖时更好                | **COW 缺页**使首次写变慢                                                    |
| 无需应用修改               | 与 **THP 冲突**：2MB 大页会被拆成 4KB 才能合并                                    |
|                      | **安全**：内容相同的页被合并，写入时间差可构成**侧信道**（跨租户信息泄露，如 flush+reload 变种）；多租户云常关闭 |
|                      | 增加内存碎片                                                              |

## 何时使用

  - **同质 VM 池**（VDI、测试环境）：大量相同 OS 镜像 → 合并效果好。
  - **不要用于**：低延迟/实时、不同内容负载、不可信多租户、使用大页（见 [THP 与 HugePages
    调优](0652_Linux_Perf_THP.md)）的系统。
  - 替代/补充：\*\*去重镜像（overlayfs/cow）\*\*减少磁盘，内存方面还有 **balloon**、[zswap 与
    swappiness 调优](0653_Linux_Perf_zswap.md)、[DAMON
    访问监控](0655_Linux_Perf_DAMON.md)。

## 排错

``` bash
ps -eo pid,pcpu,comm | grep ksmd           # CPU 占用
cat /proc/<PID>/ksm_stat                    # 进程级 KSM 统计 (6.x)：ksm_rmap_items ksm_zero_pages
```

CPU 过高时降低 `pages_to_scan` 或加大 `sleep_millisecs`。

## Reference

  - [内核文档 KSM](https://docs.kernel.org/admin-guide/mm/ksm.html)
