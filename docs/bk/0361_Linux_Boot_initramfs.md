-----

| Title     | Linux Boot initramfs                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:44Z`                               |
| Updated @ | `2026-11-29T17:42:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/361) |

-----

# initramfs

**initramfs**（initial RAM filesystem，早期的叫
initrd）是内核启动时由引导加载器一并加载到内存中的一个**小型临时根文件系统**。它存在的原因是：内核要挂载真正的根文件系统，需要先有**磁盘控制器驱动、文件系统驱动、（可能还有）LVM/RAID/加密/网络**支持；这些如果编译成模块，就必须在挂载根之前有地方存放、加载——initramfs
就提供了这个"启动阶段的工具箱"。

## 为什么需要 initramfs

``` mermaid
flowchart TD
    A["内核启动 解压到内存"] --> B["解压 initramfs 到 rootfs 内存文件系统"]
    B --> C["运行 initramfs 中的 /init"]
    C --> D["加载驱动模块：磁盘控制器 NVMe SATA 文件系统 LVM RAID LUKS 解密 网络"]
    D --> E["找到并挂载真正的根文件系统 到 /sysroot 或 /root"]
    E --> F["switch_root 切换到真正的根 并 exec /sbin/init systemd"]
```

图中：

  - 问题在于"鸡生蛋"：要读磁盘上的根文件系统，需要磁盘驱动；驱动模块又存放在根文件系统里。initramfs
    作为一个**自带驱动的内存小系统**打破了这个循环。
  - initramfs 中的 `/init`（脚本或 systemd）完成：加载必需模块、解密
    [LUKS](0264_FileSystem_LUKS.md) 盘、组装
    [RAID](0262_FileSystem_RAID.md)/激活 [LVM](0131_Linux_LVM.md)、挂载根、最后
    `switch_root` 切换并启动真正的 init，见 [init 与
    systemd](0362_Linux_Boot_Init.md)。
  - 关键结论：根文件系统在\*\*加密、LVM、RAID、网络（NFS root）\*\*等复杂配置，或驱动是模块时，initramfs
    必不可少。

## 查看 initramfs

``` bash
ls -l /boot/initrd.img-$(uname -r)                       # Debian/Ubuntu
ls -l /boot/initramfs-$(uname -r).img                     # RedHat 系
file /boot/initrd.img-$(uname -r)                         # 是 cpio 归档（可能有压缩与多段）
lsinitramfs /boot/initrd.img-$(uname -r) | head -50       # 列出内容（Debian 系）
lsinitrd /boot/initramfs-$(uname -r).img | head -50       # RedHat 系
lsinitramfs /boot/initrd.img-$(uname -r) | grep -E 'nvme|ext4|dm-crypt'       # 见 grep 文章
```

典型内容：

| 内容                                                | 作用                                       |
| ------------------------------------------------- | ---------------------------------------- |
| `/init`、`/scripts/`                               | 启动脚本（initramfs-tools）或 systemd（dracut）   |
| `/lib/modules/<ver>/kernel/...`                   | 启动所需驱动模块（磁盘、文件系统、dm、crypt）               |
| `/bin`、`/sbin`（busybox、udev、cryptsetup、mdadm、lvm） | 工具                                       |
| `/conf/`、`/etc/`                                  | 配置（如 `crypttab`、`mdadm.conf`、`fstab` 片段） |
| 固件                                                | CPU 微码（`early` 段）、驱动固件                   |

## 生成与更新

不同发行版使用不同工具：

| 发行版                    | 工具                  | 配置                                                           |
| ---------------------- | ------------------- | ------------------------------------------------------------ |
| Debian / Ubuntu        | **initramfs-tools** | `/etc/initramfs-tools/`（`initramfs.conf`、`modules`、`hooks/`） |
| RedHat / Fedora / SUSE | **dracut**          | `/etc/dracut.conf.d/`                                        |
| Arch                   | mkinitcpio          | `/etc/mkinitcpio.conf`                                       |

``` bash
# Debian / Ubuntu
sudo update-initramfs -u                       # 更新当前内核的 initramfs
sudo update-initramfs -u -k all                # 所有已装内核
sudo update-initramfs -c -k 6.8.0-45-generic   # 为指定内核创建
sudo update-initramfs -d -k 6.8.0-40-generic   # 删除
# RedHat 系
sudo dracut -f                                 # 重建当前内核的 initramfs
sudo dracut -f /boot/initramfs-6.8.0.img 6.8.0
sudo dracut --add-drivers "nvme vmd" -f        # 强制包含驱动
```

**什么时候需要重新生成**：修改了 `crypttab`/`fstab`
中的根相关设置、`mdadm.conf`、更换磁盘控制器、添加/更新驱动（含
DKMS 模块），或新增启动阶段需要的模块；内核升级时包管理器会自动为新内核生成，见
[dpkg](0206_Tools_OS_dpkg.md)。

### 向 initramfs 添加模块

``` bash
echo "nvme" | sudo tee -a /etc/initramfs-tools/modules     # 强制包含 nvme 模块
sudo update-initramfs -u
```

