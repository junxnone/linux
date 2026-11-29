-----

| Title     | Linux Kernel ForkExecClone                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:50:13Z`                               |
| Updated @ | `2026-11-29T17:50:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/368) |

-----

# fork exec clone

Linux 创建新进程的方式很特别：**不是"一步创建一个新程序"，而是分两步**——先用 `fork`/`clone`
**复制**出一个新任务，再用 `exec` **替换**其执行的程序。三个系统调用
`fork`、`exec`、`clone` 构成了进程/线程创建的核心，Shell
启动命令、服务器创建子进程、`pthread_create`
创建线程，都建立在它们之上。进程在内核中的表示见
[task\_struct](0367_Linux_Kernel_TaskStruct.md)。

## 整体流程：Shell 运行一个命令

``` mermaid
sequenceDiagram
    participant S as Shell 进程
    participant C as 子进程
    participant K as 内核
    S->>K: fork() 或 clone()
    K-->>S: 返回子进程 PID
    K-->>C: 在子进程中返回 0
    C->>C: 设置重定向 管道 环境
    C->>K: execve("/bin/ls", args, env)
    K-->>C: 用新程序替换进程映像 从 main 开始运行
    S->>K: wait4(pid) 等待子进程结束
    C->>K: exit(status)
    K-->>S: 返回子进程退出状态 回收
```

图中：

  - `fork` 创建一个与父进程几乎相同的子进程；**同一份代码从 `fork` 之后继续执行**，通过返回值区分：父进程得到子进程
    PID，子进程得到 0。
  - 子进程随后调用 `exec` **加载并运行另一个程序**，原有的代码/数据被替换；重定向、管道、环境变量等都是在 fork 与
    exec **之间**由子进程设置的，这正是 Shell 实现 `>`、`|` 的方式，见
    [重定向](0183_Tools_Shell_Redirect.md)、[管道](0185_Tools_Shell_Pipe.md)。
  - 父进程用 `wait` 等待并**回收**子进程，否则子进程退出后成为僵尸，见
    [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)。

## fork：复制进程

``` c
#include <unistd.h>
#include <sys/wait.h>
#include <stdio.h>
int main(void) {
    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {                       // 子进程
        printf("child  pid=%d ppid=%d\n", getpid(), getppid());
        _exit(0);
    }
    printf("parent pid=%d child=%d\n", getpid(), pid);   // 父进程
    waitpid(pid, NULL, 0);                                // 回收子进程
    return 0;
}
```

`fork()` 之后，父子是**独立**的进程：各有自己的
PID、独立的地址空间（初始内容相同）、共享打开的文件（文件描述符被复制，指向同一个打开文件描述，**共享偏移**）。

### 写时复制（Copy-On-Write）

如果 `fork` 真的复制整个地址空间，大进程会非常慢。Linux 用 **COW**：

``` mermaid
flowchart LR
    A["fork 前：父进程页表 指向物理页 A B C"] --> B["fork 后：父子页表 都指向同样的物理页 且标记为只读 COW"]
    B --> C["任一方写某页：触发缺页异常 内核复制该页 给写入者 私有副本"]
```

图中：

  - `fork` 只**复制页表**（不复制数据），并把所有可写页标为只读+COW；父子**共享**物理页，所以 fork
    很快，也很省内存。
  - 当任一进程**写入**某页时，MMU 触发缺页异常，内核为该进程分配新页、复制内容，再让写操作继续；只有真正被修改的页才会复制，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。
  - 这也是 `fork + exec` 高效的原因：子进程马上 `exec` 丢弃旧地址空间，几乎没有页被复制。
  - 代价：大内存进程 `fork` 仍需复制庞大的页表（Redis `BGSAVE`、`fork` 大堆程序时的延迟毛刺），可用
    `vfork`/`posix_spawn`、大页（页表更小）缓解，见
    [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)。

## exec：替换程序

``` c
execl("/bin/ls", "ls", "-l", NULL);        // 成功则不返回；失败返回 -1
execvp("ls", argv);                         // 在 PATH 中查找，见 环境变量与 PATH
execve(path, argv, envp);                   // 系统调用本体，其他是 libc 封装
```

