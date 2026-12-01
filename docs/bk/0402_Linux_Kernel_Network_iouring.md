-----

| Title     | Linux Kernel Network iouring                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:32:00Z`                               |
| Updated @ | `2026-12-01T08:17:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/402) |

-----

# io\_uring

**io\_uring**（Linux 5.1 引入，Jens Axboe）是一种**高性能异步 I/O
接口**：应用和内核通过**两个共享内存环形队列**通信——**提交队列（SQ）**与**完成队列（CQ）**。应用把
I/O 请求放进 SQ，内核处理完把结果放进 CQ；两边都能**批量**操作，甚至**不需要系统调用**（SQPOLL 模式）。它统一了文件
I/O、网络 I/O 的异步接口，是 `epoll` + 线程池 + `libaio` 的现代替代。用户态事件循环见
[epoll](0401_Linux_Kernel_Network_epoll.md)。

## 为什么需要

| 旧方案                   | 问题                                                      |
| --------------------- | ------------------------------------------------------- |
| 阻塞 `read/write`       | 一个调用占一个线程，高并发需要海量线程                                     |
| `epoll`               | 只能**通知就绪**，仍要自己 `read/write`（每个操作一次系统调用）；**不支持普通文件**的异步 |
| `libaio`（`io_submit`） | 仅支持 `O_DIRECT` 的文件 I/O，接口别扭，不支持网络                       |
| 线程池模拟异步               | 线程切换、同步开销                                               |

io\_uring 目标：**任何 I/O 都能异步提交**，**系统调用次数最少**，**零拷贝友好**。

## 环形队列结构

``` mermaid
flowchart LR
    subgraph 用户空间 与 内核 共享内存 mmap
      SQ["提交队列 SQ 环：SQE 提交队列项 应用生产 内核消费"]
      CQ["完成队列 CQ 环：CQE 完成队列项 内核生产 应用消费"]
    end
    A["应用：填写 SQE 更新 SQ tail"] --> SQ
    SQ -->|"io_uring_enter 提交 或 SQPOLL 内核线程轮询"| K["内核：执行 read write accept send recv fsync ..."]
    K --> CQ
    CQ --> B["应用：读取 CQE 更新 CQ head 处理结果"]
```

图中：

  - **SQ/CQ 是应用与内核共享的环形缓冲区**（通过 `mmap` 映射），生产者推进 tail、消费者推进
    head，无需锁，只需**内存屏障**。
  - **SQE**（Submission Queue Entry，64
    字节）描述一个操作：操作码（`IORING_OP_READ`、`_WRITE`、`_ACCEPT`、`_SEND`、`_RECV`、`_OPENAT`、`_FSYNC`、`_POLL_ADD`…）、fd、缓冲区、长度、偏移、`user_data`（回传标识）。
  - **CQE**（Completion Queue Entry，16
    字节）：`user_data`（对应请求）、`res`（结果，类似系统调用返回值，负数为
    -errno）、`flags`。
  - 提交 N 个请求只需**一次** `io_uring_enter`（甚至零次），收割 N
    个完成也无需系统调用（直接读环）——**系统调用从"每个
    I/O 一次"变成"每批一次"**。

## 基本使用（liburing）

``` bash
sudo apt install liburing-dev
```

``` c
#include <liburing.h>
struct io_uring ring;
io_uring_queue_init(256, &ring, 0);                     // 创建，SQ/CQ 深度 256

struct io_uring_sqe *sqe = io_uring_get_sqe(&ring);     // 取一个空闲 SQE
io_uring_prep_read(sqe, fd, buf, 4096, 0);              // 填写：读 fd，4096 字节，偏移 0
io_uring_sqe_set_data(sqe, (void *)1);                  // user_data

io_uring_submit(&ring);                                 // 一次 io_uring_enter 提交所有已填写的 SQE

struct io_uring_cqe *cqe;
io_uring_wait_cqe(&ring, &cqe);                         // 等待完成
int n = cqe->res;                                       // 读到的字节数或 -errno
io_uring_cqe_seen(&ring, cqe);                          // 标记已消费
io_uring_queue_exit(&ring);
```

底层三个系统调用：

