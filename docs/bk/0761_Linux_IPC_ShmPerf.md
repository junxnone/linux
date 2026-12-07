-----

| Title     | Linux IPC ShmPerf                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:33Z`                               |
| Updated @ | `2026-12-07T03:49:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/761) |

-----

# 共享内存性能对比

进程间通信有多种方式，**共享内存**因为**避免数据拷贝与系统调用**而最快，但需要**自己同步**。本文对比各方式的**延迟与吞吐**，并给出测量方法。各
IPC 基础见 [IPC 总览](0086_Linux_IPC.md)。

## 路径对比

``` mermaid
flowchart LR
    A["管道 socket 消息队列"] --> B["write 用户→内核缓冲 拷贝 1 系统调用"]
    B --> C["read 内核→用户 拷贝 2 系统调用"]
    D["共享内存"] --> E["双方 mmap 同一物理页 直接 load store 无系统调用无拷贝"]
```

图中：基于内核缓冲的 IPC 每次传输要**两次拷贝与两次系统调用**；共享内存两边映射同一物理页，数据**零拷贝**，只剩同步成本。

## 典型数据（量级，视 CPU 而定）

| 方式                 | 小消息延迟（往返）        | 大块吞吐           | 备注                                                            |
| ------------------ | ---------------- | -------------- | ------------------------------------------------------------- |
| 共享内存 + 自旋/无锁环      | **约 0.1–0.5 µs** | 受内存带宽（数十 GB/s） | 需同步，占 CPU                                                     |
| 共享内存 + futex/信号量   | 约 2–5 µs         | 高              | 阻塞等待，见 [信号量](0088_Linux_IPC_Semaphore.md)                     |
| 管道（pipe）           | 约 3–8 µs         | 约 1–5 GB/s     | 64KB 缓冲，可 `splice`/大 `F_SETPIPE_SZ`                           |
| Unix domain socket | 约 4–10 µs        | 约 2–6 GB/s     | 支持 fd 传递，见 [Unix domain socket](0406_Linux_IPC_UnixSocket.md) |
| POSIX/SysV 消息队列    | 约 5–10 µs        | 较低             | 有消息边界，见 [消息队列](0405_Linux_IPC_MessageQueue.md)                |
| TCP 回环             | 约 10–25 µs       | 约 1–4 GB/s     | 经过完整协议栈                                                       |
| D-Bus              | 数十 µs            | 低              | 带路由与序列化，见 [D-Bus](0759_Linux_IPC_DBus.md)                     |
| eventfd 通知         | 约 2–4 µs         | —              | 仅通知，见 [eventfd signalfd timerfd](0758_Linux_IPC_EventFD.md)   |

以上为经验量级，具体需要用自己的机器测量；跨 NUMA、跨 socket 会增加延迟。

## 共享内存方式

| API                                        | 说明                                                                            |
| ------------------------------------------ | ----------------------------------------------------------------------------- |
| POSIX `shm_open` + `mmap`                  | `/dev/shm/name`，现代首选，见 [共享内存](0087_Linux_IPC_SharedMemory.md)                 |
| System V `shmget`/`shmat`                  | 老接口，`ipcs` 管理                                                                 |
| `memfd_create` + fd 传递                     | 匿名、可密封（seals），配合 [socketpair 与 SCM\_RIGHTS](0760_Linux_IPC_SCMRights.md) 传递   |
| `mmap` 匿名共享（`MAP_SHARED \| MAP_ANONYMOUS`） | fork 前创建，父子共享                                                                 |
| **大页共享内存**                                 | `MAP_HUGETLB`/hugetlbfs，减少 TLB，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md) |

## 同步方案对比

| 方案                        | 延迟 | CPU       | 说明                                                            |
| ------------------------- | -- | --------- | ------------------------------------------------------------- |
| **自旋 + 原子变量**（SPSC 环形缓冲）  | 最低 | 100% 占一个核 | 实时/低延迟；需绑核，见 [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md) |
| 自旋后 `futex` 回退            | 低  | 按需        | 兼顾                                                            |
| 进程共享 `pthread_mutex`/条件变量 | 中  | 低         | `PTHREAD_PROCESS_SHARED`，robust mutex 处理崩溃                    |
| 信号量                       | 中  | 低         |                                                               |
| `eventfd`/管道通知            | 中  | 低         | 配合 epoll                                                      |

无锁单生产单消费环形队列（概念）：

``` c
struct ring { _Atomic uint64_t head, tail; char buf[N]; };   // 缓存行对齐 head/tail，避免伪共享
// 生产者：写 buf[head % N] 后 atomic_store_explicit(&head, head+1, memory_order_release)
// 消费者：atomic_load_explicit(&head, memory_order_acquire) 后读 buf[tail % N]
```

伪共享问题见 [perf c2c 伪共享](0676_Linux_Perf_perfc2c.md)，无锁结构见
[无锁队列](0766_Linux_Kernel_LockFree.md)，内存序见 [内核内存模型
LKMM](0764_Linux_Kernel_LKMM.md)。

## 测量方法

``` bash
# 管道/Unix socket 往返延迟与吞吐
sudo apt install lmbench
lat_pipe ; lat_unix ; bw_pipe ; bw_unix ; lat_tcp -s localhost
# 自己写：ping-pong 循环 N 次，取 (总时间 / N / 2) 为单程延迟
perf stat -e context-switches,cpu-migrations,cache-misses ./pingpong
taskset -c 2,3 ./pingpong                        # 绑到同 socket 不同核；对比同核超线程、跨 NUMA
sudo perf c2c record ... ; sudo perf sched record
```

对比条件要固定：绑核、关闭频率变化（[CPU governor
调优](0646_Linux_Perf_Governor.md)）、预热、多次取中位数，见
[性能回归测试](0638_Linux_Perf_Regression.md)。

## 选择

``` mermaid
flowchart TD
    A["进程间通信需求"] --> B{"延迟/吞吐极致"}
    B -->|是| C["共享内存 + 无锁环 + 绑核"]
    B -->|否| D{"需要传 fd 凭据 消息边界"}
    D -->|是| E["Unix domain socket SEQPACKET"]
    D -->|否 简单流水| F["管道"]
    A --> G{"跨主机 或 需要路由"}
    G -->|是| H["TCP gRPC 消息队列服务"]
```

图中：**能共享内存且愿意处理同步**时最快；需要边界、凭据、fd 传递时选 Unix socket；跨主机用网络协议。

## 陷阱

  - 共享内存无访问控制边界：一个进程写坏数据，其他进程崩溃；需校验和/版本号。
  - 进程崩溃持锁：用 robust mutex 或租约/心跳。
  - 数据布局跨编译器/版本要稳定（固定宽度整型、对齐）。
  - 清理 `/dev/shm` 残留（`shm_unlink`）。

## Reference

  - [lmbench](https://lmbench.sourceforge.net/)
  - [Linux IPC Performance (various
    benchmarks)](https://github.com/goldsborough/ipc-bench)
