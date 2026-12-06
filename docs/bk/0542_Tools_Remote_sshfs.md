-----

| Title     | Tools Remote sshfs                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:44Z`                               |
| Updated @ | `2026-12-06T03:01:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/542) |

-----

# sshfs

**sshfs** 通过 FUSE 把远程目录用 ssh（SFTP
子系统）**挂载到本地**，之后像本地目录一样读写，不需要在服务器上安装额外服务，只要能
ssh 就行。适合临时访问远端文件、用本地编辑器改远端代码。传输工具见
[scp](0010_Tools_Remote_scp.md)、[sftp](0239_Tools_Remote_sftp.md)。

## 使用

``` bash
sudo apt install sshfs
mkdir -p ~/remote
sshfs user@host:/srv/data ~/remote                     # 挂载
sshfs -o IdentityFile=~/.ssh/id_ed25519,reconnect,ServerAliveInterval=15 user@host:/ ~/remote
sshfs -o allow_other,default_permissions user@host:/data /mnt/data   # 允许其他用户访问（需 /etc/fuse.conf 开启 user_allow_other）
fusermount -u ~/remote                                 # 卸载（root 用 umount）
```

常用选项：

| 选项                           | 作用              |
| ---------------------------- | --------------- |
| `reconnect`                  | 断线后自动重连         |
| `ServerAliveInterval`        | 心跳，防止空闲断开       |
| `cache=yes` / `kernel_cache` | 缓存元数据与内容，提高读取速度 |
| `compression=yes`            | 压缩（低带宽有益）       |
| `idmap=user`                 | 把远端用户映射到本地用户    |
| `allow_other`                | 让其他本地用户访问       |

## 开机自动挂载

``` text
# /etc/fstab
user@host:/srv/data  /mnt/data  fuse.sshfs  _netdev,users,idmap=user,IdentityFile=/home/me/.ssh/id_ed25519,allow_other,reconnect  0  0
```

更推荐 systemd automount 方式，避免网络未就绪卡住启动，见 [mount 与
fstab](0260_Tools_OS_mount.md)。

## 原理

``` mermaid
flowchart LR
    A["本地进程 read write"] --> B["内核 VFS"]
    B --> C["FUSE 模块转到用户态"]
    C --> D["sshfs 进程 SFTP 协议"]
    D -->|SSH 加密连接| E["远端 sftp-server 读写文件"]
```

图中：每次文件操作经过 内核 → FUSE → sshfs → 网络，路径较长，所以**小文件、元数据密集操作较慢**。

## 对比

| 方案                                  | 优点           | 缺点                |
| ----------------------------------- | ------------ | ----------------- |
| sshfs                               | 零服务端配置，加密    | 性能一般，不适合数据库、大量小文件 |
| [NFS](0238_Tools_Remote_NFS.md)     | 性能好          | 需要服务端配置，默认不加密     |
| [Samba](0046_Tools_Remote_Samba.md) | 与 Windows 互通 | 配置较多              |
| rsync                               | 同步高效         | 不是挂载              |

## 注意

  - 不要把 sshfs 用作生产服务的数据目录；网络抖动时进程会卡在 D 状态。
  - 卡死的挂载可 `fusermount -uz` 强制卸载。
  - 文件锁语义较弱，不要多机并发写同一文件。

## Reference

  - [sshfs](https://github.com/libfuse/sshfs)
