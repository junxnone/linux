-----

| Title     | Linux Perf fsync                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:13Z`                               |
| Updated @ | `2026-12-06T03:28:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/659) |

-----

# fsync 与数据持久性

`write()` 返回成功只表示数据进入了**内核页缓存**，**不保证落盘**。断电或崩溃可能丢数据。要保证持久性，应用需调用
`fsync` 等同步原语。数据库、消息队列的性能与可靠性核心都在这里。写回机制见
[页缓存与写回](0393_Linux_Kernel_Writeback.md)。

## 写路径中的缓冲层

``` mermaid
flowchart LR
    A["应用缓冲 stdio fwrite"] -->|fflush| B["内核页缓存 write 返回"]
    B -->|fsync fdatasync 或 回写线程| C["文件系统日志 与 块层"]
    C --> D["磁盘 控制器缓存 易失"]
    D -->|FLUSH FUA| E["非易失介质"]
```

图中：数据要经过**应用缓冲 → 页缓存 → 文件系统/块层 → 设备缓存 → 介质**。`fsync` 把它推过前几层并发出
flush；设备缓存是否真正持久取决于硬件（带断电保护的企业级 SSD 才可靠）。

## 同步原语

| 调用                   | 作用                           |
| -------------------- | ---------------------------- |
| `fflush(FILE*)`      | 刷应用缓冲到内核                     |
| `fsync(fd)`          | 数据 + 元数据落盘                   |
| `fdatasync(fd)`      | 数据落盘，元数据仅在影响读取时（如文件大小）       |
| `sync_file_range`    | 控制范围的回写，不保证持久                |
| `O_SYNC` / `O_DSYNC` | 每次 `write` 同步                |
| `O_DIRECT`           | 绕过页缓存（仍需 `fsync` 处理元数据/设备缓存） |
| `msync(MS_SYNC)`     | 刷 `mmap` 的脏页                 |
| `sync` / `syncfs`    | 全局 / 单文件系统                   |

## 创建与替换文件的正确做法

``` c
int fd = open("tmp", O_WRONLY|O_CREAT|O_TRUNC, 0644);
write(fd, buf, n);
fsync(fd);                       // 1 文件内容落盘
close(fd);
rename("tmp", "target");         // 2 原子替换
int dfd = open(".", O_DIRECTORY);
fsync(dfd);                      // 3 目录项（rename）落盘！
```

**漏掉对目录的 `fsync`，崩溃后 `rename` 可能丢失。** 这是许多存储软件的经典 bug。

## 测量 fsync 成本

``` bash
dd if=/dev/zero of=t bs=4k count=10000 oflag=dsync            # 每次写同步
fio --name=sync --rw=write --bs=4k --size=256m --fsync=1 --direct=0 --runtime=20 --time_based
sudo strace -T -e fsync,fdatasync -p <PID>                    # 单次耗时
sudo biosnoop ; sudo ext4slower 1                             # >1ms 的 ext4 操作
```

| 设备            | fsync 延迟（典型）      |
| ------------- | ----------------- |
| 机械盘           | 5–15 ms           |
| 消费级 SSD       | 0.1–2 ms（可能不真正持久） |
| 企业级 SSD（掉电保护） | 数十 µs             |
| 有电池缓存的 RAID 卡 | 很低（写入缓存）          |

## 降低成本而不丢安全

  - **组提交（group commit）**：数据库合并多个事务的 fsync（PostgreSQL
    `commit_delay`、MySQL `binlog_group_commit`）。
  - 使用 `fdatasync` 替代 `fsync`；预分配文件（`fallocate`）避免元数据更新。
  - WAL 放在低延迟独立设备；用带断电保护的 SSD。
  - 别用 `barrier=0` 或 `nobarrier`，除非硬件保证，见
    [文件系统挂载选项调优](0658_Linux_Perf_MountOpts.md)。
  - 数据库参数：PostgreSQL `synchronous_commit`、`wal_sync_method`；MySQL
    `innodb_flush_log_at_trx_commit`；Redis `appendfsync`。

## 验证真的持久

磁盘写缓存：`hdparm -W /dev/sda`；`nvme get-feature /dev/nvme0 -f 6`。可用
**`diskchecker.pl`** 做断电实验验证 fsync 行为是否被设备"撒谎"。

## 常见问题

  - "`fsync` 太慢"：看设备类型与文件系统日志；批量化。
  - `ext4` 在 `data=ordered` 下 `fsync` 可能刷出大量无关数据（历史上的 ext3 问题已改善）。
  - 容器/虚拟机：宿主的缓存模式（`cache=none/writeback`）决定了客户机 fsync 是否可靠。

## Reference

  - [Ensuring data reaches disk (LWN)](https://lwn.net/Articles/457667/)
  - `man 2 fsync`