`execve` 做的事：

1.  检查文件是否可执行（权限、格式：ELF、`#!` 脚本），处理 setuid 位，见
    [特殊权限](0203_Linux_Permission_Special.md)。
2.  **丢弃**当前的用户地址空间，建立新的：映射新程序的代码/数据段、栈、动态链接器 `ld.so`（动态链接程序）。
3.  保留：**PID**、**打开的文件描述符**（除非设了 `FD_CLOEXEC`/`O_CLOEXEC`）、环境（由 `envp`
    指定）、当前目录、信号屏蔽等；信号处理函数被重置为默认。
4.  从新程序的入口（`_start`）开始执行，之后 [vDSO](0365_Linux_Kernel_vDSO.md) 与
    [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md) 被重新建立。

`exec` 成功后**原程序不再存在**，所以不会"返回"；脚本文件的 shebang（`#!/bin/bash`）也是 `exec`
识别并启动解释器的，见 [脚本基础](0214_Tools_Shell_Script_Basic.md)。

## clone：更灵活的底层接口

`fork`、`vfork`、`pthread_create` 在内核里都是通过 **`clone`**（现在是 `clone3`，最终到
`kernel_clone()`）实现的，区别只是传入的**标志（flags）**决定**共享哪些资源**：

| 标志                                                                                  | 含义                   | 效果                                                            |
| ----------------------------------------------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| `CLONE_VM`                                                                          | 共享地址空间               | 不共享则 COW 复制（fork 行为）；共享则是**线程**                               |
| `CLONE_FS`                                                                          | 共享根目录、当前目录、umask     |                                                               |
| `CLONE_FILES`                                                                       | 共享文件描述符表             | 不共享则复制（fork）                                                  |
| `CLONE_SIGHAND`                                                                     | 共享信号处理函数             | 线程需要，需配合 `CLONE_VM`                                           |
| `CLONE_THREAD`                                                                      | 放入同一线程组              | 得到相同的 `tgid`，成为"线程"                                           |
| `CLONE_PARENT`                                                                      | 新任务的父进程是调用者的父进程      |                                                               |
| `CLONE_NEWPID` / `NEWNS` / `NEWNET` / `NEWUTS` / `NEWIPC` / `NEWUSER` / `NEWCGROUP` | **创建新的命名空间**         | 容器的基础，见 [namespace](0411_Linux_Kernel_Container_Namespace.md) |
| `CLONE_VFORK`                                                                       | 父进程暂停直到子进程 exec/exit | `vfork` 行为                                                    |
| `CLONE_SETTLS`                                                                      | 设置线程本地存储             | pthread 使用                                                    |

``` mermaid
flowchart TD
    CL["clone(flags)"] --> F["fork = clone(SIGCHLD)：什么都不共享 COW 复制"]
    CL --> T["pthread_create = clone(CLONE_VM | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_THREAD | ...)：共享一切"]
    CL --> V["vfork = clone(CLONE_VM | CLONE_VFORK | SIGCHLD)：共享地址空间 父暂停"]
    CL --> N["容器进程 = clone(CLONE_NEWPID | CLONE_NEWNS | CLONE_NEWNET | ...)：新命名空间"]
```

图中：

  - 进程、线程、容器进程在内核里**同一机制**，只是 `clone` 标志不同；这就是"Linux
    里线程就是共享更多资源的进程"的含义，见 [线程与
    futex](0369_Linux_Kernel_Futex.md)。
  - `unshare`（让当前进程脱离某些共享）、`setns`（加入已有命名空间）与 `clone` 的 `NEW*` 标志对应，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)。

## 内核中的实现要点

`kernel_clone()` → `copy_process()`：

1.  分配新的 `task_struct` 与内核栈，复制父任务字段。
2.  按标志**复制或共享**：`copy_mm`（地址空间）、`copy_files`、`copy_fs`、`copy_sighand`、`copy_signal`、`copy_namespaces`、`copy_thread`（设置寄存器，使子任务返回
    0）。
