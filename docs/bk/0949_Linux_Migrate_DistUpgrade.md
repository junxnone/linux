-----

| Title     | Linux Migrate DistUpgrade                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:38Z`                               |
| Updated @ | `2026-12-07T03:56:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/949) |

-----

# 发行版大版本升级

大版本升级（如 Ubuntu 20.04 → 22.04，RHEL 8 → 9）风险比日常更新高：内核、glibc、Python、systemd
版本都会变化。原则是**先备份、先演练、可回滚**。

## 通用流程

1.  **备份与快照**：整机快照/LVM 快照，数据另备份，见 [3-2-1
    备份](0609_Linux_Backup_321Rule.md)。
2.  **阅读发行说明**：弃用的软件、配置文件格式变更。
3.  **在克隆机演练**，记录耗时与问题。
4.  保证有带外访问（IPMI/串口/云控制台），因为升级中可能断网。
5.  完整更新当前版本 → 重启 → 再升级。

## Ubuntu / Debian

``` bash
sudo apt update && sudo apt full-upgrade -y && sudo reboot
sudo apt install update-manager-core
sudo do-release-upgrade                 # Ubuntu；LTS 到 LTS 需等 .1 版本才提示
# Debian：修改 /etc/apt/sources.list 的代号，再
sudo apt update && sudo apt upgrade --without-new-pkgs && sudo apt full-upgrade
```

## RHEL 系

``` bash
sudo dnf install leapp leapp-upgrade-el8toel9
sudo leapp preupgrade                   # 生成报告 /var/log/leapp/leapp-report.txt
sudo leapp upgrade && sudo reboot
```

CentOS 7/8 的替代路径：ELevate（迁移到 AlmaLinux/Rocky）。

## 升级后检查

| 项    | 命令                                                                    |
| ---- | --------------------------------------------------------------------- |
| 残留旧包 | `apt autoremove`、`dnf list extras`、\`rpm -qa                          |
| 服务状态 | `systemctl --failed`                                                  |
| 配置冲突 | `find /etc -name '*.dpkg-new' -o -name '*.rpmnew'`，合并差异               |
| 内核   | `uname -r`，旧内核保留以便回滚，见 [内核升级回滚](0950_Linux_Migrate_KernelRollback.md) |
| 第三方源 | 重新启用并确认兼容                                                             |

## 回滚

没有可靠的“降级”，回滚靠快照/备份恢复，因此第 1 步不可省略。

## Reference

  - Ubuntu、RHEL 官方升级指南
