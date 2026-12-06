-----

| Title     | Linux Distro Fedora                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:28Z`                               |
| Updated @ | `2026-12-06T02:44:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/477) |

-----

# Fedora 与 RHEL

Fedora 是 Red Hat 赞助的社区发行版，主打**较新的软件与技术前瞻**；RHEL（Red Hat Enterprise
Linux）是基于 Fedora 技术沉淀出的**商业企业发行版**，强调稳定与长期支持。两者属于 RedHat 系，包管理使用
`rpm`/`dnf`，对比见 [Debian 系与 RedHat
系的区别](0192_Linux_Distro_DebianVsRedHat.md)。

## 上下游关系

``` mermaid
flowchart LR
    F["Fedora 上游 约每 6 个月发布"] --> C["CentOS Stream 中游"]
    C --> R["RHEL 下游 约 10 年支持"]
    R --> RB["Rocky Linux AlmaLinux 下游重建"]
```

图中：

  - Fedora 是新特性的试验场；稳定后进入 CentOS Stream，再成为 RHEL 的下一个小版本。
  - Rocky、Alma 是从 RHEL 源码重建的免费兼容发行版，见 [Rocky Linux 与
    AlmaLinux](0481_Linux_Distro_RockyAlma.md)。

## 主要差异

| 项目   | Fedora    | RHEL               |
| ---- | --------- | ------------------ |
| 发布周期 | 约 6 个月    | 大版本约 3 年，小版本约 6 个月 |
| 支持期  | 约 13 个月   | 最长 10 年            |
| 软件新旧 | 非常新       | 保守稳定               |
| 费用   | 免费        | 订阅（个人开发者有免费额度）     |
| 适合   | 桌面、开发者、尝鲜 | 服务器、生产环境           |

## 常用命令

``` bash
sudo dnf install httpd        # 安装软件
sudo dnf upgrade --refresh    # 升级
dnf search nginx
sudo dnf system-upgrade download --releasever=41   # Fedora 大版本升级
cat /etc/redhat-release
```

`dnf` 的详细用法见 [yum 与 dnf](0207_Tools_OS_yum_dnf.md)。

## 特色技术

  - **SELinux** 默认开启，见 [SELinux 与 AppArmor](0288_Security_SELinux.md)。
  - **firewalld** 作为默认防火墙前端。
  - **Btrfs** 为 Fedora Workstation 默认文件系统。
  - **Cockpit** Web 管理界面。

## Reference

  - [Fedora 官网](https://fedoraproject.org/)
  - [Red Hat Enterprise
    Linux](https://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)
