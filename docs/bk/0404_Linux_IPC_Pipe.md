-----

| Title     | Linux IPC Pipe                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:40:44Z`                               |
| Updated @ | `2026-11-30T02:40:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/404) |

-----

# 管道与 FIFO

**管道（pipe）**是最古老的进程间通信（IPC）方式之一：一个**单向**的字节流通道，写端写入的数据按顺序从读端读出。Shell 里的
`a | b` 就是管道。**FIFO（命名管道）**则是在文件系统中有名字的管道，使**无亲缘关系**的进程也能通信。IPC 总览见 [IPC
总览](0086_Linux_IPC.md)。Shell 层面的用法见 [管道](0185_Tools_Shell_Pipe.md)。

## 匿名管道

``` c
int fd[2];
pipe(fd);                      // fd[0] 读端，fd[1] 写端
if (fork() == 0) {             // 子进程：读
    close(fd[1]);
    char buf[64]; ssize_t n = read(fd[0], buf, sizeof buf);
    ...
} else {                       // 父进程：写
    close(fd[0]);
    write(fd[1], "hello", 5);
    close(fd[1]);
}
```

特点：

  - 通过 `pipe()` 创建一对 fd，**只能在有亲缘关系的进程间**（通过 `fork` 继承 fd）使用。
  - **半双工单向**：一端写，一端读；要双向通信需两条管道（或用 `socketpair`）。
  - 数据是**字节流**，没有消息边界；读取顺序即写入顺序。
  - 关闭写端后，读端读完剩余数据得到 EOF（`read` 返回 0）；读端全部关闭后再写，写进程收到 **SIGPIPE**（或
    `EPIPE`）。

## 内核实现

管道在内核中是一个**环形缓冲区**，由若干个**页**组成（`struct pipe_inode_info`，`pipe_buffer`
数组）：

``` mermaid
flowchart LR
    W["写端 write：把数据拷贝进环形缓冲的页"] --> R["pipe 环形缓冲 默认 16 页 共 64 KiB 容量"]
    R --> RD["读端 read：从缓冲拷贝数据出来 释放空位"]
    R -.->|"缓冲满：写阻塞（或 EAGAIN）"| W
    R -.->|"缓冲空：读阻塞（或 EAGAIN）"| RD
```

图中：

  - 内核用一个由多个"槽位"组成的环形缓冲存放数据，默认约 **64 KiB**（16 个页），可用
    `fcntl(F_SETPIPE_SZ)` 调整（上限 `/proc/sys/fs/pipe-max-size`，默认 1 MiB）。
  - **缓冲满时写端阻塞，空时读端阻塞**——天然的**流量控制**，这就是 `producer | consumer`
    速度不匹配时自动协调的原理。
  - 管道本质是一个 VFS 对象（pipefs 中的 inode），读写走 `pipe_read`/`pipe_write`，见
    [VFS](0391_Linux_Kernel_VFS.md)；用 `splice`/`vmsplice`
    可在管道与文件/套接字间零拷贝搬运页。

<!-- end list -->

``` bash
ls -l /proc/<pid>/fd | grep pipe              # 进程持有的管道，如 l-wx------ 4 -> pipe:[123456]
cat /proc/sys/fs/pipe-max-size /proc/sys/fs/pipe-user-pages-soft
sudo lsof -p <pid> | grep -i pipe             # 见 lsof 文章
```

## 原子性：PIPE\_BUF

POSIX 规定：**一次 `write` 不超过 `PIPE_BUF` 字节（Linux 为
4096）时是原子的**，不会和其他进程的写入交错；超过则可能被拆分、交错。多个进程写同一管道/FIFO
时，**每条消息保持在 4096 字节以内**才能保证不乱。

## 阻塞与非阻塞

| 情况          | 阻塞模式              | 非阻塞（`O_NONBLOCK`） |
| ----------- | ----------------- | ----------------- |
| 读空管道（写端仍开着） | 阻塞到有数据            | 返回 `-1`，`EAGAIN`  |
| 读空管道（写端全关）  | 返回 0（EOF）         | 返回 0              |
| 写满管道        | 阻塞（部分写可能）         | `EAGAIN`（或写入部分字节） |
| 无读端时写       | SIGPIPE / `EPIPE` | 同左                |

可用 [epoll](0401_Linux_Kernel_Network_epoll.md)/`poll` 监视管道 fd
是否可读写；`O_DIRECT` 管道（`pipe2(O_DIRECT)`）以**数据包模式**保持消息边界。

## 命名管道（FIFO）

``` bash
mkfifo /tmp/myfifo                  # 创建 FIFO（文件类型 p）
ls -l /tmp/myfifo                   # prw-r--r-- 1 alice alice 0 ... myfifo
echo hello > /tmp/myfifo &          # 写端（打开时会阻塞到有读端）
cat /tmp/myfifo                     # 读端
rm /tmp/myfifo
```

