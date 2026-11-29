-----

| Title     | Linux FHS                                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:40Z`                               |
| Updated @ | `2026-11-29T16:04:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/199) |

-----

# FHS

FHS（Filesystem Hierarchy Standard，文件系统层次标准）规定了 Linux
根目录下各目录的用途，使不同发行版有一致的目录结构。Linux
里一切都从根目录 `/` 开始，没有 Windows 那样的盘符。

## 目录树

``` mermaid
flowchart TD
    R["/"] --> bin["/bin 基本命令"]
    R --> boot["/boot 内核与引导文件"]
    R --> dev["/dev 设备文件"]
    R --> etc["/etc 配置文件"]
    R --> home["/home 用户家目录"]
    R --> lib["/lib 系统库"]
    R --> proc["/proc 进程与内核信息 虚拟"]
    R --> sys["/sys 设备与驱动信息 虚拟"]
    R --> tmp["/tmp 临时文件"]
    R --> usr["/usr 用户态程序与库"]
    R --> var["/var 可变数据：日志、缓存"]
    R --> opt["/opt 第三方软件"]
    R --> mnt["/mnt /media 挂载点"]
    R --> root["/root root 的家目录"]
```

图中：

  - 每个方框是 `/` 下的一级目录，括号说明其职责。
  - `/proc`、`/sys` 是虚拟文件系统，不占磁盘，内容由内核实时生成，见 [proc 与 sys
    文件系统](0358_Linux_Kernel_ProcSys.md)。
  - 关键结论：配置在 `/etc`，数据在 `/var`，程序在 `/usr`，用户文件在 `/home`。

## 一级目录详解

| 目录              | 用途                | 说明                                     |
| --------------- | ----------------- | -------------------------------------- |
| `/bin` `/sbin`  | 基本命令、系统管理命令       | 现代发行版多为指向 `/usr/bin`、`/usr/sbin` 的符号链接 |
| `/boot`         | 内核、initramfs、GRUB | 常单独分区                                  |
| `/dev`          | 设备文件              | `sda`、`tty`、`null` 等                   |
| `/etc`          | 系统和软件的配置文件        | 文本为主，如 `/etc/passwd`、`/etc/fstab`      |
| `/home`         | 普通用户家目录           | `/home/alice`                          |
| `/lib` `/lib64` | 共享库               | 常链接到 `/usr/lib`                        |
| `/media` `/mnt` | 可移动介质和临时挂载点       | U 盘自动挂载到 `/media/user/`                |
| `/opt`          | 独立的第三方软件包         | 如 `/opt/google/chrome`                 |
| `/proc`         | 进程与内核运行信息         | `/proc/cpuinfo`、`/proc/<pid>/`         |
| `/root`         | root 的家目录         | 不在 `/home` 下                           |
| `/run`          | 运行时数据             | pid 文件、socket，重启清空                     |
| `/srv`          | 服务对外提供的数据         | 如网站、FTP 内容                             |
| `/sys`          | 内核对象导出            | 设备、驱动信息                                |
| `/tmp`          | 临时文件              | 任何人可写，重启（或定期）清理                        |
| `/usr`          | 用户态程序、库、文档        | `/usr/bin`、`/usr/lib`、`/usr/share`     |
| `/var`          | 运行中变化的数据          | `/var/log`、`/var/cache`、`/var/lib`     |

## /usr 与 /usr/local

| 路径           | 内容                                            |
| ------------ | --------------------------------------------- |
| `/usr/bin`   | 发行版包安装的命令                                     |
| `/usr/lib`   | 库文件                                           |
| `/usr/share` | 与架构无关的数据：文档、图标                                |
| `/usr/local` | **管理员手动安装**的软件，如 `make install` 默认前缀，避免与包管理冲突 |

自己编译的软件放 `/usr/local`，参见 [源码编译](0208_Linux_Build_Source.md)。

## 常见位置速查

| 要找的东西   | 位置                                                           |
| ------- | ------------------------------------------------------------ |
| 用户账户    | `/etc/passwd`、`/etc/shadow`，见 [用户管理](0104_Ubuntu_UserAdd.md) |
| 挂载配置    | `/etc/fstab`                                                 |
| 网络和主机名  | `/etc/hostname`、`/etc/hosts`                                 |
| 软件源     | `/etc/apt/`，见 [APT 源](0119_Ubuntu_APT_Source.md)             |
| 系统日志    | `/var/log/`，见 [系统 log](0127_Tools_OS_log.md)                 |
| 服务 unit | `/etc/systemd/system/`、`/usr/lib/systemd/system/`            |
| 命令搜索路径  | 环境变量 `PATH`，见 [环境变量与 PATH](0202_Tools_Shell_Env.md)          |

## 常用命令

``` bash
ls /                  # 查看根目录
df -h                 # 各挂载点用量
findmnt               # 挂载树
man hier              # 官方对目录层次的说明
```

## 相关文章

  - [File System](0064_FileSystem.md)
  - [格式化与文件系统类型](0081_FileSystem_Format.md)
  - [路径与当前目录](0200_Linux_Path.md)
  - [tree](0035_Tools_File_tree.md)
