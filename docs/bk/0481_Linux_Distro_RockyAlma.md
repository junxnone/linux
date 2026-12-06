-----

| Title     | Linux Distro RockyAlma                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:56Z`                               |
| Updated @ | `2026-12-06T02:44:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/481) |

-----

# Rocky Linux 与 AlmaLinux

2020 年 CentOS 宣布转向 CentOS Stream（滚动的 RHEL 上游），传统的 CentOS 8
提前终止。社区因此创建了两个**与 RHEL 二进制兼容的免费替代品**：**Rocky
Linux**（CentOS 联合创始人发起）和 **AlmaLinux**（CloudLinux 发起）。原有的 CentOS 见
[CentOS](0107_Desktop_CentOS.md)。

## 背景脉络

``` mermaid
flowchart LR
    A["RHEL 源码"] --> B["CentOS 8 2021 提前 EOL"]
    A --> R["Rocky Linux"]
    A --> L["AlmaLinux"]
    A --> S["CentOS Stream 上游滚动"]
```

图中：Rocky、Alma 都从 RHEL 源码重新构建，目标是**重建 CentOS 曾经的角色**；CentOS Stream 位于
RHEL 的上游，而非下游。

## 差异

| 项目   | Rocky Linux     | AlmaLinux        |
| ---- | --------------- | ---------------- |
| 发起者  | Gregory Kurtzer | CloudLinux       |
| 治理   | RESF 基金会        | AlmaLinux OS 基金会 |
| 兼容策略 | 严格 1:1          | 2023 起转向 ABI 兼容  |
| 支持期  | 每个大版本约 10 年     | 同                |

两者对用户几乎透明，选择多出于生态和偏好。

## 使用

``` bash
cat /etc/os-release
sudo dnf install epel-release     # 启用 EPEL 扩展仓库
sudo dnf update
# 从 CentOS 8 迁移
sudo ./migrate2rocky.sh -r
```

包管理见 [yum 与 dnf](0207_Tools_OS_yum_dnf.md)；与上游的关系见 [Fedora 与
RHEL](0477_Linux_Distro_Fedora.md)。

## Reference

  - [Rocky Linux](https://rockylinux.org/)
  - [AlmaLinux](https://almalinux.org/)
