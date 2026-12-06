-----

| Title     | Linux Kernel ForkCost                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:39:14Z`                               |
| Updated @ | `2026-12-06T03:39:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/719) |

-----

# 进程创建的开销

创建进程（`fork`/`clone`/`posix_spawn`）比线程贵，且随**父进程内存大小**和**设置**变化。高频创建进程的服务（CGI、Shell
脚本循环、编译系统、`system()`）要了解开销来源与替代方案。机制见 [fork exec
clone](0368_Linux_Kernel_ForkExecClone.md)。

## fork 做了什么

``` mermaid
flowchart LR
    A["fork"] --> B["复制 task_struct 与 凭据 信号 文件描述符表"]
    B --> C["复制 mm_struct 页表 COW 标记为只读"]
    C --> D["设置 cgroup namespace 调度器信息"]
    D --> E["子进程加入运行队列"]
    E --> F["exec 阶段 丢弃 旧地址空间 加载新程序"]
```

图中：`fork` 不复制物理页，只**复制页表并标记写时复制（COW）**，但页表本身随进程内存大小增长；`exec`
之后又整体丢弃，是浪费。

## 开销来源

| 来源              | 说明                                                                  |
| --------------- | ------------------------------------------------------------------- |
| 页表复制            | 与映射的内存量成正比；**大进程（数十 GB）fork 可能耗时几十到几百毫秒**                           |
| COW 缺页          | fork 后父/子任何写都会触发缺页和复制（Redis RDB 的内存放大即此）                            |
| 文件描述符表复制        | fd 多时变慢                                                             |
| 地址空间销毁/创建       | `exec` 与 `exit` 时拆页表、TLB 刷新                                         |
| 动态链接            | 新程序启动时 `ld.so` 加载与重定位，见 [ELF 加载与动态链接](0717_Linux_Kernel_ELFLoad.md) |
| 调度与上下文切换        | 新进程首次运行的缓存冷启动                                                       |
| `exit` / `wait` | 回收资源、僵尸                                                             |
| 安全机制            | seccomp、LSM、audit 增加每次开销                                            |

## 测量

``` bash
# 1 万次 fork+exec /bin/true
time bash -c 'for i in $(seq 10000); do /bin/true; done'
perf stat -e context-switches,page-faults,cpu-migrations ./spawn_bench
strace -c -f ./prog 2>&1 | head                      # 系统调用统计 clone execve mmap
sudo bpftrace -e 'tracepoint:sched:sched_process_fork { @[comm] = count(); }'   # 谁在频繁 fork
cat /proc/<PID>/status | grep -E 'VmRSS|VmPTE'       # VmPTE 页表大小
```

典型：小进程 `fork+exec+wait` 约 **0.3–1 ms**；`vfork`/`posix_spawn` 约 0.1–0.3
ms；线程创建约 10–20 µs。

## 优化手段

| 手段                              | 说明                                                                                          |
| ------------------------------- | ------------------------------------------------------------------------------------------- |
| **`vfork()` / `posix_spawn()`** | 子进程**共享父进程地址空间**直到 `exec`，不复制页表；glibc `posix_spawn` 内部使用 `CLONE_VM\|CLONE_VFORK`，是启动外部程序的首选 |
| `clone3` + 标志                   | 按需共享资源（线程是 `CLONE_VM\|CLONE_FS\|...`）                                                       |
| `close_range()` / `O_CLOEXEC`   | 避免复制并泄漏大量 fd                                                                                |
| 预先 fork（进程池）                    | Nginx worker、`prefork` 模型、`gunicorn`：启动时创建，复用                                               |
| 线程池/协程                          | 同进程内并发，见 [协程与用户态线程](0718_Linux_Kernel_Coroutine.md)                                         |
| 避免 `system()`/`popen()` 热路径     | 每次启动 `sh`；改用库函数或直接 `posix_spawn`                                                            |
| 小的 fork server                  | 先 fork 出小进程，再由它创建子进程（Android Zygote、Chrome zygote 共享预加载页）                                   |
| Shell 脚本：用内建命令                  | 少用 `$(date)`、`expr`、`cat` 等外部命令，见 [字符串处理与参数展开](0513_Tools_Shell_Script_String.md)           |
| 静态链接/精简依赖                       | 缩短 `exec` 加载                                                                                |
| 巨型进程用 `MADV_DONTFORK`、大页        | 降低页表复制成本，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)                                     |

## 内核限制

``` bash
cat /proc/sys/kernel/pid_max ; cat /proc/sys/kernel/threads-max
ulimit -u                                           # 用户最大进程数，见 [ulimit](0041_Tools_OS_ulimit.md)
cat /sys/fs/cgroup/<g>/pids.max                     # cgroup 进程数限制
```

fork 失败 `EAGAIN`：进程数/PID/内存限制；`ENOMEM`：内存或 overcommit 策略。fork 炸弹防护用
`pids.max`、`ulimit -u`。

## 对比

| 创建方式                         | 典型耗时        | 说明     |
| ---------------------------- | ----------- | ------ |
| 创建线程 `pthread_create`        | 10–20 µs    | 共享地址空间 |
| `posix_spawn`/`vfork`+`exec` | 100–300 µs  | 无页表复制  |
| `fork`+`exec`（小进程）           | 300–1000 µs |        |
| `fork`（大内存父进程）               | 数 ms–数百 ms  | 页表复制   |
| 协程切换                         | 0.02–0.1 µs | 用户态    |

## Reference

  - [A fork() in the
    road](https://www.microsoft.com/en-us/research/publication/a-fork-in-the-road/)
  - `man 3 posix_spawn`
