-----

| Title     | Tools OS iotop                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:20:05Z`                               |
| Updated @ | `2026-11-29T17:20:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/324) |

-----

# iotop

`iotop` 类似 `top`，但显示的是**每个进程（线程）的磁盘 I/O 速率**。`iostat` 告诉你"哪块盘忙"，iotop
告诉你"**是谁**在读写磁盘"。磁盘 `await` 高、`iowait` 高、系统卡顿时，用它找出元凶。

## 安装与权限

``` bash
sudo apt install iotop            # Debian / Ubuntu（Python 版）
sudo dnf install iotop            # RedHat 系
sudo iotop                        # 需要 root（或 CAP_NET_ADMIN 等）才能读取 I/O 统计
```

较新的系统还提供 C 实现的 `iotop-c`，功能相近、开销更小。

## 基本用法

``` bash
sudo iotop                        # 交互界面
sudo iotop -o                     # 只显示正在进行 I/O 的进程（最常用）
sudo iotop -oP                    # -P：只显示进程（不显示每个线程）
sudo iotop -oa                    # -a：累计统计（自 iotop 启动以来的总量），找总写入量最大者
sudo iotop -b -n 3 -d 2           # 批处理模式：每 2 秒一次共 3 次，便于重定向保存
sudo iotop -u alice               # 只看某用户
sudo iotop -p 1234                # 只看某进程
sudo iotop -k                     # 以 KB 为单位
sudo iotop -t                     # 显示时间戳
```

## 输出解读

``` text
Total DISK READ:  0.00 B/s | Total DISK WRITE: 45.20 M/s
Current DISK READ: 0.00 B/s | Current DISK WRITE: 52.00 M/s
  TID  PRIO  USER   DISK READ  DISK WRITE  SWAPIN     IO>    COMMAND
 4321  be/4  mysql    0.00 B/s   30.5 M/s   0.00 %  85.20 % mysqld
 5678  be/4  root     0.00 B/s   14.7 M/s   0.00 %  10.00 % rsync -a /data /backup
```

| 字段                         | 含义                                                                  |
| -------------------------- | ------------------------------------------------------------------- |
| `Total DISK READ/WRITE`    | 内核所有进程读写的合计                                                         |
| `Current DISK READ/WRITE`  | 当前实际发往磁盘的速率（可能与 Total 不同，因为有缓存与延迟写入）                                |
| `TID` / `PID`              | 线程 / 进程 ID                                                          |
| `PRIO`                     | I/O 优先级：`be/4` = best-effort 类优先级 4，`rt` 实时，`idle` 空闲类，见下文 `ionice` |
| `DISK READ` / `DISK WRITE` | 该进程的读/写速率                                                           |
| `SWAPIN`                   | 进程把时间花在**换入**上的百分比（内存不足的信号）                                         |
| `IO>`                      | 进程**等待 I/O 的时间百分比**（越高越说明被 I/O 拖慢）                                  |
| `COMMAND`                  | 命令行                                                                 |

## 注意：iotop 看到的是什么

  - 统计对象是**实际发往块设备的
    I/O**（以及部分页缓存相关），因此写入大文件时，进程"写完"了但数据可能还在页缓存里，**稍后由内核线程（`kworker`、`jbd2`）刷盘**，这时
    iotop 里显示的是 `[kworker/u8:3-flush-8:0]` 或 `jbd2/sda1-8`，不是发起写入的进程。
  - 进程写了数据，但还没刷盘时，**短时间内 iotop 可能看不到**——要结合 `Dirty`
    脏页统计（`/proc/meminfo`）与 `vmstat` 的 `bo`，见
    [页缓存与写回](0393_Linux_Kernel_Writeback.md)。
  - `-a` 累计模式更容易抓到"总共写了多少"，对找批量写入的元凶很有用。

<!-- end list -->

``` mermaid
flowchart LR
    A["应用 write 写入"] --> B["页缓存 Dirty 脏页（内存）"]
    B -->|"稍后 内核线程 writeback 或 fsync"| C["块设备 实际落盘"]
    C --> D["iotop / iostat 统计"]
```

图中：

  - 应用写入先进入页缓存（内存），立即返回；落盘由内核异步完成（或应用调用 `fsync` 强制）。
  - 所以进程的写入与磁盘的写入在**时间上有错位**，也可能归属到内核线程名下；`fsync` 调用频繁的应用则会直接感受到磁盘延迟。