| 系统调用                                                      | 作用                                   |
| --------------------------------------------------------- | ------------------------------------ |
| `io_uring_setup(entries, &params)`                        | 创建实例，返回 fd；通过 `mmap` 映射 SQ、CQ、SQE 数组 |
| `io_uring_enter(fd, to_submit, min_complete, flags, ...)` | 提交 SQE 并/或等待 CQE；可同时完成两件事            |
| `io_uring_register(fd, opcode, ...)`                      | 注册固定文件/缓冲区、事件 fd、环形缓冲区等              |

## 关键特性

| 特性                                                | 说明                                                                                                                          |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **批量提交/收割**                                       | 一次系统调用处理多个请求                                                                                                                |
| **SQPOLL**                                        | 创建内核线程**持续轮询 SQ**，应用填写 SQE 后无需 `io_uring_enter`——**提交零系统调用**；代价是占用一个 CPU（空闲一段时间后休眠，需唤醒标志）                                   |
| **IOPOLL**                                        | 对 NVMe 等设备使用**轮询完成**（不依赖中断），极低延迟，要求 `O_DIRECT`，见 [NVMe](0396_Linux_Kernel_NVMe.md)                                          |
| **固定文件/缓冲区**（`register_files`/`register_buffers`） | 预先注册 fd 与缓冲区，省去每次的 fd 查找、页引用与映射开销                                                                                           |
| **链接请求**（`IOSQE_IO_LINK`）                         | 请求依次执行（A 完成才执行 B），任一失败则后续取消；如 `read → write → close`                                                                        |
| **多发（multishot）**                                 | 一个 SQE 产生**多个 CQE**（如 `accept`/`recv`/`poll` 持续触发），进一步减少提交                                                                  |
| **提供缓冲区（provided buffers）**                       | 内核从预注册的缓冲池挑一块给 `recv`，应用不必为每个连接预分配缓冲                                                                                        |
| **零拷贝发送**（`IORING_OP_SEND_ZC`）                    | 6.0+，网络发送零拷贝，见 [sk\_buff](0398_Linux_Kernel_Network_SKB.md)                                                                 |
| **覆盖范围**                                          | 文件读写、`openat/close/statx`、`fsync`、`accept/connect/send/recv`、`poll`、`timeout`、`splice`、`fallocate`、`unlink`、`futex` 等操作持续增加 |
| 工作线程                                              | 无法非阻塞完成的操作（普通文件缓冲 I/O）由内核的 **io-wq** 线程池异步执行                                                                                |

## 对比 epoll

``` mermaid
flowchart TD
    subgraph epoll 模型 就绪通知
      A1["epoll_wait：告诉你 fd 可读"] --> A2["你调用 read 读数据 系统调用"] --> A3["处理 再 write 系统调用"]
    end
    subgraph io_uring 模型 完成通知
      B1["提交 recv 请求 到 SQ"] --> B2["内核完成 数据已在缓冲区"] --> B3["CQ 收到完成 直接处理 并提交 send 请求"]
    end
```

图中：

  - **epoll 是"就绪"模型**：告诉你"现在可以读"，你再发起读（每个操作多一次系统调用），且对普通磁盘文件无效。
  - **io\_uring
    是"完成"模型（proactor）**：直接提交操作，完成后拿结果；操作可以批量、链接、轮询，网络与文件**统一接口**。
  - 在极高 IOPS/连接数下，io\_uring 通常用更少的 CPU 取得更高吞吐；但对中低负载，epoll 的简单性与成熟度仍然合适。

| 对比           | epoll                           | io\_uring                        |
| ------------ | ------------------------------- | -------------------------------- |
| 模型           | 就绪通知（reactor）                   | 完成通知（proactor）                   |
| 普通文件异步       | 不支持                             | 支持                               |
| 每个 I/O 的系统调用 | 1 次（read/write）+ 摊销 epoll\_wait | **摊销到每批**，SQPOLL 下 0             |
| 编程复杂度        | 中等                              | 较高（但有 liburing）                  |
| 内核版本         | 2.6 起                           | 5.1 起，功能随版本增加（需较新内核，如 5.10+、6.x） |
| 成熟与安全记录      | 非常成熟                            | 较新，历史上有较多安全漏洞                    |

