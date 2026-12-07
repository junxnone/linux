-----

| Title     | Linux Practice InterviewQA                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:34:54Z`                               |
| Updated @ | `2026-12-07T04:00:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/943) |

-----

# Linux 面试题

Linux 运维/开发面试的高频题，按主题整理，每题给出回答要点。内核层面的题见
[内核面试题](0944_Linux_Practice_KernelInterviewQA.md)，命令见
[命令速查表](0945_Linux_Practice_CheatSheet.md)。

## 基础与进程

| 问题                     | 要点                                                     |
| ---------------------- | ------------------------------------------------------ |
| 进程与线程的区别               | 进程有独立地址空间；线程共享地址空间，Linux 里线程是共享资源的 task（`clone`）       |
| 僵尸进程与孤儿进程              | 僵尸：子进程已退出父进程未 `wait`，占 PID；孤儿：父进程先退出，被 init/systemd 收养 |
| 如何查看进程占用的端口            | `ss -tlnp`、`lsof -i :80`                               |
| `kill -9` 与 `kill -15` | 9 为 SIGKILL 不可捕获；15 为 SIGTERM 可清理退出                    |
| 软链接与硬链接                | 硬链接共享 inode，不能跨文件系统、不能指向目录；软链接是独立文件存路径                 |
| 平均负载 load average      | 运行队列 + 不可中断睡眠（D）的平均数，不等于 CPU 利用率                       |

## 存储与文件系统

  - `df` 满但 `du` 看不到：被删除的文件仍被进程打开，`lsof +L1` 查找，重启进程释放。
  - inode 耗尽：`df -i`，大量小文件。
  - LVM 扩容：`lvextend -r -L +10G /dev/vg/lv`（`-r` 同时扩文件系统）。
  - ext4 与 xfs 区别：xfs 适合大文件、只能扩不能缩；ext4 可缩。

## 网络

  - TCP 三次握手、四次挥手；`TIME_WAIT` 的作用与处理（`tcp_tw_reuse`、连接池）。
  - 一个请求访问网页经历：DNS → TCP → TLS → HTTP，可用 `curl -w` 分段计时。
  - 排查连不通：`ping` → `traceroute`/`mtr` → `ss` → 防火墙 `nft list ruleset` →
    `tcpdump`。

## 性能与排错

1.  机器变慢：`uptime`、`top`、`vmstat 1`、`iostat -x 1`、`sar -n DEV 1`（USE 方法）。
2.  OOM：`dmesg | grep -i oom`，看 `oom_score`、cgroup 限制。
3.  服务起不来：`systemctl status`、`journalctl -xeu`、`systemd-analyze verify`。

实战案例见 [定位慢问题](0691_Linux_Perf_CaseSlow.md)、[磁盘 IO
案例](0694_Linux_Perf_CaseDiskIO.md)。

## Reference

  - 《鸟哥的 Linux 私房菜》、《Systems Performance》