## 交互命令

| 按键      | 作用                      |
| ------- | ----------------------- |
| `o`     | 切换"只显示有 I/O 的进程"        |
| `p`     | 切换进程/线程视图               |
| `a`     | 切换累计模式                  |
| `r`     | 反转排序                    |
| `←` `→` | 更改排序列                   |
| `i`     | 设置选中进程的 I/O 优先级（ionice） |
| `q`     | 退出                      |

## 配套：ionice 控制 I/O 优先级

``` bash
ionice -p 5678                       # 查看
sudo ionice -c 3 -p 5678             # 改为 idle 类：只在磁盘空闲时才进行 I/O
sudo ionice -c 2 -n 7 -p 5678        # best-effort 类，优先级 7（最低）
ionice -c 3 rsync -a /data /backup   # 以 idle 类启动
nice -n 19 ionice -c 3 tar czf ...   # 与 CPU 优先级配合，见 nice renice 文章
```

I/O 优先级只对支持的调度器有效（`bfq`、`mq-deadline`、旧的 `cfq`）；NVMe 常用的 `none`
调度器下基本无效。更强的限制用 cgroup 的 `io.max`，见 [cgroup
v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 替代与补充工具

| 工具                           | 用途                                                                                       |
| ---------------------------- | ---------------------------------------------------------------------------------------- |
| `pidstat -d`                 | 按进程显示读写，**输出规整**，可长期记录，见 [pidstat](0309_Tools_OS_pidstat.md)                             |
| `iostat -x`                  | 磁盘级别指标，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)                                     |
| `blktrace` / `biosnoop`（BCC） | **每个请求**的追踪，见 [blktrace](0325_Tools_Perf_blktrace.md)、[BCC 工具集](0348_Tools_Trace_BCC.md) |
| `lsof`                       | 进程打开了哪些文件，见 [lsof](0252_Tools_Process_lsof.md)                                           |
| `fatrace`                    | 实时显示文件访问事件（谁访问了哪些文件）                                                                     |
| `inotifywait`                | 监视文件系统事件                                                                                 |
| `bpftrace`                   | 自定义追踪，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)                                  |
| `fuser -vm /mnt/data`        | 谁在使用某个挂载点                                                                                |

## 典型排查流程

``` bash
iostat -xz 1 3                       # 1. 哪块盘忙（await 高 / aqu-sz 深）
sudo iotop -oP                       # 2. 谁在读写
sudo pidstat -d 1 3                  # 3. 用 pidstat 记录并对比
sudo lsof -p <pid> | grep -E 'REG|DIR'      # 4. 它在读写哪些文件
sudo strace -p <pid> -e trace=read,write,fsync -T      # 5. 具体调用与耗时（谨慎，开销大），见 strace 文章
```

找到进程后判断是否**正常业务**（数据库写入、日志）还是**异常**（备份、扫描、循环写日志、泄漏的临时文件），再决定限速（ionice/cgroup）、调度（错峰）或修复。

## 常见问题

1.  **`Netlink error: Operation not supported`/`CONFIG_TASK_DELAY_ACCT
    not enabled`**：内核未启用延迟统计，`echo 1 | sudo tee
    /proc/sys/kernel/task_delayacct`，或启动参数加 `delayacct`，见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)。
2.  **总写入速率很高却找不到进程**：可能是内核线程在刷盘（`kworker`、`jbd2`、`btrfs-transaction`），根因是某个进程大量写入脏页。
3.  **iotop 里看不到磁盘活动但 `iostat` 有**：活动来自文件系统元数据/日志、交换、或其他设备类型（NFS）。
4.  **容器中使用**：需要权限，看到的是宿主机的进程；容器级 I/O 看 cgroup 的 `io.stat`。
5.  **想长期记录**：`sudo iotop -b -o -d 5 -t >> iotop.log`，或用 `pidstat
    -d`、监控系统。

## 相关文章

  - [iostat](0045_Tools_OS_iostat.md)
  - [iostat 详解](0323_Tools_OS_iostat_Detail.md)
  - [USE 方法](0300_Linux_Perf_USE.md)
  - [页缓存与写回](0393_Linux_Kernel_Writeback.md)
