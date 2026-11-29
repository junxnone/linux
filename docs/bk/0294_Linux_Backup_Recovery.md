-----

| Title     | Linux Backup Recovery                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:59:54Z`                               |
| Updated @ | `2026-11-29T16:59:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/294) |

-----

# 系统恢复与救援模式

系统无法启动、忘记 root 密码、fstab 写错卡在紧急模式、GRUB
损坏、误删关键文件……这时需要**救援（rescue）**：进入一个最小的环境，修复问题后再重启。常见入口有三个：systemd
的救援/紧急模式、GRUB 的编辑启动参数、用 Live U 盘启动后 chroot。

## 选择救援方式

``` mermaid
flowchart TD
    A[系统异常] --> B{"能到达 GRUB 菜单吗"}
    B -->|"能，但系统起不来"| C["systemd 救援模式 或 emergency 或 init=/bin/bash"]
    B -->|"GRUB 本身坏了 / 引导丢失 / 分区表问题"| D["用 Live U 盘启动 → chroot 修复"]
    B -->|"硬件故障 磁盘损坏"| E["Live 环境 + fsck / ddrescue / 数据拷贝"]
    C --> F["修复配置：fstab 服务 密码"]
    D --> F
    F --> G[重启验证]
```

图中：

  - 先判断问题出在哪一层：引导程序、内核/initramfs、系统服务与配置、磁盘。
  - 能进入 GRUB 说明固件和引导加载器正常，通常用启动参数进入救援模式即可；GRUB 或 EFI 引导项损坏则需要外部介质启动。
  - 磁盘本身有物理故障时，**优先拷贝数据**，不要在坏盘上反复写入。

## 一、systemd 的救援与紧急模式

| 模式          | 特点                                 | 适用                           |
| ----------- | ---------------------------------- | ---------------------------- |
| rescue（单用户） | 挂载本地文件系统，启动基础服务，**无网络**，需要 root 密码 | 修复大多数配置问题、重置密码               |
| emergency   | 只挂载根分区（只读），极少服务                    | 文件系统/fstab 严重问题，rescue 也进不去时 |

进入方法：开机时在 GRUB 菜单选中要启动的内核，按 `e` 编辑，找到以 `linux` 开头的行，在行尾添加：

``` text
systemd.unit=rescue.target       # 救援模式
systemd.unit=emergency.target    # 紧急模式
init=/bin/bash                   # 直接进入 bash（连 systemd 都不启动，最小）
```

然后按 `Ctrl+X`（或 `F10`）启动。这是**一次性**修改，不会保存。更多 target 见 [target
与启动级别](0255_Linux_systemd_Target.md)，GRUB 细节见
[GRUB](0360_Linux_Boot_GRUB.md)。

### 进入后常用操作

``` bash
# emergency / init=/bin/bash 下，根分区可能是只读，先重新挂载为读写
mount -o remount,rw /
mount -a                         # 挂载 fstab 中的其他分区
systemctl --failed               # 看失败的服务（rescue 模式）
journalctl -xb                   # 查看本次启动日志，见 journalctl 文章
vi /etc/fstab                    # 修复 fstab 写错的条目，见 mount 与 fstab 文章
passwd root                      # 重置密码
exec /sbin/init                  # 或 reboot -f / exec systemd，继续正常启动
```

使用 `init=/bin/bash` 时因为没有 systemd，**`reboot` 命令无效**，用 `exec /sbin/init`
或 `echo b > /proc/sysrq-trigger`（立即重启，不卸载文件系统）；务必先 `sync`。

## 二、重置遗忘的密码

1.  GRUB 中添加 `init=/bin/bash`（或进入 rescue）。
2.  `mount -o remount,rw /`。
3.  `passwd 用户名`，输入新密码。
4.  若系统启用了 SELinux（RedHat 系）：`touch /.autorelabel`，否则重启后可能无法登录。
5.  `exec /sbin/init` 或重启。

针对 Ubuntu 的步骤另见
[忘记密码](0093_Ubuntu_ForgetPassword.md)。注意：能物理接触机器就能重置密码，所以**重要数据要用
[LUKS 磁盘加密](0264_FileSystem_LUKS.md)**，并为 GRUB 设置密码。

## 三、用 Live U 盘救援（chroot）

适用于：GRUB 损坏、EFI 启动项丢失、initramfs 缺失、系统文件被破坏、更新中断。

1.  制作并从 Live 盘启动，见 [启动盘制作](0197_Linux_Install_BootUSB.md)，选择 "Try
    Ubuntu"（试用，不安装）。
2.  找到并挂载原系统：

<!-- end list -->

``` bash
lsblk -f                                       # 找到根分区，如 /dev/nvme0n1p2；EFI 分区 /dev/nvme0n1p1
sudo mount /dev/nvme0n1p2 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi        # UEFI 系统需要
# 如果有独立 /boot、/home 也依次挂载；LVM/加密盘需先激活：
#   sudo cryptsetup open /dev/sda3 cryptroot ; sudo vgchange -ay
```

3.  绑定系统目录并进入 chroot：

<!-- end list -->

``` bash
for d in dev dev/pts proc sys run; do sudo mount --bind /$d /mnt/$d; done
sudo cp /etc/resolv.conf /mnt/etc/resolv.conf     # 让 chroot 内可以联网（可选）
sudo chroot /mnt /bin/bash
```

