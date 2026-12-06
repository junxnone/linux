-----

| Title     | Tools Process Proc                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:11Z`                               |
| Updated @ | `2026-12-06T03:07:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/559) |

-----

# proc 进程信息解读

`/proc/<PID>/` 是内核为每个进程导出的虚拟目录，`ps`、`top`、`lsof`
的数据大多来自这里。直接读它能获得工具没有显示的细节，也适用于精简环境（容器里没有
`ps`）。目录总览见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

## 重要文件

| 路径                     | 内容                                         |
| ---------------------- | ------------------------------------------ |
| `cmdline`              | 完整命令行，参数以 `\0` 分隔                          |
| `comm`                 | 进程名（≤15 字符）                                |
| `status`               | 可读的状态、内存、线程数、信号掩码、capabilities             |
| `stat`                 | 机器可读的状态（`ps` 使用），字段多                       |
| `statm`                | 内存页数：size resident shared text lib data dt |
| `environ`              | 环境变量                                       |
| `cwd` / `exe` / `root` | 工作目录 / 可执行文件 / 根目录（符号链接）                   |
| `fd/` / `fdinfo/`      | 打开的文件描述符（链接）/ 偏移与标志                        |
| `maps` / `smaps`       | 虚拟内存映射 / 含 RSS、PSS 的详细信息                   |
| `limits`               | 资源限制，见 [ulimit](0041_Tools_OS_ulimit.md)   |
| `io`                   | 读写字节数                                      |
| `sched` / `schedstat`  | 调度统计                                       |
| `cgroup` / `ns/`       | 所属 cgroup / namespace                      |
| `task/<TID>/`          | 每个线程的信息                                    |
| `wchan` / `stack`      | 阻塞在哪个内核函数（stack 需 root）                    |

## 常用命令

``` bash
pid=$(pgrep -x nginx | head -1)
tr '\0' ' ' < /proc/$pid/cmdline; echo
grep -E 'State|VmRSS|VmSwap|Threads|voluntary' /proc/$pid/status
ls -l /proc/$pid/exe /proc/$pid/cwd
ls /proc/$pid/fd | wc -l                   # 打开的 fd 数量
cat /proc/$pid/limits | grep -i 'open files'
cat /proc/$pid/io                          # rchar wchar read_bytes write_bytes
awk '/^Pss:/ {s+=$2} END {print s " kB"}' /proc/$pid/smaps     # 比例集大小
cat /proc/$pid/wchan; echo                 # 阻塞原因
sudo cat /proc/$pid/stack
sudo ls -l /proc/$pid/ns
```

## status 重点字段

| 字段                           | 含义                                                                            |
| ---------------------------- | ----------------------------------------------------------------------------- |
| `State`                      | R 运行、S 可中断睡眠、D 不可中断睡眠、Z 僵尸、T 停止                                               |
| `VmSize` / `VmRSS`           | 虚拟内存 / 物理驻留                                                                   |
| `VmSwap`                     | 被换出的量                                                                         |
| `Threads`                    | 线程数                                                                           |
| `voluntary_ctxt_switches`    | 主动切换（等待 I/O 等）                                                                |
| `nonvoluntary_ctxt_switches` | 被动切换（时间片用完），见 [上下文切换](0312_Linux_Perf_ContextSwitch.md)                       |
| `CapEff`                     | 有效 capabilities，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md) |

## 排查场景

``` mermaid
flowchart TD
    A["进程异常"] --> B["status 看状态 与内存"]
    B --> C["fd 与 limits 查是否 fd 泄漏"]
    B --> D["wchan stack 查是否卡在内核"]
    B --> E["io 查谁在读写磁盘"]
    B --> F["smaps 查内存构成"]
```

图中：把 `/proc/PID` 当作进程的"体检报告"：状态 → 资源 → 阻塞点 → IO → 内存，逐项缩小范围。

## 注意

  - 已删除但仍被打开的文件在 `fd/` 显示 `(deleted)`，可通过 `cp /proc/PID/fd/N file` 恢复。
  - 容器里看到的是容器的 PID namespace。
  - `hidepid=2` 挂载选项可以让普通用户看不到别人进程。

## Reference

  - `man 5 proc`
