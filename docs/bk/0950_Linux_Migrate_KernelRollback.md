-----

| Title     | Linux Migrate KernelRollback                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:45Z`                               |
| Updated @ | `2026-12-07T03:56:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/950) |

-----

# 内核升级回滚

升级内核后出现无法启动、驱动失效、性能退化时，需要能快速**回退到旧内核**。原则：升级前保留至少一个已验证可用的旧内核，并设置好 GRUB
菜单可进入。

## 升级前准备

``` bash
uname -r ; dpkg -l 'linux-image*' | grep ^ii         # Debian/Ubuntu
rpm -q kernel ; sudo dnf install --setopt=installonly_limit=3 ...   # RHEL 保留 3 个
sudo cp /boot/grub/grub.cfg /boot/grub/grub.cfg.bak
```

  - 确认 `/boot` 空间足够，保留旧 `vmlinuz`、`initramfs`。
  - 外部模块（DKMS、NVIDIA）会在新内核重新编译，先确认能编译通过。

## 回退方法

| 场景            | 做法                                                                            |
| ------------- | ----------------------------------------------------------------------------- |
| 能进入 GRUB 菜单   | 开机时按住 Shift/Esc，选 *Advanced options* 的旧内核                                     |
| 想默认使用旧内核（一次性） | `grub-reboot "1>2"` 仅下一次启动生效                                                  |
| 永久默认旧内核       | 设置 `GRUB_DEFAULT`，`update-grub`；RHEL：`grubby --set-default /boot/vmlinuz-旧版本` |
| 回退后移除坏内核      | `apt remove linux-image-新版本`、`dnf remove kernel-core-新版本`                     |
| 禁止自动升级内核      | `apt-mark hold linux-image-generic`、`dnf versionlock`                         |

``` bash
# RHEL 系
sudo grubby --info=ALL | grep -E '^(index|kernel)'
sudo grubby --set-default-index=1
# Debian 系：查看菜单项
grep -E "menuentry |submenu " /boot/grub/grub.cfg | cut -d"'" -f2
```

## 无法启动时

1.  从旧内核或 Live USB 启动；
2.  通过 chroot 修复，见
    [启动救援案例](0696_Linux_Perf_CaseBootRescue.md)、[initramfs](0361_Linux_Boot_initramfs.md)；
3.  重新生成 initramfs：`update-initramfs -u -k 版本`、`dracut -f`；
4.  查看日志：`journalctl -b -1`（上一次启动）。

## 云主机与虚拟机

  - 提前做快照；
  - 云厂商提供串口控制台，可进入 GRUB 选择旧内核。

## Reference

  - GRUB 手册、发行版内核管理文档
