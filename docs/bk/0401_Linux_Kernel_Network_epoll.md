-----

| Title     | Linux Kernel Network epoll                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:55Z`                               |
| Updated @ | `2026-12-01T08:17:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/401) |

-----

# epoll

要同时处理成千上万个连接（Web 服务器、代理、消息中间件），不能给每个连接一个线程（太重）。需要**I/O
多路复用**：用一个线程**同时监视很多文件描述符**，哪个就绪就处理哪个。Linux
提供 `select`、`poll`、**`epoll`** 三代接口，`epoll`
是高并发的标准选择（Nginx、Redis、Node.js、Go 运行时底层都用它）。

## 三代接口对比

| 对比      | select             | poll           | **epoll**                           |
| ------- | ------------------ | -------------- | ----------------------------------- |
| fd 数量上限 | `FD_SETSIZE`（1024） | 无硬限制           | 无硬限制（受 `fs.epoll.max_user_watches`） |
| 每次调用传递  | 整个 fd 位图（拷贝进内核）    | 整个 `pollfd` 数组 | **仅首次注册**，之后只取就绪事件                  |
| 内核查找方式  | 线性遍历所有 fd          | 线性遍历所有 fd      | **事件回调 + 就绪链表**                     |
| 时间复杂度   | O(监视的 fd 数)        | O(监视的 fd 数)    | **O(就绪 fd 数)**                      |
| 触发模式    | 水平触发               | 水平触发           | 水平 + **边沿**                         |

结论：监视 10000 个连接、每次只有几十个就绪时，`select/poll` 每次要扫描全部 10000 个，`epoll`
只处理那几十个——这就是 C10K 问题的解法。

## 三个系统调用

``` c
int epfd = epoll_create1(EPOLL_CLOEXEC);                       // 创建 epoll 实例（返回 fd）

struct epoll_event ev = { .events = EPOLLIN, .data.fd = sock };
epoll_ctl(epfd, EPOLL_CTL_ADD, sock, &ev);                     // 注册/修改/删除监视的 fd：ADD MOD DEL

struct epoll_event events[64];
int n = epoll_wait(epfd, events, 64, timeout_ms);              // 等待就绪事件（-1 无限，0 立即返回）
for (int i = 0; i < n; i++) handle(events[i].data.fd, events[i].events);
```

| 事件标志                    | 含义                                       |
| ----------------------- | ---------------------------------------- |
| `EPOLLIN`               | 可读（有数据、对端关闭、监听套接字有新连接）                   |
| `EPOLLOUT`              | 可写（发送缓冲有空间）                              |
| `EPOLLRDHUP`            | 对端关闭写端                                   |
| `EPOLLERR` / `EPOLLHUP` | 错误 / 挂起（总会报告，无需注册）                       |
| `EPOLLET`               | **边沿触发**（见下）                             |
| `EPOLLONESHOT`          | 触发一次后自动禁用，需 `MOD` 重新武装（多线程避免同一 fd 被并发处理） |
| `EPOLLEXCLUSIVE`        | 多个 epoll 监视同一 fd 时只唤醒一个（缓解惊群）            |

## 内核实现

``` mermaid
flowchart TD
    A["epoll_create：创建 eventpoll 对象 含 红黑树 rbr 与 就绪链表 rdllist"] --> B["epoll_ctl ADD：fd 的 epitem 插入红黑树 并在该 fd 的等待队列上挂回调 ep_poll_callback"]
    B --> C["数据到达 fd：内核唤醒 fd 的等待队列 调用 ep_poll_callback"]
    C --> D["把对应 epitem 加入就绪链表 rdllist 并唤醒阻塞的 epoll_wait"]
    D --> E["epoll_wait 返回：只遍历就绪链表 把事件拷贝给用户"]
```

图中：

  - **红黑树**存放所有被监视的 fd（`epitem`），增删查 O(log n)；**就绪链表**只存"已经就绪"的 fd。
  - 注册时，epoll 在目标 fd（套接字、管道…）的**等待队列**上挂一个**回调**；数据到达（如网卡收包放入套接字队列，见
    [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)）时，内核唤醒等待队列，回调把该
    fd 放入就绪链表。
  - `epoll_wait` 只需要检查就绪链表，**不扫描所有 fd**，所以与监视总数无关。
  - 这与"进程在 `read` 上阻塞"的等待队列机制是同一套，见 [线程与
    futex](0369_Linux_Kernel_Futex.md)。

## 水平触发（LT）与边沿触发（ET）

| 模式                     | 行为                                               | 编程要求                                                      |
| ---------------------- | ------------------------------------------------ | --------------------------------------------------------- |
| **水平触发（LT，默认）**        | 只要 fd **仍处于就绪状态**（缓冲区里还有数据），每次 `epoll_wait` 都会报告 | 简单安全：没读完下次还会通知                                            |
| **边沿触发（ET，`EPOLLET`）** | 只在状态**变化的瞬间**（从无数据到有数据）通知**一次**                  | 必须使用**非阻塞 fd**，并**循环读/写直到返回 `EAGAIN`**，否则剩余数据不会再被通知（"饿死"） |

``` c
// 边沿触发的正确读法
for (;;) {
    ssize_t n = read(fd, buf, sizeof buf);
    if (n > 0) { process(buf, n); continue; }
    if (n == 0) { close_conn(fd); break; }                       // 对端关闭
    if (errno == EAGAIN || errno == EWOULDBLOCK) break;          // 读空了
    if (errno == EINTR) continue;
    handle_error(); break;
}
```