`MODULES=most`（默认，包含大多数常见驱动，体积大）或
`MODULES=dep`（只包含本机依赖的模块，体积小，但**更换硬件/迁移系统时可能无法启动**）在
`initramfs.conf` 中设置。

## 解包与检查内容

``` bash
mkdir /tmp/ird && cd /tmp/ird
unmkinitramfs /boot/initrd.img-$(uname -r) .        # Debian：自动处理多段与压缩
ls
# 手动：zcat /boot/initrd.img-... | cpio -idmv     # 单段 gzip 压缩的 cpio（见 tar 与压缩文章）
```

解包后可以阅读 `init` 脚本，了解启动阶段做了什么，调试时很有帮助；压缩/归档基础见
[压缩归档](0020_Tools_File_Archiver.md)。

## 在 initramfs 阶段调试（initramfs shell）

当根文件系统无法挂载时，启动会掉入 **`(initramfs)` 提示符**（BusyBox shell）：

``` text
(initramfs) ls /dev/disk/by-uuid/        # 磁盘有没有被识别
(initramfs) cat /proc/cmdline
(initramfs) modprobe nvme                # 手动加载缺失的驱动
(initramfs) lvm vgchange -ay             # 激活 LVM
(initramfs) cryptsetup open /dev/sda3 cryptroot
(initramfs) mount /dev/mapper/vg0-root /root
(initramfs) exit                         # 继续启动
```

进入后进入系统修复：`sudo update-initramfs -u`、检查 `/etc/fstab`、根设备 UUID，见 [mount 与
fstab](0260_Tools_OS_mount.md)。也可通过内核参数在 initramfs 阶段暂停，见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)：

| 参数                                                                 | 作用                  |
| ------------------------------------------------------------------ | ------------------- |
| `break=premount` / `break=mount` / `break=bottom`（initramfs-tools） | 在对应阶段进入 shell       |
| `rd.break`、`rd.break=pre-mount`（dracut）                            | 同上                  |
| `debug`、`rd.debug`                                                 | 输出详细日志              |
| `root=UUID=...`、`rootwait`、`rootdelay=N`                           | 根设备及等待时间（慢设备/USB 盘） |

## initramfs 与 initrd 的区别

|     | initrd（旧）                     | initramfs（新）                     |
| --- | ----------------------------- | -------------------------------- |
| 形式  | 压缩的**块设备映像**（需要文件系统驱动，如 ext2） | 压缩的 **cpio 归档**，解压到 tmpfs/ramfs  |
| 机制  | 内核把它当作块设备挂载为根，再 `pivot_root`  | 直接作为初始根（rootfs），最后 `switch_root` |
| 灵活性 | 大小固定                          | 按需增长，更灵活                         |

现在的"initrd.img"文件名只是沿用习惯，实际几乎都是
initramfs；也可以内置到内核映像里（`CONFIG_INITRAMFS_SOURCE`），嵌入式常见，见
[Buildroot](0471_Linux_Embedded_Buildroot.md)。

## 与 UEFI/GRUB 的位置关系

``` mermaid
flowchart LR
    G["GRUB：linux /boot/vmlinuz root=UUID=…  initrd /boot/initrd.img"] --> M["把 vmlinuz 与 initrd.img 加载到内存"]
    M --> K["跳转内核 内核识别并解压 initramfs"]
```

图中：

  - GRUB 菜单项里的 `initrd` 行指定要加载的 initramfs；`linux` 行的 `root=` 告诉
    initramfs 里的脚本**该挂载哪个设备**作为根。
  - 因此 initramfs 缺失/损坏或与内核版本不匹配，会导致启动失败（掉入 shell 或 kernel panic: VFS:
    Unable to mount root fs），见
    [GRUB](0360_Linux_Boot_GRUB.md)、[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 常见问题

1.  **`Kernel panic - not syncing: VFS: Unable to mount root fs on
    unknown-block(0,0)`**：内核没找到根设备：缺少磁盘/文件系统驱动（initramfs 缺模块）、`root=`
    错误、initramfs 未加载。
2.  **掉入 `(initramfs)`，提示 `ALERT! UUID=... does not
    exist`**：设备未识别（驱动缺失、硬盘/UUID
    变化、等待时间不够），按上文手动排查后重建 initramfs。
3.  **换主板/迁移磁盘后无法启动**：`MODULES=dep` 的精简 initramfs 缺新硬件驱动，用
    `MODULES=most` 重建。
4.  **修改了加密根/LVM 配置后无法解锁**：重新生成 initramfs，检查 `/etc/crypttab`，见 [LUKS
    磁盘加密](0264_FileSystem_LUKS.md)。
5.  **initramfs 很大**：`MODULES=dep`、压缩算法（zstd/xz）、去掉不需要的 hook。
6.  **安装了第三方驱动（DKMS）后启动失败**：确认模块已为新内核构建并签名，见
    [DKMS](0428_Driver_Module_DKMS.md)。

## 相关文章

  - [GRUB](0360_Linux_Boot_GRUB.md)
  - [init 与 systemd](0362_Linux_Boot_Init.md)
  - [LUKS
    磁盘加密](0264_FileSystem_LUKS.md)、[LVM](0131_Linux_LVM.md)、[RAID](0262_FileSystem_RAID.md)
  - [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
