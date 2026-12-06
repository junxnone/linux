-----

| Title     | Linux Driver DMRAID                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:45:12Z`                               |
| Updated @ | `2026-12-06T04:45:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/889) |

-----

# RAID 与 dm 驱动

Linux 的**软件
RAID（md）**与**设备映射器（device-mapper，dm）**是两套**块设备栈叠框架**：在物理块设备之上**虚拟出新的块设备**，实现
RAID、LVM、加密、快照、精简配置、多路径、校验等。用户级使用见 [RAID 与
mdadm](0262_FileSystem_RAID.md)、[LVM](0131_Linux_LVM.md)、[LUKS](0264_FileSystem_LUKS.md)；本文看**内核驱动结构**。

## 总览

``` mermaid
flowchart TD
    A["文件系统 ext4 xfs"] --> B["虚拟块设备 /dev/md0 /dev/mapper/vg-lv /dev/dm-N"]
    B --> C["md 驱动 RAID0 1 4 5 6 10 bitmap 重建 或 dm 目标 target linear striped crypt snapshot thin verity multipath raid mirror"]
    C --> D["下层 块设备 sda sdb nvme0n1 或 另一个 dm 设备 可叠加"]
```

图中：二者都实现 `make_request`/`map` 回调，把上层 **bio** 重映射到下层设备；**可以层层叠加**（如 LUKS
→ LVM → RAID → 磁盘）。

## device-mapper（dm）

**dm core**（`drivers/md/dm.c`）提供框架；**target** 是具体映射策略：

| target                                                         | 作用                                                                         |
| -------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `linear`                                                       | 线性映射（LVM 的基础）                                                              |
| `striped`                                                      | 条带化（RAID0 式）                                                               |
| `mirror`、`raid`（`dm-raid`，复用 md 的 RAID 实现）                     | 镜像、RAID1/4/5/6/10                                                          |
| `crypt`                                                        | 块加密（LUKS 的内核部分，`aes-xts-plain64`），见 [LUKS](0264_FileSystem_LUKS.md)        |
| `snapshot`、`thin-pool`/`thin`（精简配置）、`cache`、`writecache`、`era` | 快照、精简配置、SSD 缓存                                                             |
| `verity`、`integrity`                                           | 只读完整性校验（见 [dm-verity 与 fscrypt](0747_Linux_Kernel_VerityFscrypt.md)）、数据完整性 |
| `multipath`                                                    | **多路径**（SAN），见 [SCSI 子系统](0885_Linux_Driver_SCSI.md)                       |
| `flakey`、`delay`、`error`、`zero`                                | 测试/故障注入，见 [故障注入 fault injection](0860_Linux_Debug_FaultInject.md)          |
| `zoned`、`ebs`、`log-writes`                                     | 其他                                                                         |

``` bash
sudo dmsetup ls --tree ; sudo dmsetup table ; sudo dmsetup status ; sudo dmsetup info /dev/dm-0
sudo dmsetup create demo --table "0 $(blockdev --getsz /dev/sdb1) linear /dev/sdb1 0"      # 手工创建线性映射
sudo dmsetup create flaky --table "0 2097152 flakey /dev/sdb1 0 5 5"
sudo dmsetup remove demo
ls -l /dev/mapper/ ; ls /sys/block/dm-*/dm/{name,uuid,suspended}
```

**table 格式**：`start length target args...`（单位：512B 扇区），每行一段。

## md（软件 RAID）

``` bash
cat /proc/mdstat ; sudo mdadm --detail /dev/md0 ; ls /sys/block/md0/md/
sudo mdadm --create /dev/md0 --level=5 --raid-devices=4 /dev/sd[b-e] --bitmap=internal           # 创建 RAID5（带位图加速重建）
sudo mdadm --manage /dev/md0 --fail /dev/sdc --remove /dev/sdc ; sudo mdadm --manage /dev/md0 --add /dev/sdf
echo check | sudo tee /sys/block/md0/md/sync_action ; cat /sys/block/md0/md/mismatch_cnt          # 一致性巡检
echo 200000 | sudo tee /sys/block/md0/md/sync_speed_max ; sudo sysctl dev.raid.speed_limit_min
```

| 级别     | 容量  | 容错  | 特点                              |
| ------ | --- | --- | ------------------------------- |
| RAID0  | N   | 0   | 条带，性能                           |
| RAID1  | 1   | N-1 | 镜像，读可并行                         |
| RAID5  | N-1 | 1   | 分布式校验，**写惩罚（读-改-写）、write hole** |
| RAID6  | N-2 | 2   | 双校验                             |
| RAID10 | N/2 | ≥1  | 条带 + 镜像                         |