3.  分配新 PID（在对应 PID 命名空间内），加入父子链表。
4.  初始化调度实体，`wake_up_new_task()` 让它进入运行队列，见 [CFS 与
    EEVDF](0372_Linux_Kernel_Sched_CFS.md)。

<!-- end list -->

``` bash
strace -f -e trace=clone,clone3,execve,wait4 bash -c 'ls'       # 观察 Shell 如何创建进程，见 strace 文章
sudo bpftrace -e 'tracepoint:sched:sched_process_fork { printf("%s %d -> %d\n", args->parent_comm, args->parent_pid, args->child_pid); }'
sudo execsnoop-bpfcc                                              # 谁在创建新进程，见 BCC 工具集
```

## 相关调用与库函数

| 函数                          | 说明                                                                    |
| --------------------------- | --------------------------------------------------------------------- |
| `fork()`                    | 复制进程（COW）                                                             |
| `vfork()`                   | 子进程**借用**父进程地址空间，父进程挂起直到子 exec/exit；子进程里只能 `exec` 或 `_exit`，否则危险；历史产物 |
| `posix_spawn()`             | `fork+exec` 的高层封装，实现常用 `vfork`/`CLONE_VM`，**更高效更安全**，推荐用于仅为启动新程序      |
| `system(cmd)`               | 内部 fork + `exec sh -c cmd`，注意 Shell 注入风险                              |
| `popen()`                   | fork + 管道 + exec                                                      |
| `daemon()`                  | 双 fork 脱离终端（传统守护进程做法，现多交给 systemd）                                    |
| `wait`/`waitpid`/`waitid`   | 等待并回收子进程，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)                  |
| `exit`/`_exit`/`exit_group` | 终止进程（`exit_group` 终止整个线程组）                                            |

## 资源限制与失败

`fork`/`clone` 可能失败：

| errno    | 原因                                                                                                                                                                |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `EAGAIN` | 达到进程数上限：`RLIMIT_NPROC`（`ulimit -u`）、`kernel.pid_max`、`threads-max`、cgroup `pids.max`，见 [ulimit](0041_Tools_OS_ulimit.md)、[sysctl 参数](0357_Linux_Kernel_sysctl.md) |
| `ENOMEM` | 内核内存不足（分配 task\_struct、页表、栈）                                                                                                                                      |
| `EPERM`  | 创建命名空间需要权限（`CAP_SYS_ADMIN` 或用户命名空间）                                                                                                                               |

"fork bomb"（`:(){ :|:& };:`）就是不断 fork 耗尽进程表；用 cgroup `pids.max` 或
`ulimit -u` 防护，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 常见问题

1.  **子进程里修改变量不影响父进程**：独立地址空间（COW），要共享需用共享内存/管道，见 [IPC
    总览](0086_Linux_IPC.md)。
2.  **fork 后文件偏移互相影响**：两个进程共享同一个打开文件描述，`read/write` 共用偏移；需要独立偏移时重新
    `open`。
3.  **多线程程序 fork 的陷阱**：只有调用 `fork`
    的那个线程会被复制，其他线程消失，若它们持有锁，子进程中该锁永久被占，所以多线程程序里
    fork 后应尽快 `exec`，或只调用异步信号安全函数。
4.  **`exec` 之后 fd 泄漏给新程序**：用 `O_CLOEXEC` 打开文件，避免描述符泄漏（安全隐患），见
    [lsof](0252_Tools_Process_lsof.md)。
5.  **大进程 fork 很慢**：页表复制开销，用 `posix_spawn`/`vfork`，或预先创建工作进程（pre-fork）。
6.  **子进程变僵尸**：父进程没有 `wait`，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)。

## 相关文章

  - [task\_struct](0367_Linux_Kernel_TaskStruct.md)
  - [线程与 futex](0369_Linux_Kernel_Futex.md)
  - [namespace](0411_Linux_Kernel_Container_Namespace.md)
  - [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)
