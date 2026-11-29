-----

| Title     | Linux Perf PageCache                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:16Z`                               |
| Updated @ | `2026-11-29T17:20:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/326) |

-----

# 文件系统缓存与 drop\_caches

Linux 会把**读过的文件内容**和**待写入的数据**暂存在内存里，这块内存叫**页缓存（page
cache）**。它让重复读取快几个数量级，也让写入"秒返回"。理解页缓存、脏页和
`drop_caches`，才能正确解释 `free` 的数字、性能测试结果的波动，以及"为什么写文件很快、断电却丢数据"。

## 页缓存的作用

``` mermaid
flowchart TD
    A["应用 read"] --> B{"数据在页缓存中吗"}
    B -->|"命中"| C["直接从内存返回 微秒级"]
    B -->|"未命中"| D["从磁盘读取 毫秒级或 0.1ms 并放入页缓存"]
    E["应用 write"] --> F["写入页缓存 标记为脏页 立即返回"]
    F -->|"稍后 回写线程 或 fsync"| G["写入磁盘"]
```

图中：

  - 读：先查页缓存，命中就不访问磁盘；未命中才读盘，并把数据留在缓存里供下次使用（还会**预读**后续数据）。
  - 写：数据先写到页缓存，页被标记为**脏页（dirty）**，写系统调用立刻返回；内核的回写线程稍后异步落盘，或应用调用 `fsync`
    强制落盘。
  - 关键结论：页缓存让绝大多数 I/O 在内存里完成；这是 Linux 把空闲内存"用满"的原因，见 [free 与
    available](0316_Tools_OS_free.md)。

## 查看缓存状态

``` bash
free -h                                          # buff/cache 列
grep -E '^(Cached|Buffers|Dirty|Writeback|Active\(file\)|Inactive\(file\)|Shmem|Mapped)' /proc/meminfo
vmstat 1                                         # cache 列、bi/bo
cat /proc/sys/vm/dirty_ratio /proc/sys/vm/dirty_background_ratio
sudo vmtouch -v /path/to/file                    # vmtouch：文件有多少页在缓存中
fincore /path/to/bigfile                         # util-linux：同上
```

`/proc/meminfo` 的字段：

| 字段                                | 含义                                 |
| --------------------------------- | ---------------------------------- |
| `Cached`                          | 页缓存（文件内容）                          |
| `Buffers`                         | 块设备元数据缓冲                           |
| `Dirty`                           | 已修改、待写回磁盘的数据量                      |
| `Writeback`                       | 正在写回的数据量                           |
| `Active(file)` / `Inactive(file)` | 文件页的活跃/不活跃链表（LRU），不活跃页优先回收         |
| `Shmem`                           | tmpfs/共享内存，**也算在 Cached 里但不能直接丢弃** |

## 回写：脏页何时落盘

内核通过一组参数控制脏页的写回：

| 参数（`/proc/sys/vm/`）                      | 含义                                  |
| ---------------------------------------- | ----------------------------------- |
| `dirty_background_ratio`                 | 脏页占可用内存比例超过它时，**后台**回写线程开始写盘（应用不阻塞） |
| `dirty_ratio`                            | 超过它时，**写入进程自己被阻塞**，同步等待回写，应用会明显卡顿   |
| `dirty_expire_centisecs`                 | 脏页存在多久（百分之一秒）后必须写回，默认 3000（30 秒）    |
| `dirty_writeback_centisecs`              | 回写线程唤醒间隔，默认 500（5 秒）                |
| `dirty_bytes` / `dirty_background_bytes` | 用绝对字节数代替比例（设置后比例失效）                 |

``` bash
sudo sysctl vm.dirty_background_ratio=5 vm.dirty_ratio=15
# 大内存机器上比例设置过大，会累积海量脏页，一次回写造成长时间卡顿；建议改用字节数
sudo sysctl vm.dirty_background_bytes=$((256*1024*1024)) vm.dirty_bytes=$((1024*1024*1024))
```

参数调整见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)，实现机制见
[页缓存与写回](0393_Linux_Kernel_Writeback.md)。**`sync`（或
`fsync`）才能保证数据落盘**：

``` bash
sync                       # 把所有脏页写回磁盘
sync -f /mnt/data          # 仅某个文件系统
dd if=/dev/zero of=f bs=1M count=1000 conv=fsync     # 写完后 fsync，测试真实写速度
```

写入后立刻断电，**未同步的脏页会丢失**；数据库等通过 `fsync`/`O_DIRECT` 保证持久性。

## drop\_caches：手动清理

``` bash
sync                                           # 先把脏页写回（drop_caches 只丢弃干净页）
echo 1 | sudo tee /proc/sys/vm/drop_caches     # 释放页缓存
echo 2 | sudo tee /proc/sys/vm/drop_caches     # 释放 dentry 和 inode 缓存（slab 的可回收部分）
echo 3 | sudo tee /proc/sys/vm/drop_caches     # 以上两者
```

| 值 | 释放内容                                                                   |
| - | ---------------------------------------------------------------------- |
| 1 | 页缓存（文件数据）                                                              |
| 2 | 可回收的 slab：dentry、inode 缓存，见 [slabtop 与 smem](0317_Tools_OS_slabtop.md) |
| 3 | 1 + 2                                                                  |

