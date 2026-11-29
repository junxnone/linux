-----

| Title     | Tools OS mount                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:35:07Z`                               |
| Updated @ | `2026-11-29T16:35:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/260) |

-----

# mount 与 fstab

Linux 中的磁盘、分区、U
盘、网络共享都不是"盘符"，而是要\*\*挂载（mount）\*\*到目录树的某个目录（挂载点）后才能访问。`/etc/fstab`
则记录开机时需要自动挂载的文件系统。

## 挂载的概念

``` mermaid
flowchart TD
    R["/ 根文件系统 /dev/sda2"] --> H["/home"]
    R --> D["/data  ← 挂载 /dev/sdb1"]
    R --> M["/mnt/usb  ← 挂载 /dev/sdc1"]
    R --> N["/mnt/nfs  ← 挂载 server:/srv/share"]
```

图中：

  - 所有文件系统组成**一棵统一的目录树**，根 `/` 是起点，其他文件系统挂在树的某个目录下。
  - 挂载点本身是一个普通目录；挂载之后它显示的是**被挂载文件系统的内容**，原目录里的文件被暂时隐藏。
  - 关键结论：访问 `/data/x` 实际读写的是 `/dev/sdb1` 上的文件。

## 查看挂载信息

``` bash
mount                              # 列出所有（含大量虚拟文件系统）
findmnt                            # 树形显示，更清晰
findmnt /data                      # 查看某个挂载点
findmnt -t ext4,xfs                # 仅某类型
df -hT                             # 容量与类型，见 du df 文章
lsblk -f                           # 设备、文件系统、UUID
blkid                              # 查看 UUID、类型、标签
cat /proc/mounts                   # 内核视角的真实挂载表
```

## mount 命令

``` bash
sudo mount /dev/sdb1 /data                      # 自动识别文件系统类型
sudo mount -t ext4 /dev/sdb1 /data              # 指定类型
sudo mount -o ro /dev/sdb1 /mnt                 # 只读挂载
sudo mount -o remount,rw /                      # 重新挂载（修改选项，不卸载）
sudo mount --bind /src/dir /dst/dir             # 绑定挂载：把目录映射到另一个位置
sudo mount -t tmpfs -o size=1G tmpfs /mnt/ram   # 内存文件系统
sudo mount -o loop disk.iso /mnt/iso            # 挂载 ISO / 镜像文件
sudo mount UUID=xxxxxxxx /data                  # 按 UUID 挂载
sudo umount /data                               # 卸载（参数是挂载点或设备）
sudo umount -l /data                            # 懒卸载：先从目录树脱离，空闲后真正卸载
```

常用挂载选项：

| 选项                 | 含义                                                        |
| ------------------ | --------------------------------------------------------- |
| `ro` / `rw`        | 只读 / 读写                                                   |
| `noexec`           | 禁止执行其中的程序                                                 |
| `nosuid`           | 忽略 SUID/SGID 位，见 [特殊权限](0203_Linux_Permission_Special.md) |
| `nodev`            | 忽略设备文件                                                    |
| `noatime`          | 不更新访问时间，减少写入                                              |
| `relatime`         | 访问时间的折中更新策略（默认）                                           |
| `discard`          | 在线 TRIM（SSD），或改为定期 `fstrim`                               |
| `defaults`         | `rw,suid,dev,exec,auto,nouser,async`                      |
| `uid=,gid=,umask=` | 针对 FAT/NTFS 等不带 Unix 权限的文件系统                              |
| `nofail`           | 设备缺失时不阻塞启动                                                |
| `_netdev`          | 网络设备，需网络就绪后再挂载                                            |

## 卸载失败：target is busy

``` bash
sudo umount /data
# umount: /data: target is busy.
sudo lsof +D /data              # 找出占用的进程，见 lsof 文章
sudo fuser -vm /data
cd ~                            # 你自己的 Shell 当前目录在挂载点内也会导致 busy
```

解决：关闭占用进程，再卸载；实在不行 `umount -l`。参见 [lsof](0252_Tools_Process_lsof.md)。

