-----

| Title     | Linux Distro Arch                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:35Z`                               |
| Updated @ | `2026-12-06T02:43:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/478) |

-----

# Arch Linux

Arch Linux 是**滚动发布**、遵循 KISS 原则的极简发行版：只提供最小基础系统，用户亲手配置其余部分。它以 `pacman`
包管理器和详尽的 ArchWiki 闻名，适合想深入理解系统的用户。

## 特点

  - **滚动更新**：没有大版本，`pacman -Syu` 始终保持最新。
  - **最小安装**：基础系统不含桌面和多余服务。
  - **AUR**（Arch User Repository）：社区维护的海量构建脚本。
  - **ArchWiki**：Linux 领域最好的文档之一，对其它发行版同样有用。

## 安装流程概览

``` mermaid
flowchart TD
    A["制作启动盘 刷 ISO"] --> B["联网 timedatectl 分区"]
    B --> C["mkfs 挂载 pacstrap 安装 base"]
    C --> D["genfstab chroot 配置时区 locale 主机名"]
    D --> E["设置 root 密码 安装引导 GRUB"]
    E --> F["重启 安装桌面与软件"]
```

图中每个方框是一个阶段；官方提供的 `archinstall` 脚本可自动完成大部分步骤。

## 常用命令

``` bash
sudo pacman -Syu              # 同步并升级全部
sudo pacman -S vim            # 安装
sudo pacman -Rns vim          # 卸载并删除依赖与配置
pacman -Qs keyword            # 查询已装
pacman -Ql pkg                # 查看包文件
```

AUR 助手（如 `yay`）的使用：

``` bash
yay -S visual-studio-code-bin
```

## 注意事项

  - 升级前阅读 [Arch News](https://archlinux.org/news/)，避免手工干预类变更。
  - 不要只更新部分包（partial upgrade）。
  - 内核可用 `linux-lts` 作备选。

## Reference

  - [ArchWiki](https://wiki.archlinux.org/)
  - [Arch Linux 官网](https://archlinux.org/)
