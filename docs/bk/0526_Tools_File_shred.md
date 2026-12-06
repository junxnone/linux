-----

| Title     | Tools File shred                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:47Z`                               |
| Updated @ | `2026-12-06T02:56:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/526) |

-----

# 安全删除 shred

`rm` 只删除目录项并释放
inode，**数据块依旧留在磁盘上**，可用恢复工具找回。要让敏感数据无法恢复，需要覆写或加密销毁。`shred`
通过多次覆写文件内容实现，但在现代存储上有明确局限。

## shred 用法

``` bash
shred -v -n 3 secret.txt            # 覆写 3 次，显示进度
shred -u -z -n 1 secret.txt         # 覆写后再写零，并删除文件
shred -vz /dev/sdX                  # 整盘覆写（危险，不可逆）
shred -s 1M -n 1 file               # 只覆写前 1MB
```

| 选项     | 含义            |
| ------ | ------------- |
| `-n N` | 覆写次数（默认 3）    |
| `-z`   | 最后加一轮零，隐藏覆写痕迹 |
| `-u`   | 覆写后删除文件       |
| `-v`   | 显示进度          |

## 局限

``` mermaid
flowchart TD
    A["shred 原地覆写文件块"] --> B{"文件系统与介质"}
    B -->|传统硬盘 ext2 ext4 data=ordered| C["多数情况有效"]
    B -->|日志 COW 快照 Btrfs ZFS| D["旧块可能保留 shred 无效"]
    B -->|SSD NVMe 磨损均衡| E["控制器重映射 旧数据可能残留"]
    B -->|RAID 备份 云盘| F["副本无法覆盖"]
```

图中：`shred` 假设"覆写会落在原来的物理块"，在 COW 文件系统、SSD、RAID、快照环境下这个假设不成立。

## 更可靠的做法

| 场景         | 方法                                                                         |
| ---------- | -------------------------------------------------------------------------- |
| 机械盘整盘报废    | `shred -vz` 或 `dd if=/dev/urandom`                                         |
| SSD / NVMe | `blkdiscard`、`nvme format -s1`、`hdparm --security-erase`（ATA Secure Erase） |
| 长期保护       | **全盘加密 LUKS**，销毁时删除密钥头即相当于销毁数据，见 [LUKS](0264_FileSystem_LUKS.md)           |
| 单个文件       | 事先把敏感文件放在加密卷中                                                              |
| 云环境        | 删除加密密钥（crypto-shredding）                                                   |

``` bash
sudo nvme format /dev/nvme0n1 -s 1            # 加密擦除（支持时）
sudo blkdiscard -s /dev/sdX                   # 安全 TRIM
sudo cryptsetup luksErase /dev/sdX1           # 销毁 LUKS 头
```

## 对比 rm

``` bash
rm -P file          # BSD 才有，GNU rm 没有
shred -u file       # 覆写 + 删除
srm file            # secure-delete 工具包
wipe -rf dir        # 递归
```

## 注意

  - 整盘覆写前确认设备名，见 [dd](0520_Tools_File_dd.md)。
  - 现代硬盘一轮随机数据覆写通常足够，不需要 35 遍的 Gutmann 方案。
  - 日志、交换分区、临时文件、备份里可能还有副本，需要一并处理。

## Reference

  - `man shred`
  - [NIST SP 800-88 Media
    Sanitization](https://csrc.nist.gov/publications/detail/sp/800-88/rev-1/final)
