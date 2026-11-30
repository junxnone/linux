-----

| Title     | Linux IPC MessageQueue                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:40:49Z`                               |
| Updated @ | `2026-11-30T02:40:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/405) |

-----

# 消息队列

**消息队列（message
queue）**让进程以**独立的、有边界的消息**为单位通信，而不是像管道那样的字节流。内核保存消息，发送者和接收者**无需同时在线**（异步）。Linux
提供两套接口：**POSIX 消息队列**（`mq_*`，现代、推荐）与 **System V
消息队列**（`msgget`/`msgsnd`/`msgrcv`，传统）。两套标准的差别见 [POSIX 与 System
V](0082_Linux_POSIX与SystemV.md)，IPC 总览见 [IPC 总览](0086_Linux_IPC.md)。

## 与管道的区别

| 对比     | 管道/FIFO        | 消息队列                                         |
| ------ | -------------- | -------------------------------------------- |
| 单位     | 字节流，无边界        | **消息**，有边界，一次收一条完整消息                         |
| 优先级/类型 | 无              | 支持（POSIX：优先级；SysV：消息类型 mtype）                |
| 持久性    | 随进程/打开者存在      | **内核持久**：创建后一直存在，直到显式删除或系统重启                 |
| 选择性接收  | 不能             | 可按优先级（POSIX 总取最高优先级）/按类型（SysV 取指定类型）         |
| 通知     | `poll`/`epoll` | POSIX 支持 `mq_notify` 异步通知、也可 `epoll`（队列是 fd） |

## POSIX 消息队列

``` c
#include <mqueue.h>
struct mq_attr attr = { .mq_maxmsg = 10, .mq_msgsize = 256 };
mqd_t q = mq_open("/myq", O_CREAT | O_RDWR, 0644, &attr);      // 名字必须以 / 开头

mq_send(q, "hello", 6, 1);                                     // 消息、长度、优先级（0 最低）

char buf[256]; unsigned prio;
ssize_t n = mq_receive(q, buf, sizeof buf, &prio);             // 总是先收到最高优先级（同级先进先出）；buf 必须 ≥ mq_msgsize

mq_close(q);
mq_unlink("/myq");                                              // 删除队列名
```

要点：

  - 队列名形如 `/name`，通过 `mq_open` 打开；编译需 `-lrt`（旧 glibc）。
  - `mq_attr`：`mq_maxmsg`（队列最多消息数）、`mq_msgsize`（单条最大字节数），创建时固定；`mq_receive`
    的缓冲区必须**不小于** `mq_msgsize`，否则 `EMSGSIZE`。
  - **阻塞行为**：队列满时 `mq_send` 阻塞，空时 `mq_receive` 阻塞；`O_NONBLOCK` 则返回
    `EAGAIN`；带超时版本 `mq_timedsend/mq_timedreceive`。
  - **异步通知**：`mq_notify`
    在队列从空变非空时通过**信号**或**线程回调**通知（只通知一个进程，一次性，需重新注册）。
  - 队列在 Linux 上是 **文件描述符**，可用
    [epoll](0401_Linux_Kernel_Network_epoll.md)/`select` 监视可读。
  - 内核实现：消息队列在 **mqueue 文件系统**（`mqueue`）中，用红黑树按优先级组织消息。

<!-- end list -->

``` bash
sudo mkdir -p /dev/mqueue && sudo mount -t mqueue none /dev/mqueue    # 挂载后可像文件一样查看（多数系统已挂载）
ls -l /dev/mqueue/
cat /dev/mqueue/myq                 # QSIZE:6 NOTIFY:0 SIGNO:0 NOTIFY_PID:0 —— 队列状态
cat /proc/sys/fs/mqueue/msg_max /proc/sys/fs/mqueue/msgsize_max /proc/sys/fs/mqueue/queues_max      # 系统限制
ulimit -q                            # RLIMIT_MSGQUEUE：每用户所有队列占用字节上限，见 ulimit 文章
```

## System V 消息队列

