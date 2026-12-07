-----

| Title     | Linux Driver BlockDev                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:35Z`                               |
| Updated @ | `2026-12-07T03:44:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/884) |

-----

# 块设备驱动

**块设备**以固定大小的**块/扇区**随机读写，通过**页缓存与块层**被文件系统使用（磁盘、SSD、U 盘、RAM
盘、虚拟磁盘）。现代块设备驱动基于
**blk-mq（多队列）**：驱动提供**请求处理回调**，块层负责队列、合并、调度。见
[块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)、[blk-mq
多队列块层](0746_Linux_Kernel_BlkMq.md)。

## 最小 blk-mq 驱动

``` c
#include <linux/blk-mq.h>
#include <linux/blkdev.h>
static struct gendisk *disk; static struct blk_mq_tag_set tag_set; static char *ramdisk; static sector_t nsectors = 8192;   // 4MB RAM 盘

static blk_status_t my_queue_rq(struct blk_mq_hw_ctx *hctx, const struct blk_mq_queue_data *bd) {
    struct request *rq = bd->rq; struct req_iterator iter; struct bio_vec bvec;
    blk_mq_start_request(rq);
    loff_t pos = blk_rq_pos(rq) * SECTOR_SIZE;
    rq_for_each_segment(bvec, rq, iter) {                         // 遍历请求的各段（物理连续合并）
        void *buf = kmap_local_page(bvec.bv_page) + bvec.bv_offset;
        if (rq_data_dir(rq) == WRITE) memcpy(ramdisk + pos, buf, bvec.bv_len);
        else                          memcpy(buf, ramdisk + pos, bvec.bv_len);
        kunmap_local(buf); pos += bvec.bv_len;
    }
    blk_mq_end_request(rq, BLK_STS_OK);                           // 完成（真实设备在中断里调用）
    return BLK_STS_OK;
}
static const struct blk_mq_ops my_mq_ops = { .queue_rq = my_queue_rq };
static const struct block_device_operations my_fops = { .owner = THIS_MODULE /*, .ioctl, .getgeo, .open, .release */ };

static int __init my_init(void) {
    int ret = register_blkdev(0, "myblk"); if (ret < 0) return ret; major = ret;         // 动态主设备号（可选）
    ramdisk = vzalloc(nsectors * SECTOR_SIZE);
    memset(&tag_set, 0, sizeof tag_set);
    tag_set.ops = &my_mq_ops; tag_set.nr_hw_queues = 1; tag_set.queue_depth = 128; tag_set.numa_node = NUMA_NO_NODE; tag_set.flags = BLK_MQ_F_SHOULD_MERGE;
    blk_mq_alloc_tag_set(&tag_set);
    disk = blk_mq_alloc_disk(&tag_set, NULL);                     // 6.x API：同时创建 request_queue
    disk->major = major; disk->first_minor = 0; disk->minors = 1; disk->fops = &my_fops; snprintf(disk->disk_name, 32, "myblk0");
    set_capacity(disk, nsectors);
    blk_queue_logical_block_size(disk->queue, 512);               // 6.9+ 用 queue_limits
    return add_disk(disk);                                        // 出现 /dev/myblk0
}
static void __exit my_exit(void) { del_gendisk(disk); put_disk(disk); blk_mq_free_tag_set(&tag_set); unregister_blkdev(major, "myblk"); vfree(ramdisk); }
```

``` bash
make && sudo insmod myblk.ko ; lsblk /dev/myblk0 ; sudo mkfs.ext4 /dev/myblk0 ; sudo mount /dev/myblk0 /mnt ; dd if=/dev/zero of=/mnt/x bs=1M count=2
cat /sys/block/myblk0/queue/{logical_block_size,max_sectors_kb,nr_requests,rotational,scheduler}
```

## 数据流

``` mermaid
flowchart TD
    A["文件系统 提交 bio submit_bio 描述 起始扇区 一组 page 段 读写"] --> B["blk-mq 合并 bio 到 request 获取 tag 派发到 hctx"]
    B --> C["驱动 queue_rq 把 request 转成 硬件命令 通过 DMA 提交到 设备队列"]
    C --> D["硬件 完成 中断 驱动 blk_mq_complete_request"]
    D --> E["blk_mq_end_request 通知 文件系统 IO 完成 唤醒等待者"]
```

