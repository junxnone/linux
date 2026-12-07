-----

| Title     | Linux Kernel BlkMq                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:51:06Z`                               |
| Updated @ | `2026-12-07T03:50:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/746) |

-----

# blk-mq 多队列块层

传统块层只有**单个请求队列与一把锁**，面对 NVMe SSD（百万 IOPS、多队列硬件）成为瓶颈。**blk-mq（Multi-Queue
Block layer，3.13 引入）** 提供**每 CPU 软件队列 + 多个硬件派发队列**，消除全局锁，使 IO
性能随核数扩展。块层总览见 [块层与 I/O
调度](0395_Linux_Kernel_BlockLayer.md)。

## 两层队列

``` mermaid
flowchart LR
    A["CPU 0"] --> S0["软件队列 ctx0 per-CPU 无锁"]
    B["CPU 1"] --> S1["软件队列 ctx1"]
    C["CPU N"] --> SN["软件队列 ctxN"]
    S0 --> H0["硬件派发队列 hctx0 对应设备队列"]
    S1 --> H0
    SN --> H1["硬件派发队列 hctx1"]
    H0 --> D["设备驱动 与 硬件队列 NVMe SQ"]
    H1 --> D
```

图中：每个 CPU 有自己的**软件队列（`blk_mq_ctx`）**，提交 IO
不争锁；软件队列映射到**硬件派发队列（`blk_mq_hw_ctx`）**，每个硬件队列对应设备的一个提交队列。映射由
`blk_mq_queue_map` 确定（按 CPU 拓扑与 IRQ 亲和性）。

## 关键对象

| 对象                      | 说明                                      |
| ----------------------- | --------------------------------------- |
| `struct request_queue`  | 块设备请求队列                                 |
| `struct blk_mq_tag_set` | 驱动声明的硬件队列数、队列深度、操作集（`queue_rq` 等）       |
| `struct blk_mq_hw_ctx`  | 硬件队列上下文，含派发链表与 tag 位图                   |
| `struct blk_mq_ctx`     | 每 CPU 软件队列                              |
| **tag**                 | 每个在途请求的编号（0 \~ 队列深度-1），驱动用它索引硬件命令槽，限制并发 |
| `struct request`        | 一个 I/O 请求，由 bio 合并而来                    |
| `queue_rq`              | 驱动回调：把请求提交到硬件                           |

## 提交路径

``` mermaid
flowchart TD
    A["文件系统 提交 bio submit_bio"] --> B["blk_mq_submit_bio 尝试 与 已有请求 合并"]
    B --> C["分配 request 并 获取 tag 无 tag 则睡眠等待"]
    C --> D{"有调度器"}
    D -->|none| E["直接 派发到 hctx 调用 queue_rq"]
    D -->|mq-deadline bfq kyber| F["入调度器队列 择机派发"]
    E --> G["设备完成中断 blk_mq_complete_request 在提交 CPU 或 本队列 CPU 完成"]
    F --> G
```

图中：多数高速设备使用 `none`，请求直接派发；有调度器时先排队排序，见 [I/O
调度器选择](0657_Linux_Perf_IOScheduler.md)。完成时尽量回到**提交的
CPU**（`rq_affinity`），提高缓存命中。

## 观察与调优

``` bash
ls /sys/block/nvme0n1/mq/                          # 硬件队列 0,1,2...
cat /sys/block/nvme0n1/mq/0/cpu_list               # 该硬件队列服务哪些 CPU
cat /sys/block/nvme0n1/mq/0/nr_tags
cat /sys/block/nvme0n1/queue/{nr_requests,rq_affinity,nomerges,io_poll}
sudo ls /sys/kernel/debug/block/nvme0n1/hctx0/     # tags busy dispatch sched_tags 等
cat /sys/block/sda/device/queue_depth              # SCSI 队列深度
lscpu ; lspci -vv | grep -i 'MSI-X'
```

| 参数                          | 说明                                                                                            |
| --------------------------- | --------------------------------------------------------------------------------------------- |
| `nr_requests`               | 软件队列最多排队请求数                                                                                   |
| `rq_affinity=2`             | 强制在提交 CPU 上完成（缓存友好，但可能增加该核负担）                                                                 |
| `nomerges`                  | 关闭请求合并（随机小 IO 的低延迟场景）                                                                         |
| `io_poll` / `io_poll_delay` | 完成端**轮询**而非中断，见 [NVMe 调优](0656_Linux_Perf_NVMe.md)、[io\_uring 性能](0661_Linux_Perf_iouring.md) |
| `nvme.poll_queues=N`        | 预留 N 个轮询队列                                                                                    |

## 与旧框架对比

| 项目     | 单队列（旧）                | blk-mq                           |
| ------ | --------------------- | -------------------------------- |
| 锁      | 全局 `queue_lock`       | per-CPU 软件队列，无全局锁                |
| 硬件队列利用 | 单入口                   | 每硬件队列对应一组 CPU                    |
| 调度器    | cfq / deadline / noop | mq-deadline / bfq / kyber / none |
| 扩展性    | 受限（约几十万 IOPS）         | 近线性（数百万 IOPS）                    |
| 现状     | 5.0 起**移除**           | 唯一框架                             |

## 驱动适配

驱动只需提供 `blk_mq_ops`：

``` c
static blk_status_t my_queue_rq(struct blk_mq_hw_ctx *hctx, const struct blk_mq_queue_data *bd) {
    struct request *rq = bd->rq;
    blk_mq_start_request(rq);
    /* 提交到硬件命令槽 tag = rq->tag */
    return BLK_STS_OK;                       // 完成时驱动调用 blk_mq_end_request(rq, BLK_STS_OK)
}
static const struct blk_mq_ops my_mq_ops = { .queue_rq = my_queue_rq };
```

见
[NVMe](0396_Linux_Kernel_NVMe.md)、[块设备驱动](0884_Linux_Driver_BlockDev.md)。

## 调试

``` bash
sudo blktrace -d /dev/nvme0n1 -o - | blkparse -i -            # 见 [blktrace](0325_Tools_Perf_blktrace.md)
sudo biolatency 5 1 ; sudo biosnoop                            # eBPF 延迟
iostat -xz 1 ; cat /proc/diskstats
```

## Reference

  - [内核文档 blk-mq](https://docs.kernel.org/block/blk-mq.html)
  - [Linux Block IO: Introducing Multi-queue SSD Access
    (Bjørling 2013)](https://kernel.dk/blk-mq.pdf)
