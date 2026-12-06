-----

| Title     | Linux Perf IOScheduler                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:27:59Z`                               |
| Updated @ | `2026-12-06T03:27:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/657) |

-----

# I/O 调度器选择

块层 I/O 调度器决定请求的**合并与派发顺序**。选对调度器可以改善延迟与吞吐，也可能毫无差别。现代内核使用 **blk-mq
多队列**调度器：`none`、`mq-deadline`、`kyber`、`bfq`。

## 查看与设置

``` bash
cat /sys/block/sda/queue/scheduler          # [mq-deadline] kyber bfq none
echo bfq | sudo tee /sys/block/sda/queue/scheduler
cat /sys/block/sda/queue/rotational         # 1 机械盘，0 SSD
# 永久：udev 规则
# /etc/udev/rules.d/60-ioschedulers.rules
# ACTION=="add|change", KERNEL=="sd[a-z]", ATTR{queue/rotational}=="1", ATTR{queue/scheduler}="bfq"
# ACTION=="add|change", KERNEL=="nvme[0-9]n[0-9]", ATTR{queue/scheduler}="none"
```

## 调度器对比

| 调度器           | 特点                | 适用                            |
| ------------- | ----------------- | ----------------------------- |
| `none`        | 不排序，仅 FIFO（+合并）   | **NVMe/高速 SSD、虚拟化客户机**（宿主已调度） |
| `mq-deadline` | 每个请求设截止时间，读优先，防饥饿 | 机械盘、SATA SSD、数据库              |
| `bfq`         | 按进程公平分配带宽，低延迟交互   | **桌面**、机械盘多用户                 |
| `kyber`       | 针对快速设备的延迟目标       | 高速 SSD，需要延迟控制                 |

旧内核（单队列）有 `cfq`、`noop`、`deadline`，对应关系大致：`noop → none`，`deadline →
mq-deadline`，`cfq → bfq`。

## 选择流程

``` mermaid
flowchart TD
    A["块设备类型"] --> B{"NVMe 或 虚拟磁盘"}
    B -->|是| C["none"]
    B -->|否| D{"机械盘"}
    D -->|桌面 交互| E["bfq"]
    D -->|服务器 数据库| F["mq-deadline"]
    D -->|SATA SSD| F
```

图中：设备越快，调度器价值越低（排序开销大于收益）；机械盘因为寻道昂贵，排序与合并有明显收益。

## 参数调整

``` bash
cat /sys/block/sda/queue/iosched/{read_expire,write_expire,fifo_batch,front_merges}   # mq-deadline
echo 100 | sudo tee /sys/block/sda/queue/iosched/read_expire                           # 读请求截止时间 ms
cat /sys/block/sda/queue/{nr_requests,read_ahead_kb}
echo 4096 | sudo tee /sys/block/sda/queue/read_ahead_kb      # 顺序读场景增大预读
```

`bfq` 与 cgroup 配合可实现 IO 权重隔离（`io.bfq.weight`）；cgroup v2 的
`io.max`、`io.weight` 见 [cgroup
v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 验证方法

``` bash
fio --name=t --filename=/dev/sdb --rw=randread --bs=4k --iodepth=16 --direct=1 --runtime=20 --time_based
iostat -xz 1       # await、aqu-sz、%util，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)
sudo biolatency ; sudo blktrace -d /dev/sdb -o - | blkparse -i -     # 见 [blktrace](0325_Tools_Perf_blktrace.md)
```

**对比 p99 延迟，而不仅是吞吐。** 硬件 RAID 卡/SAN 后面的"磁盘"通常选 `none` 或
`mq-deadline`，由控制器自己调度。

## Reference

  - [内核文档 blk-mq 调度器](https://docs.kernel.org/block/index.html)
