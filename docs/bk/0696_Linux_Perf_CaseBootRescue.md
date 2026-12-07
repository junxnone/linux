-----

| Title     | Linux Perf CaseBootRescue                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:51Z`                               |
| Updated @ | `2026-12-07T03:57:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/696) |

-----

# 启动失败救援案例

**现象**：服务器重启后停在 GRUB 提示、`initramfs` 提示符、`emergency
mode`，或反复重启。核心思路：**判断启动流程停在哪一阶段**，进入救援环境，修复后验证。流程见
[从加电到 login
全流程](0704_Linux_Boot_Process.md)、[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 启动阶段与常见故障

``` mermaid
flowchart LR
    A["固件 BIOS UEFI"] --> B["引导加载程序 GRUB"]
    B --> C["内核加载 与 initramfs"]
    C --> D["根文件系统挂载"]
    D --> E["systemd 启动服务"]
    E --> F["登录"]
    A -.找不到引导设备.-> A1["No bootable device"]
    B -.配置损坏.-> B1["grub rescue>"]
    C -.缺驱动 或 找不到 root.-> C1["initramfs 提示符 / kernel panic VFS unable to mount root"]
    D -.fstab 错误 磁盘问题.-> D1["emergency mode"]
    E -.服务失败.-> E1["启动卡住 或 降级"]
```

图中：每个阶段对应一种典型症状；先根据画面/日志判断卡在哪一阶段。

## 案例 1：fstab 错误进入 emergency mode

``` text
Welcome to emergency mode! ... Give root password for maintenance
```

``` bash
journalctl -xb | grep -iE 'failed|dependency'      # 常见：Dependency failed for /data
cat /etc/fstab ; blkid ; lsblk -f                  # UUID 与设备不符？磁盘缺失？
mount -o remount,rw /                              # 根分区只读时先重挂载
vi /etc/fstab                                      # 注释掉有问题的行，或给非关键挂载加 nofail,x-systemd.device-timeout=10
systemctl daemon-reload ; mount -a                 # 验证
systemctl default                                  # 继续启动
```

## 案例 2：GRUB 损坏（grub rescue\>）

``` bash
# 在 grub rescue> 中
ls                                                 # (hd0,gpt2) 等
set root=(hd0,gpt2) ; set prefix=(hd0,gpt2)/boot/grub ; insmod normal ; normal
# 或用 Live USB：
sudo mount /dev/sda2 /mnt ; sudo mount /dev/sda1 /mnt/boot/efi
for d in dev proc sys run; do sudo mount --bind /$d /mnt/$d; done
sudo chroot /mnt
grub-install /dev/sda ; update-grub                # UEFI 用 grub-install --target=x86_64-efi
exit
```

见 [GRUB](0360_Linux_Boot_GRUB.md)。

## 案例 3：内核升级后无法启动

``` text
Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)
```

原因通常是 initramfs 缺少存储驱动或生成失败。**在 GRUB 菜单选择旧内核**（Advanced options）启动，然后：

``` bash
sudo update-initramfs -u -k all                    # Debian 系；RHEL 系 dracut -f
lsinitramfs /boot/initrd.img-$(uname -r) | grep -i nvme     # 检查是否含驱动
sudo apt remove linux-image-<bad>                  # 或设置默认旧内核，见 [设置默认内核](0114_Ubuntu_SetDefaultKernel.md)
```

见
[initramfs](0361_Linux_Boot_initramfs.md)、[内核升级回滚](0950_Linux_Migrate_KernelRollback.md)。

## 案例 4：忘记 root 密码 / 单用户模式

在 GRUB 编辑内核行（`e`），末尾加 `init=/bin/bash`（或
`rd.break`、`systemd.unit=rescue.target`）：

``` bash
mount -o remount,rw /
passwd root
touch /.autorelabel                                # SELinux 系统需要
exec /sbin/init
```

见 [忘记密码](0093_Ubuntu_ForgetPassword.md)。

## 通用救援方法

| 工具/方法                                                  | 用途                                                                       |
| ------------------------------------------------------ | ------------------------------------------------------------------------ |
| GRUB `e` 编辑启动项                                         | 临时加参数：`systemd.unit=rescue.target`、`nomodeset`、`single`、`init=/bin/bash` |
| 旧内核                                                    | 内核问题首选                                                                   |
| Live USB + chroot                                      | 修复引导、fstab、initramfs、密码                                                  |
| `journalctl -xb`、`journalctl -b -1`                    | 查看（上次）启动日志，见 [journalctl](0257_Tools_OS_journalctl.md)                   |
| `systemctl list-jobs`、`systemd-analyze critical-chain` | 找卡住的单元，见 [systemd-analyze](0564_Linux_systemd_Analyze.md)                |
| `fsck`                                                 | 文件系统错误，见 [fsck 文件系统修复](0572_FileSystem_fsck.md)                          |
| `memtest86+`                                           | 内存故障导致随机崩溃                                                               |
| 云主机                                                    | 串口控制台、挂载磁盘到救援实例                                                          |

## 预防

  - 修改 `/etc/fstab`、内核、GRUB 前备份；改完 `mount -a` 验证。
  - 非关键挂载加 `nofail`；保留旧内核；远程机器配置**串口/IPMI/带外管理**。
  - 变更窗口前备份，见 [磁盘克隆与镜像](0571_FileSystem_Clone.md)、[3-2-1
    备份策略](0609_Linux_Backup_321Rule.md)。

## Reference

  - [Red Hat:
    救援模式](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/managing_monitoring_and_updating_the_kernel/index)
  - [ArchWiki Chroot](https://wiki.archlinux.org/title/Chroot)
