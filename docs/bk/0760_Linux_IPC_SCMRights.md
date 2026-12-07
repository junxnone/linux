-----

| Title     | Linux IPC SCMRights                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:26Z`                               |
| Updated @ | `2026-12-07T03:49:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/760) |

-----

# socketpair 与 SCM\_RIGHTS

**`socketpair()`** 创建一对已连接的 **Unix domain
socket**（双向、全双工），常用于**父子进程通信**。**`SCM_RIGHTS`**
是 Unix socket 的**辅助数据（ancillary data）**：可以通过 socket
**把打开的文件描述符传递给另一个进程**，对方得到指向同一"打开文件描述（open
file description）"的新 fd。这是权限分离、socket 激活、容器运行时的基础。Unix socket 基础见 [Unix
domain socket](0406_Linux_IPC_UnixSocket.md)。

## socketpair

``` c
int sv[2];
socketpair(AF_UNIX, SOCK_STREAM, 0, sv);      // 或 SOCK_SEQPACKET（有消息边界，保序可靠）、SOCK_DGRAM
if (fork() == 0) {                            // 子进程
    close(sv[0]);
    write(sv[1], "hello", 5);
} else {
    close(sv[1]);
    char buf[16]; read(sv[0], buf, sizeof buf);
}
```

| 特点               | 说明                      |
| ---------------- | ----------------------- |
| 双向               | 与 `pipe()`（单向）不同，两端都可读写 |
| 不需要文件系统路径        | 匿名，简单私有                 |
| 可传 fd、凭据         | 支持辅助数据，管道不行             |
| `SOCK_SEQPACKET` | 保留消息边界且可靠，适合命令协议        |

## 传递文件描述符

``` c
// 发送方
int send_fd(int sock, int fd) {
    char data = 'x';
    struct iovec iov = { &data, 1 };
    union { struct cmsghdr h; char buf[CMSG_SPACE(sizeof(int))]; } u;
    struct msghdr msg = { .msg_iov = &iov, .msg_iovlen = 1, .msg_control = u.buf, .msg_controllen = sizeof u.buf };
    struct cmsghdr *c = CMSG_FIRSTHDR(&msg);
    c->cmsg_level = SOL_SOCKET; c->cmsg_type = SCM_RIGHTS; c->cmsg_len = CMSG_LEN(sizeof(int));
    memcpy(CMSG_DATA(c), &fd, sizeof(int));
    return sendmsg(sock, &msg, 0);               // 至少要发送 1 字节普通数据
}
// 接收方
int recv_fd(int sock) {
    char data; struct iovec iov = { &data, 1 };
    union { struct cmsghdr h; char buf[CMSG_SPACE(sizeof(int))]; } u;
    struct msghdr msg = { .msg_iov = &iov, .msg_iovlen = 1, .msg_control = u.buf, .msg_controllen = sizeof u.buf };
    if (recvmsg(sock, &msg, MSG_CMSG_CLOEXEC) <= 0) return -1;
    struct cmsghdr *c = CMSG_FIRSTHDR(&msg);
    int fd; memcpy(&fd, CMSG_DATA(c), sizeof(int));
    return fd;                                    // 在接收进程中是新的 fd 编号
}
```

## 内核做了什么

``` mermaid
flowchart LR
    A["发送进程 sendmsg SCM_RIGHTS fd=5"] --> B["内核 把 fd 5 对应的 struct file 引用 加入 skb 的 scm_fp_list"]
    B --> C["接收进程 recvmsg"]
    C --> D["内核 在接收进程 fd 表 分配新 fd 指向同一个 struct file"]
```

图中：传递的**不是整数**，而是对**同一个内核 `struct file`**的引用；两个进程的 fd 共享**文件偏移与状态标志**（与
`dup` 类似），但 fd 编号不同。

## 其他辅助数据

| 类型                         | 说明                                                       |
| -------------------------- | -------------------------------------------------------- |
| `SCM_CREDENTIALS`          | 传递并**验证**发送者的 PID/UID/GID（内核校验，防伪造）；`SO_PASSCRED` 开启接收   |
| `SO_PEERCRED`              | 获取对端 socket 创建者的凭据（`getsockopt`），D-Bus、systemd、Docker 使用 |
| `SO_PEERSEC`               | 对端安全上下文（SELinux）                                         |
| `SCM_SECURITY`             | 同上，按消息                                                   |
| pidfd（`SO_PEERPIDFD`，6.5+） | 获得对端 pidfd，避免 PID 复用竞争                                   |

## 典型应用

| 场景                  | 使用方式                                                                                |
| ------------------- | ----------------------------------------------------------------------------------- |
| **特权分离**            | 特权进程打开受限资源（如 `/dev/xxx`、低端口 socket），把 fd 传给低权限进程；OpenSSH、Chrome、Wayland             |
| **socket 激活**       | systemd 把监听 socket 的 fd 传给服务，见 [systemd socket 激活](0562_Linux_systemd_Socket.md)    |
| **零停机升级**           | 旧进程把监听 fd 传给新进程（Nginx、Envoy hot restart）                                            |
| **容器/沙箱**           | runc 通过 socket 传递 pty/console fd；seccomp **user notify** 返回 fd                      |
| **fd 作为能力**         | 传递 `memfd`/dma-buf/`pidfd` 让对方访问内存/进程，见 [DMA-BUF 与零拷贝](0843_Linux_Driver_DMABUF.md) |
| **Wayland / D-Bus** | 传递共享内存 fd、缓冲区，见 [D-Bus](0759_Linux_IPC_DBus.md)                                     |
| Android Binder 类    | 类似"传递句柄"的思想                                                                         |

## 注意

  - `sendmsg` 必须携带至少 1 字节**普通数据**（流 socket），否则辅助数据可能丢失。
  - 接收方用 `MSG_CMSG_CLOEXEC` 避免 fd 泄漏给 `exec` 的子进程。
  - 每进程可传递的 fd 数有上限（`SCM_MAX_FD` 253），消息超出会被截断。
  - 在途 fd 可能造成**循环引用**（把 socket A 的 fd 通过 socket A 发送），内核有 **Unix GC**
    回收（历史上有安全问题）。
  - 对 `SOCK_STREAM`，辅助数据绑定到**第一个字节**；合并读取时要注意边界。
  - 命名空间：跨 [user namespace](0768_Linux_Kernel_UserNS.md) 传 fd 受限制。

## 查看

``` bash
ss -xp                                          # Unix socket 与对端
ls -l /proc/<pid>/fd | grep socket
cat /proc/net/unix
sudo bpftrace -e 'kprobe:unix_attach_fds { @[comm] = count(); }'
```

## Reference

  - `man 7 unix`、`man 3 cmsg`
  - [passing fds (Unix 网络编程)](https://beej.us/guide/bgipc/)
