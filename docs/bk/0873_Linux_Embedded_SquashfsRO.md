-----

| Title     | Linux Embedded SquashfsRO                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:20Z`                               |
| Updated @ | `2026-12-07T03:49:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/873) |

-----

# squashfs 与只读根文件系统

嵌入式、路由器、Live CD、容器镜像、固件常用 **SquashFS（压缩只读文件系统）+ overlay（可写层）**
作为根文件系统：**体积小、防篡改、掉电不损坏、恢复出厂简单**。配合 **dm-verity**
还可校验完整性。

## SquashFS

| 特点                       | 说明                                                              |
| ------------------------ | --------------------------------------------------------------- |
| **只读**、压缩                | gzip/lzo/lz4/xz/zstd，块大小 4K–1M；元数据与数据都压缩                        |
| 去重                       | 相同文件/块去重                                                        |
| 随机访问                     | 按块压缩，支持随机读                                                      |
| 稳定                       | 无需 fsck，没有写入就不会损坏                                               |
| 支持硬链接、符号链接、xattr、UID/GID |                                                                 |
| 用途                       | 固件 rootfs、Live ISO（`filesystem.squashfs`）、AppImage、Snap 包、容器只读层 |

``` bash
sudo apt install squashfs-tools
mksquashfs rootfs/ rootfs.squashfs -comp zstd -Xcompression-level 19 -b 256K -no-xattrs -noappend
mksquashfs rootfs/ out.sqsh -comp xz -b 1M -Xbcj arm                     # xz + BCJ 过滤器（针对 ARM 可执行文件）
unsquashfs -l rootfs.squashfs | head ; unsquashfs -d out rootfs.squashfs
sudo mount -t squashfs -o loop rootfs.squashfs /mnt ; sudo mount -t squashfs /dev/mtdblock3 /mnt      # 从 MTD 块设备
cat /proc/filesystems | grep squashfs ; dmesg | grep -i squashfs
```

压缩算法取舍：

| 算法       | 压缩率   | 解压速度               | 内核支持  |
| -------- | ----- | ------------------ | ----- |
| gzip     | 中     | 中                  | 默认    |
| lzo/lz4  | 低     | **快**（启动快、CPU 弱设备） | 需配置   |
| xz       | **高** | 慢                  | 需配置   |
| **zstd** | 高     | 快                  | 4.14+ |

## 只读根 + 可写层（overlay）

纯只读系统无法保存配置、日志，所以使用 **overlayfs**：下层 squashfs（只读），上层可写（tmpfs 内存，或 Flash
分区）。

``` mermaid
flowchart TD
    A["lowerdir squashfs 只读 固件 rootfs"] --> M["overlay 合并视图 作为 / 根"]
    B["upperdir 可写层 tmpfs 重启丢失 或 jffs2 ubifs ext4 分区 持久"] --> M
    C["workdir 与 upper 同文件系统"] -.-> M
    M --> D["应用看到普通可写根 修改落在 upper"]
    E["恢复出厂 清空 upper"] -.-> B
```

图中：overlay 把**只读系统**与**可写变更**叠加，系统升级只替换 squashfs，用户数据在 upper；删除 upper
即**恢复出厂**，见 [OverlayFS](0569_FileSystem_OverlayFS.md)、[OverlayFS
实现](0745_Linux_Kernel_OverlayFS.md)。

### initramfs 中挂载

``` sh
#!/bin/sh   # initramfs 的 /init 片段
mount -t squashfs -o ro /dev/mmcblk0p2 /mnt/ro
mount -t ext4 /dev/mmcblk0p3 /mnt/rw || mount -t tmpfs tmpfs /mnt/rw      # 持久层失败回退到内存
mkdir -p /mnt/rw/upper /mnt/rw/work /newroot
mount -t overlay overlay -o lowerdir=/mnt/ro,upperdir=/mnt/rw/upper,workdir=/mnt/rw/work /newroot
exec switch_root /newroot /sbin/init
```

发行版方案：Ubuntu 的 `overlayroot`（`apt install overlayroot`，配置
`/etc/overlayroot.conf`：`overlayroot="tmpfs"`）、Raspberry Pi OS 的
"Overlay File System"（`raspi-config`）、OpenWrt（见
[OpenWrt](0871_Linux_Embedded_OpenWrt.md)）。

## 只读根的注意

| 问题                                    | 处理                                                                                                   |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 应用要写的目录（`/var/log`、`/tmp`、`/var/lib`） | 挂 **tmpfs**（`/tmp`、`/run`、`/var/log` 内存），持久数据放**独立可写分区**，见 [tmpfs 与 ramfs](0570_FileSystem_tmpfs.md) |
| 日志                                    | 写远程 syslog 或 journald 持久化到数据分区，见 [journald 配置与持久化](0587_Tools_OS_journald.md)                        |
| `/etc` 配置                             | overlay 保存修改；或配置分区与 bind mount                                                                       |
| fstab                                 | `/ ro`；`/etc/fstab` 中 `tmpfs /var/log tmpfs ...`                                                     |
| systemd                               | `systemd-remount-fs`、`StateDirectory`、`ProtectSystem=strict` 配合                                      |
| 不要 `fsck`/`discard`                   | 只读不需要                                                                                                |
| 软件更新                                  | **整体替换 squashfs**（A/B 分区，原子切换），见 [OTA 升级 RAUC 与 SWUpdate](0874_Linux_Embedded_OTA.md)                |
| 磨损                                    | 减少对 Flash 写入（[MTD 与 Flash](0832_Linux_Driver_MTD.md)）：日志到内存、周期同步                                     |

## 完整性：dm-verity

``` bash
veritysetup format rootfs.squashfs rootfs.hash                  # 生成哈希树，输出 Root hash
# 内核命令行：root=/dev/dm-0 dm-mod.create="vroot,,,ro,0 <sectors> verity 1 /dev/mmcblk0p2 /dev/mmcblk0p3 4096 4096 <data_blocks> 1 sha256 <root_hash> <salt>"
```

只读 squashfs + dm-verity 保证**根文件系统未被篡改**，见 [dm-verity 与
fscrypt](0747_Linux_Kernel_VerityFscrypt.md)、[Verified
Boot](0875_Linux_Embedded_VerifiedBoot.md)。

## 对比其他只读/压缩方案

| 方案                               | 特点                                                              |
| -------------------------------- | --------------------------------------------------------------- |
| **SquashFS**                     | 通用，压缩好，随机读（嵌入式、Live、容器）                                         |
| **EROFS**（Enhanced Read-Only FS） | Android/Linux 新方案：更**快的随机读**、压缩、`fscache`，容器镜像（Nydus）也用，6.x 增长中 |
| **cramfs**                       | 老，限制多                                                           |
| ext4 `-o ro`                     | 不压缩                                                             |
| UBIFS（可写 Flash）                  | 见 [MTD 与 Flash](0832_Linux_Driver_MTD.md)                       |
| ISO9660/`erofs` + overlay        | Live 系统                                                         |

## 调试

``` bash
mount | grep -E 'squashfs|overlay' ; findmnt -R / | head ; cat /proc/mounts
df -h / /overlay ; du -sh /overlay/upper
unsquashfs -s rootfs.squashfs                                    # 超级块信息（压缩算法、块大小）
```

`SQUASHFS error: xz decompression failed` → 数据/存储损坏、内核缺算法；`overlayfs:
upper fs does not support xattr`：upper 文件系统要求。

## Reference

  - [内核文档 SquashFS](https://docs.kernel.org/filesystems/squashfs.html)
  - [EROFS](https://docs.kernel.org/filesystems/erofs.html)
