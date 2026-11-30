-----

| Title     | Linux IPC UnixSocket                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:40:55Z`                               |
| Updated @ | `2026-11-30T02:40:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/406) |

-----

# Unix domain socket

**Unix domain socket（UDS，Unix
域套接字，`AF_UNIX`/`AF_LOCAL`）**是**同一台主机上**进程间通信的套接字接口：使用与网络套接字**几乎相同的
API**（`socket/bind/listen/accept/connect/send/recv`），但数据**不经过网络协议栈**（无
IP/TCP
头、无校验和、无路由），直接在内核里从一个套接字缓冲区拷到另一个，因此**更快、更省**。Docker（`/var/run/docker.sock`）、MySQL、PostgreSQL、Nginx、systemd、D-Bus、X11、`ssh-agent`
都用它。网络套接字见 [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)。

## 与 TCP 回环、管道的对比

| 对比   | UDS                               | TCP over 127.0.0.1       | 管道           |
| ---- | --------------------------------- | ------------------------ | ------------ |
| 范围   | 仅本机                               | 本机/跨机                    | 本机，需亲缘或 FIFO |
| 开销   | **低**：无协议栈处理、无校验和，拷贝路径短           | 较高：完整 TCP/IP 处理、ACK、拥塞控制 | 低            |
| 方向   | **双向**                            | 双向                       | 单向           |
| 地址   | **文件系统路径**（或抽象命名空间）               | IP:端口                    | fd/路径        |
| 访问控制 | **文件权限**（rwx）+ 凭据                 | 防火墙/端口                   | 文件权限（FIFO）   |
| 特殊能力 | **传递文件描述符**、**对端凭据**（PID/UID/GID） | 无                        | 无            |
| 类型   | 流、数据报、有序数据报                       | 流                        | 字节流          |

## 地址形式

``` c
#include <sys/un.h>
struct sockaddr_un addr = { .sun_family = AF_UNIX };
strncpy(addr.sun_path, "/tmp/my.sock", sizeof addr.sun_path - 1);     // 路径名套接字
```

| 类型         | 说明                                                                                             |
| ---------- | ---------------------------------------------------------------------------------------------- |
| **路径名套接字** | 在文件系统里创建一个**套接字文件**（类型 `s`）；`bind` 时创建，**需要 `unlink` 才能再次绑定**（`EADDRINUSE`）；用文件权限控制谁能连         |
| **抽象命名空间** | `sun_path[0] = '\0'` 后跟名字，如 `"\0myservice"`；**不在文件系统**，随套接字关闭自动消失，无残留文件；受**网络命名空间**隔离，不受文件权限控制 |
| **未命名**    | `socketpair()` 创建的一对相连套接字，无需地址                                                                 |

``` bash
ls -l /var/run/docker.sock /run/systemd/private     # srw-rw---- 开头的 s 表示 socket
ss -xlp                                              # 列出监听的 Unix 套接字及进程，见 ss 文章
ss -xap | head
cat /proc/net/unix | head
sudo lsof -U | head                                  # 见 lsof 文章
```

## 三种套接字类型

| 类型               | 语义                                                                                           |
| ---------------- | -------------------------------------------------------------------------------------------- |
| `SOCK_STREAM`    | 面向连接的**字节流**，可靠有序（像 TCP）                                                                     |
| `SOCK_DGRAM`     | **数据报**，保留消息边界；本机内**可靠且有序**（不像 UDP 会丢包乱序，但接收队列满会丢/阻塞）                                        |
| `SOCK_SEQPACKET` | 面向连接 + **保留消息边界** + 可靠有序：**最适合"消息式 IPC"**，常用来替代消息队列，见 [消息队列](0405_Linux_IPC_MessageQueue.md) |

`socketpair(AF_UNIX, SOCK_STREAM, 0, sv)`
一次得到一对相连的双向套接字，父子进程通信的常用方式（相当于"双向管道"）。

## 特殊功能：传递文件描述符与凭据

UDS 通过\*\*辅助数据（ancillary data / control messages）\*\*传输特殊内容：

### SCM\_RIGHTS：传递文件描述符

``` c
struct msghdr msg = {0};
char cbuf[CMSG_SPACE(sizeof(int))];
msg.msg_control = cbuf; msg.msg_controllen = sizeof cbuf;
struct cmsghdr *c = CMSG_FIRSTHDR(&msg);
c->cmsg_level = SOL_SOCKET; c->cmsg_type = SCM_RIGHTS; c->cmsg_len = CMSG_LEN(sizeof(int));
memcpy(CMSG_DATA(c), &fd_to_send, sizeof(int));
sendmsg(sock, &msg, 0);              // 接收方 recvmsg 后得到一个指向**同一个打开文件**的新 fd
```

**一个进程可以把打开的 fd（文件、套接字、管道、设备）发给另一个进程**，接收方得到的 fd 引用同一个 `struct
file`（共享偏移与状态，见 [VFS](0391_Linux_Kernel_VFS.md)）。应用：

  - 特权分离：高权限进程打开文件/绑定特权端口，把 fd 交给低权限进程（OpenSSH、Chrome）；
  - **平滑重启**：新旧进程交接监听套接字（systemd socket activation、Nginx binary
    upgrade、HAProxy）；
  - 容器运行时、Wayland 传递共享内存缓冲区。