内核对象：`struct
mddev`（阵列）、`md_personality`（`raid5_make_request`、`raid1_make_request`）、`md_rdev`（成员盘）、条带缓存
`stripe_head`；**重建/重同步**由 `md_thread`（`mdX_resync`）执行，速度受 `sync_speed_*`
限制；\*\*bitmap（意向日志）\*\*使掉电后只同步脏区；**write journal（`--write-journal`）** 解决
RAID5/6 **write hole**。

## 扩展框架：dm 与 md 的关系

| 项目   | md                                                                          | dm                                                     |
| ---- | --------------------------------------------------------------------------- | ------------------------------------------------------ |
| 设计   | 专注 RAID，自己的元数据（superblock）                                                  | 通用映射框架，**无元数据**（元数据由用户态 LVM2/cryptsetup 管理）            |
| 设备   | `/dev/mdX`                                                                  | `/dev/dm-X`（`/dev/mapper/name` 符号链接）                   |
| 用户工具 | `mdadm`                                                                     | `dmsetup`、`lvm`、`cryptsetup`、`multipath`、`veritysetup` |
| 关系   | **`dm-raid`** target 复用 md 的 RAID 引擎，让 LVM 使用 RAID（`lvcreate --type raid5`） |                                                        |

## 内核驱动结构（dm target 示例）

``` c
static int my_ctr(struct dm_target *ti, unsigned argc, char **argv) {          // 构造：解析 table 参数，如下层设备
    return dm_get_device(ti, argv[0], dm_table_get_mode(ti->table), &ctx->dev);
}
static void my_dtr(struct dm_target *ti) { dm_put_device(ti, ctx->dev); }
static int my_map(struct dm_target *ti, struct bio *bio) {                       // 核心：重映射 bio
    bio_set_dev(bio, ctx->dev->bdev);
    bio->bi_iter.bi_sector = ctx->start + dm_target_offset(ti, bio->bi_iter.bi_sector);
    return DM_MAPIO_REMAPPED;                                                     // 交还块层继续向下提交
}
static struct target_type my_target = { .name = "my", .version = {1,0,0}, .module = THIS_MODULE, .ctr = my_ctr, .dtr = my_dtr, .map = my_map,
                                         .status = my_status, .iterate_devices = my_iterate };
dm_register_target(&my_target);
```

`map` 返回：`DM_MAPIO_REMAPPED`（重映射继续）、`DM_MAPIO_SUBMITTED`（target 自己已处理，如
crypt 异步加解密）、`DM_MAPIO_REQUEUE`、`DM_MAPIO_KILL`。块层背景见 [块层与 I/O
调度](0395_Linux_Kernel_BlockLayer.md)、[块设备驱动](0884_Linux_Driver_BlockDev.md)。

## 排障要点

``` bash
dmesg | grep -iE 'md[0-9]|raid|dm-|device-mapper|device mapper'
sudo mdadm --examine /dev/sdb1 ; sudo mdadm --detail --scan ; cat /proc/mdstat      # 降级 [UU_] 表示一块盘缺失
sudo lvs -a -o+devices ; sudo pvs ; sudo vgs
sudo iostat -xz 1                                                                      # 注意：dm/md 设备与底层盘各一行
```

| 现象                 | 原因                                                                                                                |
| ------------------ | ----------------------------------------------------------------------------------------------------------------- |
| RAID 降级 `[U_]`     | 盘故障/掉线，替换后 `mdadm --add`，重建期间性能下降且第二块故障风险（RAID5 慎用大盘，倾向 RAID6/10）                                                 |
| 重建很慢               | `sync_speed_max` 限制、业务争用 IO，见 [磁盘 IO 打满案例](0694_Linux_Perf_CaseDiskIO.md)                                         |
| `mismatch_cnt` 非 0 | 巡检发现不一致（硬件/掉电/软件），`repair`                                                                                        |
| 写性能差（RAID5）        | 小写的 read-modify-write，调 `stripe_cache_size`，使用 journal/BBU，对齐 chunk，见 [分区对齐与 4K 扇区](0573_FileSystem_Alignment.md) |
| `dm-crypt` 性能      | 硬件 AES、`no_read_workqueue no_write_workqueue`（`--perf-no_read_workqueue`）降低延迟                                     |
| 多层叠加后 IO 路径长       | 每层有开销；监控队列深度与延迟，见 [blk-mq 多队列块层](0746_Linux_Kernel_BlkMq.md)                                                      |
| 设备名变化              | 使用 UUID/`/dev/disk/by-id`，见 [mount 与 fstab](0260_Tools_OS_mount.md)                                               |

RAID **不是备份**，见 [3-2-1 备份策略](0609_Linux_Backup_321Rule.md)；硬件 RAID
卡（MegaRAID 等）使用 SCSI HBA 驱动，见 [SCSI 子系统](0885_Linux_Driver_SCSI.md)。

## Reference

  - [内核文档
    device-mapper](https://docs.kernel.org/admin-guide/device-mapper/index.html)
  - [md 文档](https://docs.kernel.org/admin-guide/md.html)
