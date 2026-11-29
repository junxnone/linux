-----

| Title     | Linux Distro                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:00Z`                               |
| Updated @ | `2026-11-29T16:04:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/191) |

-----

# 发行版

严格来说，Linux 只是一个**内核**。我们日常说的"装了
Linux"，指的是安装了某个**发行版**（distribution）：内核加上一整套用户态软件、包管理器和默认配置。

## 内核与发行版的关系

下图展示一个典型发行版的组成层次。

``` mermaid
flowchart TB
    A["应用软件：浏览器、办公、开发工具"] --> B["桌面环境 / 服务软件：GNOME、KDE、nginx"]
    B --> C["系统库与 Shell：glibc、bash、coreutils"]
    C --> D["初始化系统与服务管理：systemd"]
    D --> E["包管理器：apt、dnf、pacman"]
    E --> F["Linux 内核"]
    F --> G[硬件]
```

图中：

  - 最底层的 Linux 内核直接管理 CPU、内存、设备和进程，对上提供系统调用，参见 [Kernel
    概览](0013_Linux_Kernel.md)。
  - 内核之上的 C 库、Shell、基础命令（常称 GNU 工具链）、init 系统是各发行版共用的"用户态基础"。
  - 包管理器与软件仓库是发行版的核心差异之一：决定怎么装、怎么升级、软件版本多新。
  - 关键结论：**发行版 = 内核 + 用户态软件 + 包管理 + 默认配置 +
    发布策略**，不同发行版可以使用同一个内核版本，却是完全不同的体验。

## 发行版之间的差异点

| 维度      | 说明               | 举例                               |
| ------- | ---------------- | -------------------------------- |
| 包格式与包管理 | 软件包的打包格式和管理工具    | `.deb` + apt；`.rpm` + dnf；pacman |
| 发布模式    | 固定发布（定期大版本）或滚动发布 | Ubuntu 固定；Arch 滚动                |
| 软件新旧    | 偏稳定（旧而稳）或偏新      | Debian Stable 稳；Fedora 新         |
| 默认桌面    | 默认桌面环境与外观        | GNOME、KDE、Xfce                   |
| 支持周期    | 官方安全更新年限         | Ubuntu LTS 5 年（可延长）、RHEL 10 年    |
| 面向对象    | 桌面、服务器、嵌入式、安全测试  | Ubuntu、RHEL、Yocto、Kali           |

表后说明：LTS 为 Long Term Support（长期支持版）。以上数字是常见的官方策略，具体以发行版官网为准。

## 主流发行版家族

``` mermaid
flowchart LR
    Debian --> Ubuntu --> Mint[Linux Mint]
    Debian --> Kali
    RHEL --> CentOS[CentOS Stream]
    RHEL --> Rocky[Rocky / Alma]
    Fedora --> RHEL
    Arch --> Manjaro
    SUSE[SUSE] --> openSUSE
```

图中：

  - 箭头从"上游"指向"下游"（派生关系）；例如 Ubuntu 基于 Debian，RHEL 的上游是 Fedora。
  - 同一家族共用包格式与管理工具，所以学会 apt 就能很快上手 Debian 系的所有发行版。
  - Debian 系与 RedHat 系的具体差异见 [Debian 与
    RedHat](0192_Linux_Distro_DebianVsRedHat.md)。

## 选型建议

| 场景         | 推荐                                             |
| ---------- | ---------------------------------------------- |
| 个人桌面、入门    | [Ubuntu](0120_Ubuntu.md)、Linux Mint、Fedora     |
| 服务器、需要长期稳定 | Debian Stable、Ubuntu LTS、Rocky/Alma（RHEL 兼容）   |
| 想学底层、DIY   | Arch、Gentoo                                    |
| 嵌入式定制      | Yocto、Buildroot，见 [Yocto](0084_Linux_Yocto.md) |
| 与公司环境一致    | 跟团队统一，避免不必要的差异                                 |

## 如何查看当前发行版

``` bash
cat /etc/os-release       # 发行版名称、版本，最通用
lsb_release -a            # 需要 lsb-release 包
uname -r                  # 内核版本
hostnamectl               # 汇总：系统、内核、架构
```

## 相关文章

  - [Linux 概览](0001_Linux.md)
  - [Linux 历史](0113_Linux_History.md)
  - [Ubuntu](0120_Ubuntu.md)、[CentOS](0107_Desktop_CentOS.md)
  - [开源协议 GPL](0193_Linux_License_GPL.md)