## /etc/fstab

fstab 在系统启动时（以及 `mount -a`）读取，每行描述一个挂载，共 6 个字段：

``` text
# <设备>                                   <挂载点> <类型> <选项>            <dump> <fsck>
UUID=1a2b3c4d-....                          /        ext4   errors=remount-ro  0      1
UUID=5e6f7a8b-....                          /data    xfs    defaults,noatime   0      2
UUID=ABCD-1234                              /boot/efi vfat  umask=0077         0      1
/swapfile                                   none     swap   sw                 0      0
nfs-server:/srv/share                       /mnt/nfs nfs4   _netdev,nofail     0      0
tmpfs                                       /tmp     tmpfs  size=2G,nosuid     0      0
```

| 字段     | 含义                                                                       |
| ------ | ------------------------------------------------------------------------ |
| 1 设备   | 推荐写 `UUID=`（也可 `LABEL=`、`/dev/disk/by-id/...`）；`/dev/sdb1` 这类名字可能随插拔顺序变化 |
| 2 挂载点  | 必须存在的目录；swap 写 `none`                                                    |
| 3 类型   | ext4、xfs、btrfs、vfat、ntfs-3g、nfs4、swap、tmpfs 等                            |
| 4 选项   | 逗号分隔，见上表                                                                 |
| 5 dump | 是否被 `dump` 备份，一般 0                                                       |
| 6 fsck | 开机检查顺序：根分区 1，其他 2，0 表示不检查                                                |

### 新增一条并测试

``` bash
sudo blkid /dev/sdb1                         # 获取 UUID
sudo cp /etc/fstab /etc/fstab.bak            # 修改前备份
echo 'UUID=xxxx /data ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo systemctl daemon-reload                 # systemd 会根据 fstab 生成 mount unit
sudo mount -a                                # 按 fstab 挂载所有，并检查有无错误
findmnt --verify                             # 检查 fstab 的合法性
```

**务必先 `mount -a` 验证再重启**：fstab 写错可能导致开机卡在 emergency 模式。给非关键磁盘加上
`nofail`。

## fstab 与 systemd

systemd 把 fstab 的每一行转为 `.mount` 单元，因此挂载也能用
[systemctl](0186_Tools_OS_systemctl.md) 管理，并有依赖关系：

``` bash
systemctl list-units --type=mount
systemctl status data.mount              # /data 对应 data.mount
```

服务依赖某路径时，在 unit 中写 `RequiresMountsFor=/data`，见
[服务依赖与排错](0258_Linux_systemd_Troubleshooting.md)。

## 自动挂载

  - 桌面环境插入 U 盘会自动挂载到 `/media/<用户>/<标签>`（udisks2）。
  - `autofs` 或 fstab 选项 `x-systemd.automount` 实现"首次访问时才挂载"。
  - 详见 [自动挂载](0097_Ubuntu_AutoMountDisk.md)。

## 常见问题

1.  **开机卡在 "A start job is running for /dev/disk/by-uuid/..."**：fstab
    中的设备不存在，等待超时；加 `nofail` 和 `x-systemd.device-timeout=10s`。
2.  **挂载点下原有文件看不到**：被挂载内容覆盖，卸载后可见。
3.  **NTFS/FAT 文件都是 root 且权限 777**：这些文件系统无 Unix 权限，用
    `uid=`、`gid=`、`umask=` 选项控制。
4.  **`wrong fs type, bad option, bad superblock`**：文件系统类型错误、未安装对应工具（如
    `ntfs-3g`、`xfsprogs`）或文件系统损坏。
5.  **以只读方式挂上了**：文件系统错误导致内核转为只读，`dmesg` 查原因，见
    [dmesg](0277_Tools_OS_dmesg.md)，用 `fsck` 修复（需先卸载）。
6.  **移动设备拔出前未卸载**：先 `umount` 或 `sync`，避免数据丢失。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [格式化与文件系统类型](0081_FileSystem_Format.md)
  - [fdisk parted](0259_Tools_OS_fdisk.md)
  - [LVM](0131_Linux_LVM.md)
