-----

| Title     | Tools Remote sftp                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:32Z`                               |
| Updated @ | `2026-12-01T08:16:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/239) |

-----

# sftp

sftp（SSH File Transfer Protocol）是基于 ssh 的文件传输协议，提供类似 FTP
的交互式文件操作，但所有数据都经过 ssh 加密。服务器只要运行了 sshd
就能用，无需额外安装 FTP 服务。

## sftp、scp、rsync 对比

| 工具      | 交互式浏览     | 断点续传                | 增量同步 | 适用                                              |
| ------- | --------- | ------------------- | ---- | ----------------------------------------------- |
| `sftp`  | 是（有命令提示符） | 支持（`reget`/`reput`） | 否    | 需要浏览远程目录、零散传输                                   |
| `scp`   | 否         | 否                   | 否    | 一次性复制，见 [scp](0010_Tools_Remote_scp.md)         |
| `rsync` | 否         | 是                   | 是    | 大量文件、反复同步，见 [rsync](0044_Tools_Remote_rsync.md) |

三者都使用 ssh 通道，因此 [ssh 密钥](0188_Tools_Remote_ssh_Key.md) 与 [ssh
config](0235_Tools_Remote_ssh_Config.md) 同样适用。

## 连接

``` bash
sftp user@host                     # 默认端口 22
sftp -P 2222 user@host             # 指定端口（注意是大写 P）
sftp -i ~/.ssh/id_work user@host   # 指定私钥
sftp build                         # 使用 ~/.ssh/config 中的别名
sftp user@host:/var/www            # 连接后直接进入某个目录
sftp -b cmds.txt user@host         # 批处理模式，从文件读取命令
```

## 交互命令

连接后进入 `sftp>` 提示符。**远程**命令与**本地**命令分开：本地命令以 `l` 开头。

| 作用         | 远程                               | 本地           |
| ---------- | -------------------------------- | ------------ |
| 当前目录       | `pwd`                            | `lpwd`       |
| 列目录        | `ls`、`ls -l`                     | `lls`        |
| 切换目录       | `cd dir`                         | `lcd dir`    |
| 创建目录       | `mkdir dir`                      | `lmkdir dir` |
| 下载         | `get remote [local]`             | —            |
| 上传         | `put local [remote]`             | —            |
| 递归         | `get -r dir`、`put -r dir`        | —            |
| 断点续传       | `reget file`、`reput file`        | —            |
| 删除         | `rm file`、`rmdir dir`            | —            |
| 重命名        | `rename old new`                 | —            |
| 权限         | `chmod 644 file`、`chown`、`chgrp` | —            |
| 执行本地 Shell | —                                | `!command`   |
| 退出         | `bye`、`exit`、`quit`              | —            |

``` text
sftp> cd /var/log
sftp> ls -l nginx*
sftp> get nginx/access.log
sftp> lcd ~/Downloads
sftp> put -r ./site /var/www/site
sftp> bye
```

## 一次性传输

``` bash
sftp user@host:/var/log/syslog /tmp/       # 直接下载单个文件
echo "put a.txt /tmp/" | sftp user@host    # 管道方式
sftp -b - user@host <<'EOF'
cd /tmp
put a.txt
get b.txt
EOF
```

批处理文件里命令失败时默认中止；以 `-` 开头的命令（如 `-rm old.txt`）则忽略错误。

## 工作流程

``` mermaid
sequenceDiagram
    participant C as sftp 客户端
    participant S as sshd + sftp-server
    C->>S: 建立 ssh 连接并认证（密码或密钥）
    C->>S: 请求 sftp 子系统
    S-->>C: 就绪
    C->>S: ls / get / put 等操作
    S-->>C: 返回目录或数据（全程加密）
```

图中：

  - sftp 是 ssh 的一个**子系统**（`Subsystem sftp` 在 `sshd_config`
    中配置），不是独立端口，不需要像 FTP 那样开放数据端口。
  - 认证沿用 ssh：可使用密码，推荐公钥。
  - 关键结论：只要能 ssh，就能 sftp，防火墙只需放行 22。

## 服务端：限制用户只能使用 sftp

仅允许文件传输、不给 Shell，并把用户锁在目录内（chroot）：

``` text
# /etc/ssh/sshd_config
Match Group sftpusers
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
```

``` bash
sudo groupadd sftpusers
sudo useradd -m -G sftpusers -s /usr/sbin/nologin alice
sudo chown root:root /srv/sftp/alice          # chroot 目录必须属于 root 且不可被他人写
sudo mkdir /srv/sftp/alice/upload && sudo chown alice /srv/sftp/alice/upload
sudo systemctl reload ssh
```

用户与组管理见 [用户组与 id](0205_Linux_Group.md)，权限见
[权限](0184_Linux_Permission.md)。

## 图形客户端

  - Linux：文件管理器地址栏输入 `sftp://user@host/`（Nautilus、Dolphin）；`sshfs
    user@host:/dir /mnt/x` 把远程目录挂载为本地目录。
  - Windows/macOS：WinSCP、FileZilla、Cyberduck。
  - 编辑器：VS Code Remote-SSH 直接编辑远程文件。

## 常见问题

1.  **`Connection closed`**：服务器未启用 sftp 子系统，或 Shell
    的启动文件（`.bashrc`）有输出污染了协议流；让 `.bashrc`
    在非交互时不输出。
2.  **`-P` 与 `-p`**：sftp/scp 的端口是大写 `-P`，ssh 是小写 `-p`。
3.  **`Permission denied` 上传**：目标目录无写权限；chroot 根目录不能给用户写权限。
4.  **大量小文件很慢**：sftp 逐个文件往返，打包后传输或用 [rsync](0044_Tools_Remote_rsync.md)。
5.  **传输中断**：使用 `reget`/`reput` 续传，或改用 rsync 的 `--partial`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议（SSH 与远程）」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [ssh](0011_Tools_Remote_ssh.md)
  - [scp](0010_Tools_Remote_scp.md)
  - [远程工具总览](0075_Tools_Remote.md)