图中：驱动**不直接处理 bio**，而处理合并后的 **request**；设备**异步**完成，驱动在中断里完成请求。

## 关键概念

| 概念                               | 说明                                                                                                                                        |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `gendisk`                        | 磁盘对象（容量、分区、`fops`、`queue`）                                                                                                                |
| `request_queue` / `queue_limits` | 队列与硬件约束：`logical/physical_block_size`、`max_sectors`、`max_segments`、`io_opt`、`discard`、`write_cache`                                       |
| `blk_mq_tag_set`                 | 硬件队列数、队列深度、`queue_rq`、`complete`、`init_request`（每请求私有数据 `cmd_size`）                                                                       |
| **tag**                          | 在途请求编号，驱动用作硬件命令槽索引                                                                                                                        |
| `bio` / `bio_vec`                | 块层 IO 描述；多个 `bio` 合并成 `request`                                                                                                           |
| 扫描 DMA                           | `blk_rq_map_sg()` 生成 scatter-gather 列表，再 `dma_map_sg`，见 [DMA](0442_Driver_Hardware_DMA.md)                                                |
| 特性声明                             | `BLK_FEAT_WRITE_CACHE`、`BLK_FEAT_FUA`（强制单元访问，保证持久，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)）、`BLK_FEAT_ROTATIONAL`、discard/write\_zeroes |
| 错误与超时                            | `.timeout`（`blk_mq_ops`）处理超时，`blk_status_t`（`BLK_STS_IOERR/TIMEOUT/RESOURCE`）；`BLK_STS_RESOURCE` 让块层稍后重试                                  |
| 分区/ioctl                         | `disk->minors`、`bdev_ioctl`、`getgeo`                                                                                                      |
| 同步原语                             | 请求完成通知，等待见 [completion 与 wait queue](0765_Linux_Kernel_Completion.md)                                                                     |

## 真实驱动的差异

| 驱动                       | 要点                                                                                                                                                                  |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `virtio_blk`             | 描述符环，`queue_rq` 放入 virtqueue，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md)                                                                                             |
| `loop`、`nbd`、`ublk`      | 虚拟块设备：文件/网络/用户态后端，**`ublk`（io\_uring）** 用户态实现块设备                                                                                                                    |
| `null_blk`               | 测试用，**内核内置、极快**，测块层上限：`modprobe null_blk queue_mode=2 irqmode=0`                                                                                                    |
| `zram`、`brd`             | 内存块设备，见 [zswap 与 swappiness 调优](0653_Linux_Perf_zswap.md)                                                                                                           |
| NVMe / SCSI / SATA / MMC | 见 [NVMe 驱动](0886_Linux_Driver_NVMeDrv.md)、[SCSI 子系统](0885_Linux_Driver_SCSI.md)、[libata 与 SATA](0887_Linux_Driver_libata.md)、[SD 与 MMC](0833_Linux_Driver_SDMMC.md) |
| device-mapper            | 块设备栈叠，见 [RAID 与 dm 驱动](0889_Linux_Driver_DMRAID.md)                                                                                                                 |

## 调试

``` bash
cat /proc/diskstats ; iostat -xz 1 ; ls /sys/kernel/debug/block/myblk0/ ; sudo blktrace -d /dev/myblk0 -o - | blkparse -i -      # 见 [blktrace](0325_Tools_Perf_blktrace.md)
sudo modprobe null_blk ; fio --name=t --filename=/dev/nullb0 --rw=randread --bs=4k --iodepth=64 --numjobs=4 --direct=1 --runtime=10 --time_based
sudo bpftrace -e 'tracepoint:block:block_rq_issue { @[comm] = count(); }'
echo 'file block/blk-mq.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

常见错误：忘了 `blk_mq_end_request` 导致 IO 挂起（`hung task` 栈里
`wait_for_completion_io`）、`tag_set`
参数（`queue_depth`、`cmd_size`）错误、`del_gendisk` 前未停止
IO（卸载崩溃）、在 `queue_rq` 里睡眠（需 `BLK_MQ_F_BLOCKING`）、对齐与
`logical_block_size` 不匹配。

## Reference

  - [内核文档 block](https://docs.kernel.org/block/index.html)
  - [null\_blk](https://docs.kernel.org/block/null_blk.html)
