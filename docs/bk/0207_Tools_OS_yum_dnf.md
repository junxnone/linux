-----

| Title     | Tools OS yum dnf                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:09:05Z`                               |
| Updated @ | `2026-11-29T16:09:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/207) |

-----

# yum 与 dnf

yum 和 dnf 是 RedHat 系（RHEL、CentOS、Fedora、Rocky、Alma）的高层包管理器，作用相当于 Debian
系的 apt：从软件仓库下载 `.rpm` 包并自动解决依赖。**dnf 是 yum 的继任者**（Fedora 22 起、RHEL 8
起默认），`yum` 命令在新系统中通常只是指向 dnf 的别名，命令用法基本兼容。

## 与 rpm 的关系

| 工具            | 层级 | 能力                    |
| ------------- | -- | --------------------- |
| `rpm`         | 底层 | 安装/卸载/查询单个包，不处理依赖、不联网 |
| `yum` / `dnf` | 高层 | 联网、解析依赖、管理仓库、事务和回滚    |

## 常用命令

``` bash
sudo dnf install nginx              # 安装
sudo dnf install ./pkg.rpm          # 安装本地 rpm，自动处理依赖
sudo dnf remove nginx               # 卸载
sudo dnf upgrade                    # 升级所有包（yum update 同义）
sudo dnf upgrade nginx              # 升级单个包
sudo dnf downgrade nginx            # 降级
sudo dnf reinstall nginx            # 重装
sudo dnf autoremove                 # 清理不再需要的依赖
sudo dnf clean all                  # 清理缓存
sudo dnf makecache                  # 重建元数据缓存
```

## 查询

``` bash
dnf search keyword                  # 搜索包
dnf info nginx                      # 包详细信息
dnf list installed                  # 已安装
dnf list available | grep nginx     # 可安装
dnf provides /usr/bin/dig           # 哪个包提供这个文件（未安装也可查）
dnf repoquery --requires nginx      # 依赖
rpm -qa | grep nginx                # rpm 查询已安装
rpm -ql nginx                       # 包内文件
rpm -qf /etc/nginx/nginx.conf       # 文件属于哪个包
```

## 包组

``` bash
dnf group list                          # 列出包组
sudo dnf group install "Development Tools"   # 安装一组包，如开发工具集
```

## 软件仓库

仓库配置位于 `/etc/yum.repos.d/*.repo`：

``` ini
[epel]
name=Extra Packages for Enterprise Linux
baseurl=https://download.example.com/epel/$releasever/$basearch/
enabled=1
gpgcheck=1
gpgkey=https://download.example.com/RPM-GPG-KEY-EPEL
```

其中：

  - `[epel]`：仓库 ID，在命令中引用。
  - `baseurl`（或 `mirrorlist`、`metalink`）：仓库地址；`$releasever`
    为系统版本，`$basearch` 为架构，会自动替换。
  - `enabled`：1 启用，0 禁用。
  - `gpgcheck` / `gpgkey`：是否校验包签名及公钥位置，**不建议关闭**。

<!-- end list -->

``` bash
dnf repolist                            # 列出已启用的仓库
sudo dnf config-manager --set-enabled crb
sudo dnf install epel-release           # 启用 EPEL 额外软件仓库
dnf --enablerepo=epel install htop      # 临时启用某个仓库
```

## 事务历史与回滚

dnf 记录每一次操作，可以查看甚至回滚：

``` bash
dnf history                             # 历史列表
dnf history info 12                     # 查看第 12 次事务详情
sudo dnf history undo 12                # 撤销第 12 次事务
```

## 锁定版本

``` bash
sudo dnf install 'dnf-command(versionlock)'
sudo dnf versionlock add kernel         # 锁定
dnf versionlock list
```

## 与 apt 命令对照

| 目的      | apt              | dnf                        |
| ------- | ---------------- | -------------------------- |
| 刷新索引    | `apt update`     | `dnf makecache`（升级时自动刷新）   |
| 升级全部    | `apt upgrade`    | `dnf upgrade`              |
| 安装      | `apt install`    | `dnf install`              |
| 卸载并清配置  | `apt purge`      | `dnf remove`（配置文件处理方式不同）   |
| 自动清理    | `apt autoremove` | `dnf autoremove`           |
| 搜索      | `apt search`     | `dnf search`               |
| 文件属于哪个包 | `dpkg -S`        | `dnf provides` / `rpm -qf` |

## 常见问题

1.  **`Error: Failed to download metadata for repo`**：网络或镜像问题，检查
    DNS、代理（`/etc/dnf/dnf.conf` 中 `proxy=`）与仓库地址。
2.  **GPG 校验失败**：导入对应公钥 `sudo rpm --import <key>`。
3.  **依赖冲突**：可用 `--allowerasing` 允许替换冲突包，但先看清会删除什么。
4.  **CentOS 8 仓库失效**：CentOS 8 已停止维护，需迁移到 Rocky/Alma/CentOS Stream，见
    [Debian 与 RedHat](0192_Linux_Distro_DebianVsRedHat.md)。

## 相关文章

  - [dpkg](0206_Tools_OS_dpkg.md)、[APT 包管理](0015_Ubuntu_APT.md)
  - [CentOS](0107_Desktop_CentOS.md)
  - [源码编译](0208_Linux_Build_Source.md)
