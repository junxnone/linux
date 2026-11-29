-----

| Title     | Tools Remote NFS                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:27Z`                               |
| Updated @ | `2026-11-29T16:23:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/238) |

-----

# NFS

NFS（Network File System，网络文件系统）让一台机器把本地目录"导出"，其他机器像访问本地目录一样**挂载**使用。它是
Linux/Unix 之间共享文件的经典方案，常用于集群共享家目录、共享数据集和镜像仓库。Windows 共享场景请看
[Samba](0046_Tools_Remote_Samba.md)。

## 工作方式

``` mermaid
flowchart LR
    C1[客户端 A mount] --> N[(NFS 服务器 /srv/share)]
    C2[客户端 B mount] --> N
    N --> D[(服务器本地磁盘 ext4 / xfs)]
```

图中：

  - NFS 服务器把 `/srv/share` 导出（export），多个客户端通过网络挂载后读写同一份数据。
  - 客户端访问时，请求通过 RPC 发给服务器，由服务器的内核 NFS 服务器（nfsd）读写真正的磁盘。
  - 关键结论：**数据在服务器上，客户端只是"远程视图"**；服务器宕机或网络中断，客户端会卡住。

| 版本          | 特点                                  |
| ----------- | ----------------------------------- |
| NFSv3       | 无状态，依赖 rpcbind 和多个端口，防火墙配置复杂        |
| NFSv4       | 有状态，只需 TCP 2049 端口，支持更强的认证和 ACL（推荐） |
| NFSv4.1/4.2 | 并行 NFS（pNFS）、稀疏文件、服务端复制等            |

## 服务器端配置（Ubuntu 为例）

``` bash
sudo apt install nfs-kernel-server
sudo mkdir -p /srv/share
sudo chown nobody:nogroup /srv/share
```

编辑 `/etc/exports`：

``` text
/srv/share  192.168.1.0/24(rw,sync,no_subtree_check)
/srv/ro     10.0.0.5(ro,sync,no_subtree_check)
```

格式：`导出目录 客户端(选项)`。常用选项：

| 选项                    | 含义                                         |
| --------------------- | ------------------------------------------ |
| `rw` / `ro`           | 读写 / 只读                                    |
| `sync` / `async`      | 同步写入磁盘后才响应（安全）/ 先响应后写盘（快但断电可能丢数据）          |
| `no_subtree_check`    | 关闭子树检查，提高可靠性                               |
| `root_squash`（默认）     | 把客户端 root 映射为匿名用户，避免客户端 root 拥有服务器 root 权限 |
| `no_root_squash`      | 不映射 root（有安全风险，仅受信任环境）                     |
| `all_squash`          | 所有用户都映射为匿名用户                               |
| `anonuid` / `anongid` | 指定匿名用户的 UID/GID                            |

应用配置：

``` bash
sudo exportfs -ra              # 重新加载导出
sudo exportfs -v               # 查看当前导出
sudo systemctl enable --now nfs-server     # 见 systemctl 文章
showmount -e localhost         # 查看导出列表
```

防火墙放行 NFSv4 的 TCP 2049：`sudo ufw allow from 192.168.1.0/24 to any port
nfs`。

## 客户端挂载

``` bash
sudo apt install nfs-common
showmount -e nfs-server                                  # 查看服务器导出了什么
sudo mkdir -p /mnt/share
sudo mount -t nfs4 nfs-server:/srv/share /mnt/share      # 挂载
mount | grep nfs                                         # 查看
df -hT /mnt/share
sudo umount /mnt/share                                   # 卸载
```

开机自动挂载，在 `/etc/fstab` 添加：

``` text
nfs-server:/srv/share  /mnt/share  nfs4  defaults,_netdev,nofail,noatime  0  0
```

fstab 与挂载细节见 [mount 与
fstab](0260_Tools_OS_mount.md)、[自动挂载](0097_Ubuntu_AutoMountDisk.md)。

常用挂载选项：

| 选项                  | 含义                                    |
| ------------------- | ------------------------------------- |
| `_netdev`           | 标记为网络设备，网络就绪后再挂载                      |
| `nofail`            | 挂载失败不阻塞启动                             |
| `soft` / `hard`     | 超时后返回错误 / 无限重试（默认，数据更安全，但服务器失联时进程会卡死） |
| `timeo` / `retrans` | 超时与重试参数                               |
| `noatime`           | 不更新访问时间，减少写                           |
| `vers=4.2`          | 指定 NFS 版本                             |

按需挂载可用 `autofs`，访问时才挂载，空闲后自动卸载。

## 权限与 UID

NFS（AUTH\_SYS 认证）按 **数字 UID/GID** 判断权限，而不是用户名。客户端和服务器上同名用户的 UID
必须一致，否则会出现"文件属于陌生数字 ID"的问题。方案：

  - 统一 UID/GID 规划（或使用 LDAP/NIS 统一账号）。
  - 使用 NFSv4 + Kerberos（`sec=krb5`）实现真正的用户认证。
  - 在 [权限](0184_Linux_Permission.md) 与 [用户组与 id](0205_Linux_Group.md)
    中了解 UID 的作用。

## 故障排查

``` bash
rpcinfo -p nfs-server              # 服务是否在运行（v3）
showmount -e nfs-server            # 导出是否可见
sudo mount -v -t nfs4 server:/srv/share /mnt/share    # 详细输出
nfsstat -c                         # 客户端统计
journalctl -u nfs-server -e        # 服务端日志，见 journalctl 文章
```

## 常见问题

1.  **`access denied by server while mounting`**：客户端 IP 不在 exports
    允许范围内，或没有 `exportfs -ra`。
2.  **挂载后 `ls` 卡死**：服务器不可达且使用 `hard` 挂载；等待恢复，或强制卸载 `umount -f -l`。
3.  **`Permission denied` 写入**：`root_squash` 把 root 映射为
    nobody，或服务器目录权限不允许。
4.  **文件属主显示 nobody**：NFSv4 idmap 域不一致，设置相同的
    `Domain`（`/etc/idmapd.conf`）。
5.  **性能差**：使用 `rsize/wsize`（如 1048576）、千兆以上网络、`async`（评估风险）。
6.  **NFS 不适合**：高并发小文件写、需要严格 POSIX 锁语义的数据库，请用本地盘或专用存储。

## 相关文章

  - [Samba](0046_Tools_Remote_Samba.md)
  - [syncthing](0029_Tools_Remote_syncthing.md)、[rsync](0044_Tools_Remote_rsync.md)
  - [File System](0064_FileSystem.md)
  - [远程工具总览](0075_Tools_Remote.md)