ET 减少重复通知、适合高性能；LT 更不容易出错。多数库（libevent/libuv/Netty）封装好了差异。

## 完整的最小 echo 服务器骨架

``` c
int lfd = socket(AF_INET, SOCK_STREAM | SOCK_NONBLOCK, 0);
/* bind, listen ... */
int ep = epoll_create1(0);
struct epoll_event e = { .events = EPOLLIN, .data.fd = lfd };
epoll_ctl(ep, EPOLL_CTL_ADD, lfd, &e);

struct epoll_event evs[128];
for (;;) {
    int n = epoll_wait(ep, evs, 128, -1);
    for (int i = 0; i < n; i++) {
        int fd = evs[i].data.fd;
        if (fd == lfd) {                                    // 新连接
            int c = accept4(lfd, NULL, NULL, SOCK_NONBLOCK);
            struct epoll_event ce = { .events = EPOLLIN | EPOLLRDHUP, .data.fd = c };
            epoll_ctl(ep, EPOLL_CTL_ADD, c, &ce);
        } else if (evs[i].events & (EPOLLRDHUP | EPOLLHUP | EPOLLERR)) {
            close(fd);                                       // 关闭会自动从 epoll 移除
        } else if (evs[i].events & EPOLLIN) {
            char buf[4096]; ssize_t r = read(fd, buf, sizeof buf);
            if (r > 0) write(fd, buf, r); else if (r == 0) close(fd);
        }
    }
}
```

## 多线程与惊群

  - **每线程一个 epoll**（线程独占一部分连接，`SO_REUSEPORT`
    让内核把新连接分到各线程的监听套接字）：无锁、扩展性最好（Nginx、Envoy
    的模型）。
  - **共享一个 epoll、多线程 `epoll_wait`**：需 `EPOLLONESHOT` 防止同一 fd 被多线程同时处理；或
    `EPOLLEXCLUSIVE` 减少**惊群**（一个事件唤醒多个线程却只有一个能处理）。
  - 监听套接字的惊群：`accept` 在新内核已改进；`SO_REUSEPORT` 是推荐方案。

## 陷阱与注意

| 陷阱                               | 说明                                                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **普通文件不支持 epoll**                | 磁盘文件总是"就绪"，`epoll_ctl ADD` 返回 `EPERM`；文件 I/O 用线程池或 [io\_uring](0402_Linux_Kernel_Network_iouring.md)          |
| fd 关闭语义                          | 如果 fd 被 `dup`/`fork` 复制，关闭一个副本不会从 epoll 中移除；关闭**所有**副本才移除，建议先 `EPOLL_CTL_DEL` 再 `close`                       |
| 内存与上限                            | `/proc/sys/fs/epoll/max_user_watches`（每用户可监视 fd 数，与内存相关），超限 `ENOSPC`                                          |
| ET 漏事件                           | 没读完、或事件处理过程中状态又变化；严格循环到 `EAGAIN`                                                                              |
| 同一进程多个 epoll 监视同一 fd             | 可行，但注意重复处理                                                                                                    |
| 与 `timerfd`/`signalfd`/`eventfd` | 把定时器、信号、通知变成 fd 放入 epoll，统一事件循环，见 [hrtimer](0380_Linux_Kernel_hrtimer.md)、[信号机制](0370_Linux_Kernel_Signal.md) |

## 观察与排错

``` bash
strace -f -e trace=epoll_create1,epoll_ctl,epoll_wait,epoll_pwait -p <pid> -T       # 见 strace 文章
sudo cat /proc/<pid>/fdinfo/<epfd>           # tfd: 5 events: 19 data: ...  列出被监视的 fd
ls -l /proc/<pid>/fd | grep eventpoll
sudo cat /proc/sys/fs/epoll/max_user_watches
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_epoll_wait { @[comm] = count(); }'    # 见 eBPF 与 bpftrace
ulimit -n                                     # fd 上限，见 ulimit 文章
```

  - 进程大部分时间阻塞在 `epoll_wait` 是**正常的空闲状态**（见 [off-CPU
    分析](0341_Tools_Perf_OffCPU.md) 中的说明）。
  - CPU 高、`epoll_wait` 一直立即返回：busy loop，可能是 LT 模式下没处理完就绪 fd，或 `EPOLLOUT`
    一直注册（缓冲区总是可写）而没有数据要发——**只在有待发送数据时才注册 `EPOLLOUT`**。

## 常见问题

1.  **`epoll_wait` 返回后读不到数据**：LT 下并发处理、其他线程已读走；或 `EPOLLHUP`。
2.  **ET 模式下连接"卡住"**：没读到 `EAGAIN` 就停了。
3.  **`epoll_ctl: Operation not permitted`**：fd 是普通文件/目录。
4.  **连接数上去后 CPU 高**：LT + 频繁 `EPOLLOUT`、单线程成为瓶颈；多线程/多进程 +
    `SO_REUSEPORT`。
5.  **和 `io_uring` 的区别**：epoll 告诉你"**可以读了**"，你再发起
    `read`（两次系统调用）；io\_uring 直接**提交读操作**并等完成，可批量，见
    [io\_uring](0402_Linux_Kernel_Network_iouring.md)。
6.  **Windows/macOS
    的对应**：IOCP、kqueue；跨平台库（libuv、libevent、Boost.Asio）封装差异。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「8
内核网络栈」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [io\_uring](0402_Linux_Kernel_Network_iouring.md)
  - [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)
  - [strace](0343_Tools_Trace_strace.md)
  - [ulimit](0041_Tools_OS_ulimit.md)
