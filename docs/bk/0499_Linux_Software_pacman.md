-----

| Title     | Linux Software pacman                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:00Z`                               |
| Updated @ | `2026-12-06T02:51:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/499) |

-----

# pacman

pacman 是 Arch Linux
及其衍生（Manjaro、EndeavourOS）的包管理器。它用一个二进制格式（`.pkg.tar.zst`）与一个同步数据库实现安装、升级、依赖解析。发行版见
[Arch Linux](0478_Linux_Distro_Arch.md)。

## 操作类型

pacman 用大写字母表示"操作"，小写字母是"修饰"：

| 操作   | 含义             | 例                            |
| ---- | -------------- | ---------------------------- |
| `-S` | Sync 同步（仓库）    | `pacman -S vim`              |
| `-R` | Remove 卸载      | `pacman -Rns vim`            |
| `-Q` | Query 已安装      | `pacman -Qi vim`             |
| `-F` | File 查文件属于哪个包  | `pacman -F bin/ls`           |
| `-U` | Upgrade 安装本地包  | `pacman -U x.pkg.tar.zst`    |
| `-D` | Database 数据库操作 | `pacman -D --asexplicit pkg` |

## 常用命令

``` bash
sudo pacman -Syu                    # 同步并全部升级（最重要）
sudo pacman -S git
sudo pacman -Rns pkg                # 连配置与无用依赖一起删
pacman -Ss keyword                  # 搜索仓库
pacman -Qs keyword                  # 搜索已装
pacman -Qi pkg / -Ql pkg            # 信息 / 文件列表
pacman -Qo /usr/bin/ls              # 文件属于哪个包
pacman -Qdt                         # 孤儿依赖
sudo pacman -Sc                     # 清理旧缓存
```

## 配置与仓库

``` text
# /etc/pacman.conf
[options]
ParallelDownloads = 5
Color
[core]
Include = /etc/pacman.d/mirrorlist
[extra]
Include = /etc/pacman.d/mirrorlist
```

镜像列表 `/etc/pacman.d/mirrorlist` 可用 `reflector` 自动排序；国内源见
[国内镜像源配置](0484_Linux_Install_Mirror.md)。

## 升级流程

``` mermaid
flowchart LR
    A["pacman -Syu"] --> B["同步仓库数据库"]
    B --> C["解析依赖与冲突"]
    C --> D["下载并校验签名"]
    D --> E["事务安装 运行 hooks"]
```

图中：`-y` 刷新数据库，`-u` 升级；整个安装是一个事务，失败会回滚。**不要只执行 `-Sy`
再装单个包**（部分升级），会造成库不一致。

## 注意

  - 签名出错时更新 `archlinux-keyring`。
  - 锁文件 `/var/lib/pacman/db.lck` 残留时确认无 pacman 进程再删。
  - AUR 包用 `makepkg -si` 或 `yay`。

## Reference

  - [ArchWiki pacman](https://wiki.archlinux.org/title/Pacman)
