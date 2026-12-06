-----

| Title     | Linux Perf NVMe                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:27:43Z`                               |
| Updated @ | `2026-12-06T03:27:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/656) |

-----

# NVMe 调优

NVMe SSD 通过多队列（每核一对 SQ/CQ）提供百万级 IOPS
和微秒级延迟。调优目标：**让软件栈不成为瓶颈**，并保证稳定的尾延迟。驱动与块层见
[NVMe](0396_Linux_Kernel_NVMe.md)、[块层与 I/O
调度](0395_Linux_Kernel_BlockLayer.md)。

## 检查

``` bash
sudo nvme list ; sudo nvme smart-log /dev/nvme0     # 温度、磨损 percentage_used、媒体错误
sudo nvme id-ctrl /dev/nvme0 | grep -E 'mn|fr|sqes|cqes'
lspci -vv -s <BDF> | grep -E 'LnkCap|LnkSta'        # PCIe 速率与宽度：应为 x4 Gen3/4
cat /sys/block/nvme0n1/queue/{scheduler,nr_requests,rotational,max_sectors_kb}
ls /sys/block/nvme0n1/mq/ | wc -l                   # 硬件队列数
```

## 调优项

| 项目       | 建议                                                                                  |
| -------- | ----------------------------------------------------------------------------------- |
| 调度器      | `none`（NVMe 自带并行调度），见 I/O 调度器选择                                                     |
| 队列深度     | 应用/fio 使用 `iodepth=32–128`，`numjobs` 匹配核数                                           |
| 直接 IO    | 数据库用 `O_DIRECT` 绕过页缓存；或使用 io\_uring 性能                                              |
| 中断/轮询    | 高 IOPS 用 `io_poll`：`echo 1 > /sys/block/nvme0n1/queue/io_poll`，`nvme.poll_queues=4` |
| 电源状态     | APST 过深会增加延迟：`nvme_core.default_ps_max_latency_us=0`                                |
| 热降频      | 温度高自动限速，保证散热，监控 `temperature`                                                       |
| 对齐与 TRIM | 1MiB 对齐，`fstrim.timer`，见 [分区对齐与 4K 扇区](0573_FileSystem_Alignment.md)                |
| 文件系统     | XFS/ext4 + `noatime`，见 文件系统挂载选项调优                                                   |
| NUMA     | 应用线程与 NVMe 同一节点，见 [numactl 与 NUMA 调优](0650_Linux_Perf_numactl.md)                   |

## 测试

``` bash
sudo fio --name=randread --filename=/dev/nvme0n1 --direct=1 --rw=randread --bs=4k \
  --iodepth=64 --numjobs=4 --ioengine=io_uring --runtime=30 --time_based --group_reporting
sudo fio --name=lat --filename=/dev/nvme0n1 --direct=1 --rw=randread --bs=4k --iodepth=1 --runtime=30 --time_based   # 延迟
```

注意：**不要在有数据的盘上做写测试**。fio 见
[fio](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)。

## 多队列映射

``` mermaid
flowchart LR
    C0["CPU 0"] --> Q0["SQ CQ 0"]
    C1["CPU 1"] --> Q1["SQ CQ 1"]
    C2["CPU N"] --> QN["SQ CQ N"]
    Q0 --> D["NVMe 控制器 PCIe"]
    Q1 --> D
    QN --> D
```

图中：每个 CPU 核有自己的提交/完成队列，无需共享锁，所以多核并行 IO 线性扩展；队列数受控制器限制（常 8–128）。

## 常见问题

  - **延迟抖动/尾延迟高**：垃圾回收（盘写满、无 OP）、降频、APST；预留 10–20% 空间（OP）。
  - **读写下降**：温度、PCIe 降速（线缆/插槽）、固件。
  - **IOPS 上不去**：队列太浅、单线程、`iostat` 的 `%util` 对 NVMe 无意义（可并行），看
    `aqu-sz`、`await`，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)。

## Reference

  - [Linux NVMe 文档](https://docs.kernel.org/nvme/index.html)