### SCM\_CREDENTIALS 与 SO\_PEERCRED：对端身份

``` c
struct ucred cred; socklen_t len = sizeof cred;
getsockopt(client, SOL_SOCKET, SO_PEERCRED, &cred, &len);       // 取得连接对端的 pid/uid/gid（内核填写，**不可伪造**）
```

服务可据此做**认证**：例如 PostgreSQL `peer` 认证、`docker.sock` 靠文件权限、D-Bus/polkit
检查调用者 UID。这是网络套接字做不到的**可信的本机身份**，也使"本机服务信任本机用户"成为可能。

## 内核实现要点

  - 套接字内核结构 `struct unix_sock`；`send`
    时发送方把数据**直接放入对端套接字的接收队列**（`sk_receive_queue`，以
    [sk\_buff](0398_Linux_Kernel_Network_SKB.md) 为载体），不经过 IP
    层与网卡，**无校验和、无分片**，所以非常快。
  - 通过 `sock_alloc_send_skb`
    受**发送缓冲区**（`SO_SNDBUF`）限制；对端接收队列满则发送阻塞/`EAGAIN`（流类型），数据报类型受
    `net.unix.max_dgram_qlen`（默认 10）限制。
  - 路径名套接字的 `bind` 创建 inode，`connect` 通过路径名查找 inode 再找到对应的
    `unix_sock`，所以**权限检查就是对该文件的写权限**（连接需要对套接字文件有 `w` 权限），见
    [权限](0184_Linux_Permission.md)。
  - 垃圾回收：传递中的 fd 可能形成循环引用（A 把 B 的 fd 发给自己……），内核有专门的 **unix GC** 回收。

## 示例：简易回显服务

服务端：

``` c
int s = socket(AF_UNIX, SOCK_STREAM, 0);
struct sockaddr_un a = { .sun_family = AF_UNIX, .sun_path = "/tmp/echo.sock" };
unlink(a.sun_path);                                   // 清除旧的套接字文件
bind(s, (struct sockaddr *)&a, sizeof a);
chmod(a.sun_path, 0660);                               // 用文件权限控制访问
listen(s, 16);
for (;;) { int c = accept(s, NULL, NULL); char b[256]; ssize_t n = read(c, b, sizeof b); write(c, b, n); close(c); }
```

命令行测试：

``` bash
nc -U /tmp/echo.sock                  # netcat 支持 Unix 套接字
socat - UNIX-CONNECT:/tmp/echo.sock   # socat 更强大
curl --unix-socket /var/run/docker.sock http://localhost/version     # 通过 Unix 套接字访问 HTTP API，见 curl 文章
```

## 实用场景

| 场景                        | 说明                                                                                                      |
| ------------------------- | ------------------------------------------------------------------------------------------------------- |
| 本机服务                      | 数据库、缓存（Redis `unixsocket`）、Web 服务器与应用服务器（Nginx ↔ uWSGI/PHP-FPM/Gunicorn）：比 TCP 回环**更低延迟、更高吞吐**，且不暴露网络端口 |
| 容器                        | `docker.sock`：**拥有它等于拥有宿主机 root**，勿随意挂载进容器，见 [Docker 基础](0295_Linux_Container_Docker.md)                |
| systemd socket activation | systemd 先创建监听套接字，**有连接时才启动服务**并传入 fd，见 [unit 文件编写](0254_Linux_systemd_Unit.md)                          |
| 桌面                        | D-Bus、Wayland、X11（`/tmp/.X11-unix`）、PulseAudio/PipeWire、`ssh-agent`                                     |
| 进程内部通信                    | `socketpair` 作为父子进程双向通道                                                                                 |

## 与 epoll 配合

UDS 是普通 fd，可用
[epoll](0401_Linux_Kernel_Network_epoll.md)/[io\_uring](0402_Linux_Kernel_Network_iouring.md)
监视，通常与网络套接字放在同一个事件循环中处理，应用只需换 `AF_UNIX` 地址就能在"本机 UDS / 网络 TCP"间切换。

## 常见问题

1.  **`bind: Address already in use`**：套接字文件已存在，先
    `unlink`（服务重启时常见）；或使用抽象命名空间避免残留。
2.  **`connect: Permission denied`**：对套接字文件无写权限或父目录无搜索（x）权限，见
    [权限](0184_Linux_Permission.md)。
3.  **`connect: No such file or directory`**：服务未启动、路径错误、在容器内路径不同（挂载
    `/var/run` 才可见）。
4.  **路径太长**：`sun_path` 只有约 108 字节，过长报错；用短路径或抽象地址。
5.  **SELinux/AppArmor 拒绝**：策略限制套接字访问，见 [SELinux 与
    AppArmor](0288_Security_SELinux.md)。
6.  **跨命名空间**：抽象套接字受网络命名空间隔离；路径套接字取决于挂载命名空间是否可见该文件。
7.  **数据报丢失**：`SOCK_DGRAM` 接收队列满（`max_dgram_qlen`）时发送者阻塞或丢失，注意速率。

## 相关文章

  - [管道与 FIFO](0404_Linux_IPC_Pipe.md)
  - [消息队列](0405_Linux_IPC_MessageQueue.md)
  - [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)
  - [IPC 总览](0086_Linux_IPC.md)