## 性能调优要点

``` bash
# 观察
strace -f -e trace=io_uring_enter,io_uring_setup -p <pid> -c         # 见 strace 文章
sudo cat /proc/<pid>/fdinfo/<ring_fd>                                # SqHead SqTail CqHead CqTail SqMask 等
sudo bpftrace -e 'tracepoint:io_uring:io_uring_submit_req { @[args->opcode] = count(); }'     # 按操作统计，见 eBPF 与 bpftrace
ps -eo pid,comm | grep -E 'iou-sqp|iou-wrk'                          # SQPOLL 线程 iou-sqp-*、io-wq 工作线程 iou-wrk-*
fio --ioengine=io_uring --iodepth=128 --direct=1 --rw=randread --bs=4k --filename=/dev/nvme0n1 ...    # 见 fio 文章
```

| 调优                  | 说明                                                             |
| ------------------- | -------------------------------------------------------------- |
| 队列深度                | SQ 深度决定可并行在途请求数；与设备队列深度匹配                                      |
| 批量大小                | 积攒多个 SQE 再 `submit`，摊销开销                                       |
| 固定文件/缓冲区            | 高 IOPS 必用                                                      |
| SQPOLL + 绑核         | 把轮询线程绑到专用核（`IORING_SETUP_SQ_AFF`），避免上下文切换；占用 CPU，适合极致低延迟       |
| `O_DIRECT` + IOPOLL | NVMe 场景最低延迟                                                    |
| 避免阻塞型 op 进入 io-wq   | 缓冲文件 I/O 走 io-wq 线程，线程数受 `IORING_REGISTER_IOWQ_MAX_WORKERS` 控制 |
| 事件通知                | `IORING_REGISTER_EVENTFD` 把完成事件通知给 epoll 事件循环，实现混合模型           |

## 安全注意

io\_uring 暴露了很大的内核攻击面，历史上出现过较多提权漏洞，因此：

  - **Docker/containerd 的默认 seccomp profile** 在较新版本中**不允许** `io_uring_*`
    系统调用，见 [seccomp](0366_Linux_Kernel_seccomp.md)；Chrome
    OS、Android、部分云厂商默认禁用。
  - 内核 6.6+ 提供 sysctl：`kernel.io_uring_disabled`（0 全部允许，1 仅特权/指定组，2
    完全禁用）、`kernel.io_uring_group`，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)、[系统加固](0290_Security_Hardening.md)。
  - 在不信任的多租户环境或沙箱中，应评估是否禁用；部署前确认内核已打补丁。

<!-- end list -->

``` bash
sysctl kernel.io_uring_disabled 2>/dev/null
```

## 常见问题

1.  **`io_uring_setup: Operation not permitted`/`ENOSYS`**：被 sysctl
    禁用、seccomp 拦截、内核过旧。
2.  **某些操作返回 `-EINVAL`**：内核版本不支持该 opcode/flag，用
    `io_uring_register_probe` 探测。
3.  **SQPOLL 占满一个 CPU**：设计如此，设置 `sq_thread_idle` 让其空闲时休眠。
4.  **请求"丢失"**：忘记 `submit`；或 CQ 溢出（CQ 默认为 SQ 的 2 倍，处理不及时会溢出，检查
    `IORING_FEAT_NODROP`/`cq_overflow`）。
5.  **进程内存锁限制**：旧内核要求 `RLIMIT_MEMLOCK` 足够（注册缓冲区、环），见
    [ulimit](0041_Tools_OS_ulimit.md)；新内核用 cgroup 记账。
6.  **普通文件缓冲 I/O 没更快**：走 io-wq 线程池，本质仍是线程同步执行；收益主要在 `O_DIRECT`、网络与批量场景。
7.  **能完全取代 epoll 吗**：技术上可以，但生态与稳定性上 epoll 仍是默认；新项目高性能存储/网络服务可优先评估。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [epoll](0401_Linux_Kernel_Network_epoll.md)
  - [NVMe](0396_Linux_Kernel_NVMe.md)
  - [系统调用路径](0364_Linux_Kernel_Syscall.md)
  - [fio](0327_Tools_Benchmark_fio.md)