``` c
#include <sys/msg.h>
key_t key = ftok("/tmp/mq.key", 'A');               // 由路径与项目号生成键
int id = msgget(key, IPC_CREAT | 0666);

struct { long mtype; char mtext[128]; } m = { .mtype = 1 };
strcpy(m.mtext, "hello");
msgsnd(id, &m, strlen(m.mtext) + 1, 0);

msgrcv(id, &m, sizeof m.mtext, 1, 0);               // 第 4 个参数：msgtyp——0 取第一条；>0 取该类型的第一条；<0 取类型 ≤ |msgtyp| 中最小的
msgctl(id, IPC_RMID, NULL);                          // 删除
```

``` bash
ipcs -q                              # 列出 System V 消息队列
ipcs -q -l                           # 系统限制
ipcrm -q <msqid>                     # 删除指定队列
cat /proc/sysvipc/msg
cat /proc/sys/kernel/msgmax /proc/sys/kernel/msgmnb /proc/sys/kernel/msgmni     # 单条最大/队列字节上限/队列数，见 sysctl 参数
```

特点：用**整数键**标识，不是文件描述符（不能直接 `epoll`），`mtype`
允许**选择性接收**，队列**不会随进程退出而消失**（容易残留，需
`ipcrm` 清理）。

## 两套接口对比

| 对比      | POSIX（`mq_*`）           | System V（`msg*`） |
| ------- | ----------------------- | ---------------- |
| 标识      | 路径名 `/name`             | 整数键（`ftok`）/ id  |
| 与 fd 集成 | **是**（可 poll/epoll）     | 否                |
| 排序依据    | 优先级（高优先先出）              | 消息类型（可选择性取）      |
| 异步通知    | `mq_notify`             | 无                |
| 管理工具    | `/dev/mqueue`、`ls`、`rm` | `ipcs`、`ipcrm`   |
| 推荐      | **新代码优先**               | 遗留系统兼容           |

## 内核记账与限制

  - 消息队列占用的是**内核内存**；POSIX 队列受 `RLIMIT_MSGQUEUE` 与 `fs.mqueue.*`
    限制，System V 受 `kernel.msg*` 限制，超限时 `mq_open`/`msgget` 返回
    `ENOSPC`/`EMFILE`。
  - 容器：IPC 命名空间隔离，不同容器的消息队列互不可见，`docker run --ipc=host/container:x` 共享，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)。
  - 队列不会自动清理：程序异常退出会遗留队列和其中的消息，须在启动/运维脚本中清理。

## 适用场景与替代

| 场景                          | 建议                                                                                        |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| 同机进程之间传递**结构化、需保序/优先级**的小消息 | POSIX 消息队列                                                                                |
| 双向请求-响应、与网络服务统一             | [Unix domain socket](0406_Linux_IPC_UnixSocket.md)（`SOCK_SEQPACKET`/`SOCK_DGRAM` 也保留消息边界） |
| 大量数据                        | [共享内存](0087_Linux_IPC_SharedMemory.md) + 同步原语                                             |
| 跨主机、持久化、复杂路由                | 专业消息中间件（RabbitMQ、Kafka、Redis Stream、NATS），消息队列是本机内核机制                                     |
| 与 systemd/桌面总线              | D-Bus                                                                                     |

## 常见问题

1.  **`mq_receive: Message too long`**：接收缓冲小于 `mq_msgsize`。
2.  **`mq_open: No such file or directory`**：名字没有以 `/` 开头，或 mqueue
    未挂载/队列不存在。
3.  **`Too many open files`/`ENOSPC`**：队列数或字节配额超限，调
    `fs.mqueue.*`、`ulimit -q`。
4.  **残留队列占用内存**：`ipcs -q` 清理；POSIX 的 `rm /dev/mqueue/xxx` 或
    `mq_unlink`。
5.  **多个读者竞争**：一条消息只被一个读者取走，不是广播；广播需每个读者独立队列或 pub/sub 中间件。
6.  **想知道队列里有多少条**：`mq_getattr` 的 `mq_curmsgs`，或读取 `/dev/mqueue/name` 的
    QSIZE（字节）。

## 相关文章

  - [IPC 总览](0086_Linux_IPC.md)
  - [POSIX 与 System V](0082_Linux_POSIX与SystemV.md)
  - [管道与 FIFO](0404_Linux_IPC_Pipe.md)
  - [信号量](0088_Linux_IPC_Semaphore.md)
