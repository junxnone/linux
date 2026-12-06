-----

| Title     | Linux Distro openSUSE                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:42Z`                               |
| Updated @ | `2026-12-06T02:43:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/479) |

-----

# openSUSE

openSUSE 是源自德国 SUSE 的社区发行版，以 **YaST 配置工具**、**zypper 包管理**、**Btrfs +
Snapper 快照回滚**著称。它有两条主线：**Leap**（稳定，与 SUSE Linux Enterprise 同源）和
**Tumbleweed**（滚动更新）。

## 版本

| 版本           | 特点                 | 适用     |
| ------------ | ------------------ | ------ |
| Leap         | 固定发布，稳定            | 桌面、服务器 |
| Tumbleweed   | 滚动更新，经 openQA 自动测试 | 开发者、尝鲜 |
| MicroOS      | 不可变系统，事务更新         | 容器主机   |
| Aeon / Kalpa | 面向桌面的不可变系统         | 桌面     |

## 特色

  - **YaST**：图形/终端的统一系统管理工具（分区、网络、服务）。
  - **Snapper + Btrfs**：每次软件更新前后自动快照，可启动时回滚。
  - **OBS（Open Build Service）**：跨发行版的构建平台。
  - 默认 KDE，也提供 GNOME 等。

## 常用命令

``` bash
sudo zypper refresh
sudo zypper install nginx
sudo zypper update          # Leap 升级
sudo zypper dup             # Tumbleweed 发行版升级
zypper search -s vim
sudo snapper list           # 查看快照
```

## 与其它发行版对比

包格式为 rpm，与 RedHat 系类似，但包管理器是 zypper，依赖解析使用 libsolv。Snapper 回滚是它区别于
Debian 系的主要优势。

## Reference

  - [openSUSE 官网](https://www.opensuse.org/)
  - [openSUSE 文档](https://doc.opensuse.org/)
