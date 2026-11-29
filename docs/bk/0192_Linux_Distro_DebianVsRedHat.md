-----

| Title     | Linux Distro DebianVsRedHat                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:05Z`                               |
| Updated @ | `2026-11-29T16:04:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/192) |

-----

# Debian 与 RedHat

Linux 发行版有两大主流家族：**Debian 系**（Debian、Ubuntu、Mint、Kali）和 **RedHat
系**（RHEL、Fedora、CentOS、Rocky、Alma）。两者在包管理、配置位置和发布策略上有系统性的差异。总体介绍见
[发行版](0191_Linux_Distro.md)。

## 对照表

| 维度     | Debian 系                                         | RedHat 系                                       |
| ------ | ------------------------------------------------ | ---------------------------------------------- |
| 包格式    | `.deb`                                           | `.rpm`                                         |
| 底层包工具  | `dpkg`                                           | `rpm`                                          |
| 高层包管理  | `apt`、`apt-get`                                  | `dnf`（旧 `yum`）                                 |
| 软件源配置  | `/etc/apt/sources.list(.d/)`                     | `/etc/yum.repos.d/*.repo`                      |
| 网络配置   | netplan、`/etc/network/interfaces`、NetworkManager | NetworkManager（`nmcli`、`/etc/NetworkManager/`） |
| 默认防火墙  | ufw（前端）+ iptables/nftables                       | firewalld（前端）+ nftables                        |
| 强制访问控制 | AppArmor                                         | SELinux                                        |
| 管理员组   | `sudo` 组                                         | `wheel` 组                                      |
| 服务管理   | systemd                                          | systemd                                        |
| 代表企业版  | Ubuntu LTS                                       | RHEL                                           |

表后说明：两个家族都使用 systemd 管理服务，所以服务相关命令（见
[systemctl](0186_Tools_OS_systemctl.md)）基本一致；差别主要集中在包和配置。

## 常用命令对照

| 目的       | Debian 系              | RedHat 系              |
| -------- | --------------------- | --------------------- |
| 刷新软件列表   | `apt update`          | `dnf makecache`       |
| 安装       | `apt install pkg`     | `dnf install pkg`     |
| 升级所有     | `apt upgrade`         | `dnf upgrade`         |
| 卸载       | `apt remove pkg`      | `dnf remove pkg`      |
| 搜索       | `apt search kw`       | `dnf search kw`       |
| 查看包信息    | `apt show pkg`        | `dnf info pkg`        |
| 查看已安装    | `dpkg -l`             | `rpm -qa`             |
| 某文件属于哪个包 | `dpkg -S /path`       | `rpm -qf /path`       |
| 列出包内文件   | `dpkg -L pkg`         | `rpm -ql pkg`         |
| 安装本地包    | `apt install ./a.deb` | `dnf install ./a.rpm` |

表后说明：`apt` 与 `dnf` 都会自动解决依赖；`dpkg` 与 `rpm` 只处理单个包，不会自动拉依赖。详见 [APT
包管理](0015_Ubuntu_APT.md)、[dpkg](0206_Tools_OS_dpkg.md)、[yum 与
dnf](0207_Tools_OS_yum_dnf.md)。

## 包名差异

同一个软件在两个家族中的包名常常不同，尤其是开发包：

| 软件          | Debian 系          | RedHat 系                                   |
| ----------- | ----------------- | ------------------------------------------ |
| Apache      | `apache2`         | `httpd`                                    |
| 开发头文件后缀     | `libxxx-dev`      | `xxx-devel`                                |
| 编译工具集       | `build-essential` | `gcc gcc-c++ make`（或组 `Development Tools`） |
| Python3 pip | `python3-pip`     | `python3-pip`                              |

## 发布与支持策略

  - Debian：Stable / Testing / Unstable 三条线，Stable 软件偏旧但稳定。Ubuntu 每 6
    个月一个版本，每 2 年一个 LTS。
  - RedHat：Fedora 是上游试验场，RHEL 取其快照做成商业稳定版，Rocky / Alma 是 RHEL
    的免费兼容重构版。CentOS 经典版已于 2024 年停止维护，现为 CentOS
    Stream（RHEL 的上游滚动预览）。

## 选择建议

  - 以桌面和快速上手为主：Debian 系资料多、软件更新快。
  - 需要对接企业软件、认证和合规：RedHat 系是常见要求。
  - 无论选哪个，核心概念（权限、systemd、网络、日志）是通用的。

## 相关文章

  - [Ubuntu](0120_Ubuntu.md)、[CentOS](0107_Desktop_CentOS.md)
  - [APT 源](0119_Ubuntu_APT_Source.md)
  - [发行版](0191_Linux_Distro.md)