``` c
mkfifo("/tmp/myfifo", 0666);
int fd = open("/tmp/myfifo", O_RDONLY);       // 阻塞直到有写端打开（除非 O_NONBLOCK）
```

特点：

  - 在文件系统中有**路径名**，任何有权限的进程都能 `open`，**不要求亲缘关系**；数据仍只在**内存**中流动，不落盘（`ls`
    看到的大小恒为 0）。
  - `open` 的语义：以只读打开会**阻塞到有写端打开**，反之亦然（用 `O_RDWR` 或 `O_NONBLOCK` 可避免）。
  - 权限由文件权限控制，见 [权限](0184_Linux_Permission.md)。
  - 所有写端关闭后读端得到 EOF；下一个写端打开后又可继续。

## 匿名管道 vs FIFO vs 其他 IPC

| IPC                                                | 亲缘要求        | 方向     | 边界                  | 适用                                         |
| -------------------------------------------------- | ----------- | ------ | ------------------- | ------------------------------------------ |
| 匿名管道                                               | 需要（fork 继承） | 单向     | 字节流                 | Shell 管道、父子进程简单通信                          |
| FIFO                                               | 不需要         | 单向     | 字节流                 | 无亲缘进程、脚本间简单传数据                             |
| [Unix domain socket](0406_Linux_IPC_UnixSocket.md) | 不需要         | **双向** | 流或数据报               | 本机服务通信的首选（docker.sock、D-Bus）               |
| [消息队列](0405_Linux_IPC_MessageQueue.md)             | 不需要         | 双向     | **保留消息边界、可按类型/优先级** | 结构化消息                                      |
| [共享内存](0087_Linux_IPC_SharedMemory.md)             | 不需要         | 双向     | 无（需自行同步）            | 大量数据、最快                                    |
| 信号                                                 | 不需要         | 单向     | 仅通知                 | 事件通知，见 [信号机制](0370_Linux_Kernel_Signal.md) |

## Shell 管道的实现

`ls | grep x`：Shell 调用 `pipe()`，`fork` 两个子进程，用 `dup2` 把第一个的 stdout
接到写端、第二个的 stdin 接到读端，再各自 `exec`，见 [fork exec
clone](0368_Linux_Kernel_ForkExecClone.md)、[重定向](0183_Tools_Shell_Redirect.md)。两个进程**同时运行**，由管道缓冲同步：

  - 下游慢 → 缓冲满 → 上游阻塞（背压）。
  - 下游先退出（如 `head`）→ 上游写时收到 SIGPIPE 终止，所以 `yes | head -1` 能结束。

<!-- end list -->

``` bash
ls /proc/self/fd/                       # 观察 Shell 中管道 fd
strace -f -e trace=pipe2,dup2,execve bash -c 'ls | wc -l' 2>&1 | head       # 见 strace 文章
```

## 性能与调优

| 方面   | 说明                                                                       |
| ---- | ------------------------------------------------------------------------ |
| 吞吐   | 单向流式，数据拷贝两次（用户→内核→用户），大数据量用 `splice` 或共享内存更快                             |
| 缓冲大小 | 默认 64 KiB；高吞吐场景 `F_SETPIPE_SZ` 增大到 1 MiB 可减少阻塞/唤醒次数                      |
| 唤醒开销 | 每次读写可能触发进程切换，小消息高频时上下文切换成为瓶颈，见 [上下文切换](0312_Linux_Perf_ContextSwitch.md) |
| 用户配额 | `fs.pipe-user-pages-soft`/`hard` 限制每用户管道占用总页数，防资源耗尽                      |

## 常见问题

1.  **`write` 阻塞不返回**：管道满且读端不读；检查读进程是否卡住。
2.  **进程收到 SIGPIPE 退出**：读端已关闭；服务器程序应忽略 SIGPIPE 并处理 `EPIPE`。
3.  **FIFO `open` 卡住**：另一端没有打开；用 `O_NONBLOCK` 或 `O_RDWR`。
4.  **多个进程写同一 FIFO 内容交错**：消息超过 `PIPE_BUF`，保持每次写 ≤ 4096。
5.  **想双向通信**：用两个管道或 `socketpair(AF_UNIX, SOCK_STREAM, 0, sv)`，见 [Unix
    domain socket](0406_Linux_IPC_UnixSocket.md)。
6.  **跨主机通信**：管道是本机的，用 TCP 套接字，见 [socket 与
    TCP](0399_Linux_Kernel_Network_Socket.md)。

## 相关文章

  - [IPC 总览](0086_Linux_IPC.md)
  - [管道](0185_Tools_Shell_Pipe.md)（Shell）
  - [Unix domain socket](0406_Linux_IPC_UnixSocket.md)
  - [共享内存](0087_Linux_IPC_SharedMemory.md)