chroot 之后，你的 Shell 把 `/mnt` 当作 `/`，好像"进入"了原系统：

``` mermaid
flowchart LR
    subgraph Live 系统
      L["/ (Live 根)"]
      M["/mnt ← 挂载的原系统根"]
    end
    M -->|"chroot /mnt"| C["Shell 看到的 / 就是原系统"]
```

图中：

  - Live 环境里的 `/mnt` 是原系统的根分区；`chroot`
    改变进程的"根目录"视图，使得在其中运行的命令（`apt`、`grub-install`、`update-initramfs`）操作的都是原系统，而不是
    Live 盘。
  - 因此必须先绑定 `/dev`、`/proc`、`/sys`、`/run`，否则这些命令因找不到设备或内核信息而失败。

<!-- end list -->

4.  在 chroot 内修复：

<!-- end list -->

``` bash
# 重装/修复 GRUB（UEFI）
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ubuntu
update-grub
# 传统 BIOS：grub-install /dev/sda && update-grub

update-initramfs -u -k all             # 重建 initramfs，见 initramfs 文章
dpkg --configure -a && apt -f install  # 修复被中断的软件包，见 dpkg 文章
vi /etc/fstab                          # 修复挂载配置
passwd alice                           # 重置密码
efibootmgr -v                          # 查看 UEFI 启动项
exit
```

5.  退出并清理：

<!-- end list -->

``` bash
for d in run sys proc dev/pts dev; do sudo umount /mnt/$d; done
sudo umount /mnt/boot/efi /mnt
sudo reboot
```

相关：[initramfs](0361_Linux_Boot_initramfs.md)、[dpkg](0206_Tools_OS_dpkg.md)、[双系统](0196_Linux_Install_DualBoot.md)（引导修复）、[fdisk
parted](0259_Tools_OS_fdisk.md)。

## 四、文件系统修复

``` bash
# 必须在文件系统未挂载（或只读）时执行
sudo fsck -f /dev/sda2             # ext4 检查并交互修复
sudo fsck -fy /dev/sda2            # 自动回答 yes（风险：可能删除损坏文件）
sudo xfs_repair /dev/sda2          # XFS
sudo btrfs check --readonly /dev/sda2   # Btrfs 先只读检查
```

文件系统类型见 [ext4 xfs btrfs](0261_FileSystem_Types.md)。**磁盘出现硬件错误时，先备份再修复**：

``` bash
sudo ddrescue -f -n /dev/sda /dev/sdb rescue.map       # 把坏盘数据尽量复制到好盘（gddrescue）
sudo smartctl -a /dev/sda                              # 查看磁盘健康，见 SMART 文章
```

## 五、误删文件的恢复

| 工具                        | 适用                                                                           |
| ------------------------- | ---------------------------------------------------------------------------- |
| `extundelete`、`ext4magic` | ext3/ext4                                                                    |
| `testdisk` / `photorec`   | 分区表恢复、按文件签名恢复（任意文件系统，丢失文件名）                                                  |
| 快照/备份                     | 最可靠，见 [快照](0293_Linux_Backup_Snapshot.md)、[tar 备份](0292_Linux_Backup_tar.md) |

**一旦发现误删，立即停止对该分区的写入**（必要时卸载或断电），并把恢复工具和输出放在**另一块**磁盘上，否则新数据会覆盖已删除文件的存储块。

## 预防措施

1.  修改 `/etc/fstab`、网络、ssh 配置前先备份，并保持一个会话；使用 `mount -a`、`netplan
    try`、`sshd -t` 先验证。
2.  保留多个内核，GRUB 里可选旧内核启动，见
    [设置默认内核](0114_Ubuntu_SetDefaultKernel.md)、[内核升级](0073_Tools_OS_KernelUpgrade.md)。
3.  准备好救援 U 盘（Ventoy 里放几个 ISO），并记住自己的磁盘布局。
4.  关键机器配置带外管理（BMC/IPMI/虚拟控制台）。
5.  **定期备份并演练恢复**。

## 常见问题

1.  **进入 rescue 要 root 密码但 root 没有密码**：Ubuntu 默认锁定 root，使用
    `init=/bin/bash` 或 Live U 盘。
2.  **chroot 后 `command not found`**：PATH 或 bind 不全；用 `chroot /mnt
    /bin/bash` 并检查是否挂载了 `/proc`、`/dev`。
3.  **UEFI 找不到启动项**：在固件里选择启动盘，或在 chroot 内 `grub-install` 后 `efibootmgr`
    检查，也可从 U 盘进入 `grub>` 命令行手动引导。
4.  **GRUB 菜单不显示**：按住 `Shift`（BIOS）或 `Esc`（UEFI）；或设置
    `GRUB_TIMEOUT_STYLE=menu`。
5.  **加密根分区无法挂载**：先 `cryptsetup open`，见 [LUKS
    磁盘加密](0264_FileSystem_LUKS.md)。
6.  **只读文件系统**：内核检测到错误后将其置为只读，`dmesg` 查看原因，见
    [dmesg](0277_Tools_OS_dmesg.md)，修复后重新 `remount,rw`。

## 相关文章

  - [忘记密码](0093_Ubuntu_ForgetPassword.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
  - [启动盘制作](0197_Linux_Install_BootUSB.md)
  - [GRUB](0360_Linux_Boot_GRUB.md)
