-----

| Title     | Linux Basic ConfigFiles                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:44Z`                               |
| Updated @ | `2026-12-06T02:47:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/490) |

-----

# 常用目录与配置文件速查

目录含义见 [目录结构 FHS](0199_Linux_FHS.md)。这里按"场景"汇总最常需要修改或查看的路径，排错时先翻这张表。

## 系统与用户

| 路径                                              | 用途                                              |
| ----------------------------------------------- | ----------------------------------------------- |
| `/etc/os-release`                               | 发行版信息                                           |
| `/etc/passwd` `/etc/shadow` `/etc/group`        | 账号、密码哈希、组                                       |
| `/etc/sudoers` `/etc/sudoers.d/`                | sudo 权限                                         |
| `/etc/fstab`                                    | 开机挂载                                            |
| `/etc/hosts` `/etc/resolv.conf` `/etc/hostname` | 主机解析                                            |
| `/etc/environment` `/etc/profile` `~/.bashrc`   | 环境变量与 Shell 配置，见 [bashrc](0102_Linux_bashrc.md) |
| `/etc/crontab` `/var/spool/cron/`               | 定时任务                                            |
| `/etc/ssh/sshd_config` `~/.ssh/`                | ssh 服务端与客户端                                     |

## 服务与启动

| 路径                                        | 用途          |
| ----------------------------------------- | ----------- |
| `/etc/systemd/system/`                    | 自定义 unit    |
| `/lib/systemd/system/`                    | 软件包提供的 unit |
| `/etc/default/grub` `/boot/grub/grub.cfg` | 引导配置        |
| `/etc/sysctl.conf` `/etc/sysctl.d/`       | 内核参数        |
| `/etc/modprobe.d/` `/etc/modules-load.d/` | 模块黑名单与自动加载  |
| `/etc/udev/rules.d/`                      | 设备规则        |

## 日志与运行状态

| 路径                                    | 用途                                                  |
| ------------------------------------- | --------------------------------------------------- |
| `/var/log/syslog` `/var/log/messages` | 系统日志                                                |
| `/var/log/auth.log` `/var/log/secure` | 登录与认证                                               |
| `/var/log/dmesg` `journalctl`         | 内核与启动日志                                             |
| `/proc/` `/sys/`                      | 内核运行信息，见 [proc 与 sys](0358_Linux_Kernel_ProcSys.md) |
| `/run/`                               | 运行时数据（pid、socket）                                   |
| `/tmp/` `/var/tmp/`                   | 临时文件                                                |

## 软件相关

| 路径                             | 用途         |
| ------------------------------ | ---------- |
| `/etc/apt/`                    | APT 配置     |
| `/etc/yum.repos.d/`            | yum 仓库     |
| `/usr/local/`                  | 手工安装软件     |
| `/opt/`                        | 第三方独立软件    |
| `~/.config/` `~/.local/share/` | 用户级应用配置与数据 |

## 技巧

``` bash
ls -la /etc/ssh/                         # 找配置文件
dpkg -S /etc/ssh/sshd_config             # 属于哪个包
find /etc -name '*.conf' -mtime -1       # 最近改动的配置
diff /etc/ssh/sshd_config /usr/share/openssh/sshd_config  # 对照默认值
```

修改任何系统配置前先 `cp file file.bak`。

## Reference

  - [Filesystem Hierarchy
    Standard](https://refspecs.linuxfoundation.org/fhs.shtml)
