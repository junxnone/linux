-----

| Title     | Linux Kernel DAX                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:51:28Z`                               |
| Updated @ | `2026-12-06T03:51:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/749) |

-----

# DAX 与持久内存

**持久内存（PMEM，如 Intel Optane DCPMM、CXL 持久内存）** 具有**字节寻址、近 DRAM
延迟、断电保留**的特性。**DAX（Direct Access）**
让文件系统**绕过页缓存**，应用 `mmap` 后**直接用 load/store
访问**持久内存，避免块 IO 与拷贝。

## 传统路径与 DAX 对比

``` mermaid
flowchart LR
    A["传统 mmap 文件"] --> B["页缓存 DRAM 副本"] --> C["块层 写回 到 设备"]
    D["DAX mmap 文件"] --> E["页表直接映射 到 PMEM 物理页"] --> F["用户态 load store 即访问持久介质"]
```

图中：DAX 省掉**页缓存与块层**：用户态指针直接指向
PMEM，读写没有系统调用与拷贝；代价是需要自己保证**持久性顺序**（`CLWB`、`SFENCE`）。

## 设置

``` bash
sudo apt install ndctl daxctl
ndctl list -NDRH                                     # 命名空间、设备、区域
sudo ndctl create-namespace --mode=fsdax --region=region0     # 创建 fsdax 命名空间 /dev/pmem0
sudo ndctl create-namespace --mode=devdax                      # 字符设备 /dev/dax0.0（原始访问）
sudo mkfs.ext4 -b 4096 /dev/pmem0                 # 或 xfs（reflink 需注意）
sudo mount -o dax=always /dev/pmem0 /mnt/pmem      # ext4/xfs 挂载 DAX（6.x：dax=always|inode|never）
mount | grep dax ; findmnt -o TARGET,OPTIONS /mnt/pmem
```

| 模式             | 说明                                                                                               |
| -------------- | ------------------------------------------------------------------------------------------------ |
| **fsdax**      | `/dev/pmemN` 块设备 + 文件系统（ext4/XFS/EROFS）+ DAX，应用 `mmap` 文件直访                                      |
| **devdax**     | 字符设备 `/dev/daxX.Y`，无文件系统，直接 `mmap`（DB、虚拟机）                                                       |
| **sector**     | 带 BTT（块转换表）的原子扇区语义，**不支持 DAX**                                                                   |
| **system-ram** | 把设备重配为普通内存 NUMA 节点，见 [内存热插拔](0738_Linux_Kernel_MemHotplug.md)、[CXL 内存](0739_Linux_Kernel_CXL.md) |

``` bash
sudo daxctl reconfigure-device --mode=system-ram dax0.0     # 作为易失内存使用
```

## 编程

``` c
int fd = open("/mnt/pmem/data", O_RDWR);
ftruncate(fd, len);
char *p = mmap(NULL, len, PROT_READ|PROT_WRITE, MAP_SHARED_VALIDATE | MAP_SYNC, fd, 0);   // MAP_SYNC：元数据同步，才能保证持久
memcpy(p, buf, n);
_mm_clwb(p);                    // 把缓存行写回持久域（x86 CLWB）
_mm_sfence();                   // 排序屏障
// 不需要 msync/fsync！（MAP_SYNC 保证文件元数据已持久）
```

`MAP_SYNC` 只在 DAX 文件系统上允许；普通文件系统返回 `EOPNOTSUPP`，这是**程序判断是否 DAX**
的方法。库：**PMDK**（`libpmem`、`libpmemobj` 提供事务、持久分配器、崩溃一致性），见
[日志与崩溃一致性](0741_Linux_Kernel_Journaling.md) 思想。

## 持久性模型

| 概念         | 说明                                                 |
| ---------- | -------------------------------------------------- |
| ADR / eADR | 平台断电保护域：ADR 保护**内存控制器写队列**，eADR 额外保护 **CPU 缓存**    |
| 持久域        | 数据到达该域才算持久：用 `CLWB + SFENCE`（ADR）；eADR 平台可省去 flush |
| 原子性        | 8 字节对齐写原子；更大结构需自行用日志/事务                            |
| 撕裂写        | 断电时部分更新，用 undo/redo 日志或 PMDK 事务                    |

## 性能与限制

| 项目    | 说明                                                                                 |
| ----- | ---------------------------------------------------------------------------------- |
| 延迟    | 读约 300ns（Optane），比 DRAM 高 \~3 倍，比 NVMe 低 \~100 倍                                   |
| 带宽    | 低于 DRAM，写带宽更低且受并发影响                                                                |
| 页大小   | 2MB 对齐的 DAX 映射可用 PMD 大页，显著降低 TLB 开销，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md) |
| 文件系统  | ext4、XFS、EROFS；Btrfs 不支持；XFS 的 reflink 与 DAX 在新内核才兼容                               |
| 缺页    | 首次访问触发 DAX 缺页（建立 PMD/PTE），初始化阶段可 `MAP_POPULATE`                                    |
| 寿命/硬件 | Intel Optane 已停产；CXL 持久内存、NVDIMM-N 延续该模型                                           |
| 与 CXL | CXL 将 PMEM 与内存扩展统一，见 [CXL 内存](0739_Linux_Kernel_CXL.md)                            |

## 观察

``` bash
ndctl list -N ; daxctl list
sudo pmempool info /mnt/pmem/pool                 # PMDK 工具
perf stat -e dTLB-load-misses ./app
cat /proc/<PID>/smaps | grep -A12 pmem            # FilePmdMapped 等
```

## 适用场景

持久化键值存储/索引（如 RocksDB-PMem）、内存数据库快速重启（秒级恢复大数据集）、日志/WAL
加速、大内存容量扩展；若只需要容量而无持久性，也可作为分层内存。

## Reference

  - [内核文档 DAX](https://docs.kernel.org/filesystems/dax.html)
  - [PMDK](https://pmem.io/pmdk/)
