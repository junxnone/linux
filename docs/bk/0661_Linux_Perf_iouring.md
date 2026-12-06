-----

| Title     | Linux Perf iouring                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:27Z`                               |
| Updated @ | `2026-12-06T03:28:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/661) |

-----

# io\_uring 性能

[io\_uring](0402_Linux_Kernel_Network_iouring.md) 通过共享环形队列、批量提交和免系统调用，降低
I/O 的 CPU 开销。使用得当可以让单核达到数百万 IOPS；用错则看不到收益。

## 性能来源

| 机制       | 收益                                          |
| -------- | ------------------------------------------- |
| 批量提交     | 一次 `io_uring_enter` 提交多个请求，摊薄系统调用开销         |
| SQPOLL   | 内核线程轮询 SQ，**零系统调用**提交（占用一个 CPU）             |
| IOPOLL   | 完成端轮询（需 `O_DIRECT` + 设备支持），省中断              |
| 固定缓冲区/文件 | `IORING_REGISTER_BUFFERS/FILES`，避免每次映射/引用计数 |
| 链接与多发    | `IOSQE_IO_LINK`、multishot accept/recv，减少往返  |
| 零拷贝发送    | `IORING_OP_SEND_ZC`                         |

## fio 对比引擎

``` bash
fio --name=a --ioengine=libaio  --iodepth=64 --direct=1 --rw=randread --bs=4k --filename=/dev/nvme0n1 --runtime=20 --time_based
fio --name=b --ioengine=io_uring --iodepth=64 --direct=1 --rw=randread --bs=4k --filename=/dev/nvme0n1 --runtime=20 --time_based
fio --name=c --ioengine=io_uring --iodepth=128 --direct=1 --registerfiles --fixedbufs --hipri --sqthread_poll=1 --rw=randread --bs=4k --filename=/dev/nvme0n1 --runtime=20 --time_based
```

典型结果：`libaio` 每核约 300–500K IOPS，`io_uring` 约 700K–1M，开启 SQPOLL/IOPOLL
后更高（NVMe 本身是上限）。具体数值取决于 CPU 与盘。

## 调优要点

``` mermaid
flowchart TD
    A["瓶颈在哪"] --> B{"CPU 被系统调用占满"}
    B -->|是| C["批量提交 SQPOLL 固定缓冲区"]
    B -->|否| D{"设备队列太浅"}
    D -->|是| E["增大 iodepth 与环大小"]
    D -->|否| F{"中断开销大"}
    F -->|是| G["IOPOLL 与 io_poll 队列 见 NVMe 调优"]
```

图中：先定位是 CPU、队列深度还是中断开销，再选对应机制，不要一股脑全开。

| 建议         | 说明                                                                  |
| ---------- | ------------------------------------------------------------------- |
| 队列深度足够     | `iodepth` ≥ 32，否则无并行                                                |
| 批量化        | 积攒一批 SQE 再 `submit`                                                 |
| 每线程一个 ring | 避免共享锁；`IORING_SETUP_SINGLE_ISSUER` + `DEFER_TASKRUN`                |
| 绑核         | SQPOLL 线程与应用线程分核，见 [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md) |
| NUMA       | ring 与设备同节点                                                         |
| 避免阻塞       | 缓冲 IO 的 read 可能走 io-wq 线程池；`O_DIRECT` 才是真异步                         |

## 观察

``` bash
sudo perf trace -s -p <PID>                       # 系统调用统计，io_uring_enter 次数应很少
sudo bpftrace -e 'tracepoint:io_uring:io_uring_submit_req { @[comm] = count(); }'
cat /proc/<PID>/fdinfo/<ring_fd>                  # SqHead SqTail CqHead CqTail
top -H -p <PID>                                   # 是否有 iou-sqp / iou-wrk 线程
```

## 注意与权衡

  - **SQPOLL 常驻占一个 CPU**，空闲时耗电；设置 `sq_thread_idle` 让其休眠。
  - 安全：io\_uring 攻击面较大，部分发行版/容器默认禁用（`kernel.io_uring_disabled`
    sysctl，6.6+），见 [seccomp](0366_Linux_Kernel_seccomp.md)。
  - 网络场景对比
    [epoll](0401_Linux_Kernel_Network_epoll.md)：高并发短连接收益有限，大吞吐/批量场景更明显。
  - 版本差异大，新特性需要较新内核，生产前要在目标内核上压测。

## Reference

  - [Efficient IO with io\_uring](https://kernel.dk/io_uring.pdf)
  - [liburing](https://github.com/axboe/liburing)
