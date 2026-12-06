-----

| Title     | Linux Basic Glossary                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:15Z`                               |
| Updated @ | `2026-12-06T02:43:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/475) |

-----

# Linux 常用术语

学 Linux 时最常碰到的名词集中整理，便于查阅。更完整的版本见 RoadMap 中的"术语表"。

## 系统与内核

| 术语               | 说明                                                                     |
| ---------------- | ---------------------------------------------------------------------- |
| Kernel 内核        | 操作系统核心，管理 CPU、内存、设备、进程，见 [Kernel 概览](0013_Linux_Kernel.md)             |
| Distribution 发行版 | 内核 + 工具链 + 包管理 + 默认配置，如 Ubuntu、Fedora                                  |
| Shell            | 命令解释器，如 bash、zsh                                                       |
| Terminal 终端      | 提供输入输出的窗口程序，与 Shell 不同，见 [终端与 Shell 的区别](0198_Tools_Shell_Terminal.md) |
| Daemon 守护进程      | 后台长期运行的服务进程，名字常以 d 结尾（sshd）                                            |
| systemd          | 现代 Linux 的 init 与服务管理器                                                 |
| Root             | 超级用户（UID 0）                                                            |
| FHS              | 文件系统层次标准，见 [目录结构 FHS](0199_Linux_FHS.md)                               |

表中左列为术语，右列为简要解释。

## 文件与权限

| 术语        | 说明                                                |
| --------- | ------------------------------------------------- |
| inode     | 存储文件元数据的结构（权限、大小、块位置）                             |
| 软链接/硬链接   | 指向路径 / 指向 inode 的链接，见 [ln](0033_Tools_File_ln.md) |
| fd 文件描述符  | 进程打开文件的整数句柄                                       |
| rwx       | 读写执行权限，见 [权限位](0184_Linux_Permission.md)          |
| SUID/SGID | 以文件所有者/组身份运行                                      |
| mount 挂载  | 把文件系统接到目录树上                                       |

## 进程与资源

| 术语          | 说明                       |
| ----------- | ------------------------ |
| PID/PPID    | 进程号 / 父进程号               |
| Signal 信号   | 异步通知机制，如 SIGTERM、SIGKILL |
| Zombie 僵尸进程 | 已退出但父进程未回收               |
| cgroup      | 资源限制与统计的内核机制             |
| namespace   | 资源隔离的内核机制，容器的基础          |
| OOM         | 内存耗尽时内核杀进程               |
| swap        | 磁盘上的内存扩展区                |

## 网络

| 术语                | 说明              |
| ----------------- | --------------- |
| Interface 网卡接口    | eth0、wlan0 等    |
| Port 端口           | 区分同一主机上的服务，16 位 |
| iptables/nftables | 内核防火墙框架         |
| NAT               | 网络地址转换          |
| DNS               | 域名解析            |

## Reference

  - [Linux
    术语（Wikipedia）](https://en.wikipedia.org/wiki/Glossary_of_Linux_terms)
  - [The Linux Documentation Project](https://tldp.org/)