**这是一个诊断/测试工具，不是调优手段。** 缓存本来就在内存紧张时被自动回收，手动清除只会：

  - 让之后的读取全部回到磁盘，**暂时性能下降**；
  - 可能导致"缓存雪崩"：应用重新加载数据，引起 I/O 风暴；
  - 掩盖真正的问题（如内存泄漏）。

**正当用途**：做**磁盘基准测试**前清除缓存，得到"冷缓存"的真实磁盘速度；排查某文件缓存行为；制造内存压力的实验。

## 基准测试里的缓存影响

``` bash
# 冷缓存读取测试
sync; echo 3 | sudo tee /proc/sys/vm/drop_caches
dd if=/data/big.bin of=/dev/null bs=1M                 # 第一次：磁盘速度
dd if=/data/big.bin of=/dev/null bs=1M                 # 第二次：命中缓存，速度远高（假象）
# 绕过页缓存：直接 I/O
dd if=/data/big.bin of=/dev/null bs=1M iflag=direct
fio --name=t --filename=/data/big.bin --rw=read --bs=1M --direct=1     # fio 的 direct=1，见 fio 文章
```

测试磁盘性能必须**绕过缓存**（`O_DIRECT`，`--direct=1`）或使用大于内存的数据集，否则测的是内存速度；参见
[fio](0327_Tools_Benchmark_fio.md)、[基准测试的注意事项](0336_Tools_Benchmark_Notes.md)。

## 控制缓存行为

| 需求            | 做法                                                                                        |
| ------------- | ----------------------------------------------------------------------------------------- |
| 应用自己管理缓存（数据库） | `O_DIRECT` 打开文件，绕过页缓存                                                                     |
| 告知内核访问模式      | `posix_fadvise`：`SEQUENTIAL`、`RANDOM`、`DONTNEED`（丢弃某文件缓存）                                 |
| 读完大文件后不想挤占缓存  | `dd ... iflag=nocache` 或 `nocache` 工具；`fadvise DONTNEED`                                  |
| 单个文件预热        | `cat file > /dev/null`、`vmtouch -t file`（载入缓存）、`vmtouch -e file`（驱逐）                      |
| 限制容器/服务的缓存    | cgroup `memory.max`/`memory.high`（页缓存计入），见 [cgroup 内存限制](0321_Linux_Perf_CgroupMemory.md) |
| 让数据常驻内存       | tmpfs、`mlock`、`vmtouch -L`，见 [mmap 与 brk](0389_Linux_Kernel_Memory_mmap.md)               |

``` bash
vmtouch -e /data/big.bin          # 把某文件从页缓存驱逐（不影响其他文件）
vmtouch -t /data/hot/             # 预载入缓存
```

## 缓存与内存压力

``` mermaid
flowchart LR
    P["内存紧张"] --> R["kswapd 后台回收 优先回收不活跃的干净文件页"]
    R --> S{"仍不足"}
    S -->|"是"| T["换出匿名页到 swap / 直接回收 阻塞分配者"]
    T --> U["仍不足 OOM"]
```

图中：

  - 回收的优先顺序：**不活跃的干净文件页**（直接丢弃，代价最小）→ 脏页先写回再回收 → 匿名页换出到交换区 → 最后才 OOM，见
    [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)、[OOM
    分析](0320_Linux_Perf_OOM.md)。
  - `vm.swappiness`（0–200）控制回收时偏向换出匿名页还是回收文件页：值越大越倾向换出匿名页，值越小越倾向回收页缓存。

<!-- end list -->

``` bash
cat /proc/sys/vm/swappiness                      # 默认 60
sudo sysctl vm.swappiness=10                     # 偏向保留匿名内存，多丢缓存（数据库服务器常见）
```

## 常见问题

1.  **`free` 里 `used` 很小但 `buff/cache` 很大**：正常，缓存可回收。
2.  **复制大文件后系统变卡**：大量脏页在后台回写，占用磁盘带宽；调小 `dirty_*` 比例，或用 `ionice`，见
    [iotop](0324_Tools_OS_iotop.md)。
3.  **写入速度先快后慢**：开始写入缓存（很快），脏页达到阈值后变成磁盘速度。
4.  **`drop_caches` 后内存没有变空**：Shmem/tmpfs、被 mlock 的页、匿名页、不可回收 slab
    不会被丢弃。
5.  **U 盘拔出前要先卸载**：数据可能还在缓存，`umount` 会先同步，见 [mount 与
    fstab](0260_Tools_OS_mount.md)。
6.  **cgroup 里缓存计入限制**：容器 `memory.current` 含缓存，注意监控口径。

## 相关文章

  - [free 与 available](0316_Tools_OS_free.md)
  - [页缓存](0384_Linux_Kernel_Memory_PageCache.md)、[页缓存与写回](0393_Linux_Kernel_Writeback.md)
  - [Memory 指标](0125_Tools_OS_Memory.md)
  - [fio](0327_Tools_Benchmark_fio.md)
