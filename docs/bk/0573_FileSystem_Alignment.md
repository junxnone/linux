-----

| Title     | FileSystem Alignment                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:52Z`                               |
| Updated @ | `2026-12-07T03:38:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/573) |

-----

# 分区对齐与 4K 扇区

现代硬盘物理扇区是 **4096 字节（Advanced Format）**，SSD 的擦除块更大（数百 KB 到数
MB）。如果分区起始位置没有对齐，一次逻辑写入会跨越两个物理单元，造成**读-改-写**，性能显著下降（可降低
30%–50%）。

## 概念

| 概念       | 说明                                         |
| -------- | ------------------------------------------ |
| 逻辑扇区     | 系统看到的扇区大小：512 或 4096                       |
| 物理扇区     | 磁盘实际读写单位：4096（512e 磁盘逻辑 512 / 物理 4096）     |
| 对齐       | 分区起始 LBA × 逻辑扇区大小 是物理块大小的整数倍               |
| 1 MiB 对齐 | 起点 2048 扇区（512B 时），同时满足 4K、SSD 条带与 RAID 条带 |

## 检查

``` bash
lsblk -o NAME,PHY-SEC,LOG-SEC,MIN-IO,OPT-IO,ROTA
cat /sys/block/sda/queue/physical_block_size /sys/block/sda/queue/logical_block_size
sudo parted /dev/sda align-check optimal 1       # 输出 1 aligned
sudo fdisk -l /dev/sda                           # 看 Start 是否是 2048 的倍数
```

``` text
Device     Start       End   Sectors  Size Type
/dev/sda1   2048   1050623   1048576  512M EFI System       ← 2048*512 = 1MiB，已对齐
```

## 对齐的创建方式

``` bash
sudo parted -a optimal /dev/sdb mklabel gpt
sudo parted -a optimal /dev/sdb mkpart primary ext4 1MiB 100%
sudo parted /dev/sdb align-check optimal 1
```

使用 `fdisk`、`gdisk`、`cfdisk` 新版本默认从 2048 扇区开始（1 MiB）。老版本（以柱面对齐的 MBR，从 63
扇区开始）常见错位。

## 影响

``` mermaid
flowchart LR
    A["逻辑写 4KB 未对齐"] --> B["跨越两个 4K 物理扇区"]
    B --> C["磁盘读出两个物理扇区 修改 再写回"]
    C --> D["吞吐下降 延迟上升 SSD 额外磨损"]
    E["对齐后"] --> F["一次写入刚好覆盖一个物理扇区"]
```

图中：未对齐导致一次写变成"读-改-写"两次物理操作；对齐后一对一。SSD 上还会增加写放大。

## 其他对齐

| 层     | 对齐点                                                                                               |
| ----- | ------------------------------------------------------------------------------------------------- |
| 分区    | 1 MiB                                                                                             |
| LVM   | PV 的 `--dataalignment`，默认 1 MiB，见 [LVM](0131_Linux_LVM.md)                                        |
| RAID  | chunk/stripe 大小，`mkfs.ext4 -E stride=,stripe-width=` 对齐，见 [RAID 与 mdadm](0262_FileSystem_RAID.md) |
| 文件系统块 | ext4 默认 4 KiB，与页大小一致                                                                              |
| LUKS  | 数据偏移默认 16 MiB（`--align-payload`）                                                                  |
| 虚拟机磁盘 | 客户机分区也需对齐                                                                                         |

## 修复

未对齐分区无法原地修正，只能：备份 → 重建分区 → 恢复；或用 `gparted` 移动分区起点（耗时且有风险）。

## 其它优化

  - SSD 开启周期 TRIM：`systemctl enable --now fstrim.timer`，见 [NVMe
    调优](0656_Linux_Perf_NVMe.md)。
  - 格式化 512e/4Kn 磁盘时指定 `mkfs.ext4 -b 4096`。

## Reference

  - [Linux
    分区对齐](https://www.thomas-krenn.com/en/wiki/Partition_Alignment)
  - `man parted`
