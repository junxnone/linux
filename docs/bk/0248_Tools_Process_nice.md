-----

| Title     | Tools Process nice                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:48Z`                               |
| Updated @ | `2026-11-29T16:28:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/248) |

-----

# nice renice

`nice` 和 `renice` 用来调整进程的**调度优先级（nice 值）**：让后台批处理任务"谦让"一些，不抢占交互程序的
CPU。它影响的是普通（SCHED\_OTHER）进程之间的 CPU 时间分配，实时调度见
[chrt](0012_Tools_chrt.md)。

## nice 值

| 范围    | 含义                     |
| ----- | ---------------------- |
| `-20` | 最高优先级（最"不友好"，抢占最多 CPU） |
| `0`   | 默认                     |
| `19`  | 最低优先级（最"友好"，尽量让出 CPU）  |

  - nice 值越**小**，优先级越高；越**大**，越"客气"。
  - 普通用户只能把自己进程的 nice 值**调大**（降低优先级），不能调回更小；调小（提高优先级）需要 root。
  - nice 值只在 **CPU 竞争**时才有影响：CPU 空闲时，低优先级进程照样跑满。

在 `top`/`htop`/`ps` 中，`NI` 列是 nice 值，`PRI` 是内核优先级（普通进程约为 `20 + nice`），见
[ps 与 pstree](0246_Tools_Process_ps.md)。

## nice：以指定优先级启动

``` bash
nice -n 10 ./backup.sh           # 以 nice=10 启动
nice -n 19 make -j8              # 编译时尽量不影响其他工作
sudo nice -n -5 ./realtime-ish   # 提高优先级需要 root
nice                             # 不带命令：显示当前 nice 值
```

注意：`nice -10 cmd` 表示 nice 值 **+10**，`nice --10 cmd` 才是 -10，容易混淆，推荐总是写
`-n`。

## renice：调整已运行进程

``` bash
renice -n 10 -p 1234             # 把 PID 1234 调为 nice=10
renice 10 1234                   # 旧语法
sudo renice -n -5 -p 1234        # 提高优先级
renice -n 5 -u alice             # 调整某用户的所有进程
renice -n 5 -g 1000              # 调整某进程组
```

也可在 [htop](0247_Tools_Process_htop.md) 中选中进程按 `F7`/`F8`，或在
[top](0009_Tools_Process_top.md) 中按 `r`。

## 调度原理

``` mermaid
flowchart TD
    A[多个可运行进程竞争 CPU] --> B["调度器按权重分配时间片"]
    B --> C["nice 0 权重 1024"]
    B --> D["nice 10 权重约 110"]
    B --> E["nice 19 权重约 15"]
    C --> F[获得更多 CPU 时间]
    D --> G[获得较少 CPU 时间]
    E --> G
```

图中：

  - Linux 的完全公平调度器（CFS/EEVDF）把 nice 值映射为**权重**：nice 每差 1，CPU 份额大约相差
    10%（权重按约 1.25 倍递进）。
  - 例：nice 0 与 nice 10 的两个进程同时满载运行，前者大约分得 90% 以上的 CPU，后者约 10%。
  - 关键结论：nice 是"权重"而非"绝对优先"，低优先级进程不会被饿死，细节见 [CFS 与
    EEVDF](0372_Linux_Kernel_Sched_CFS.md)。

## 相关的 I/O 优先级

CPU 优先级不影响磁盘。控制 I/O 用 `ionice`：

``` bash
ionice -c 3 cp big.iso /mnt/       # idle 类：只有磁盘空闲时才用
ionice -c 2 -n 7 rsync ...         # best-effort 类，优先级 0-7，7 最低
ionice -p 1234                     # 查看
```

| 调度类           | 含义              |
| ------------- | --------------- |
| 1 realtime    | 最高，需要 root，谨慎使用 |
| 2 best-effort | 默认，优先级 0–7      |
| 3 idle        | 仅在无其他 I/O 时才能使用 |

`ionice` 对 `mq-deadline`、`bfq` 等调度器有效，对 `none`（常见于 NVMe）可能无效。

## 常见组合

``` bash
nice -n 19 ionice -c 3 tar czf backup.tgz /data      # 备份不影响业务
nice -n 10 find / -name '*.log' 2>/dev/null          # 全盘扫描
```

长时间的后台任务还可以配合 [nohup 与
disown](0251_Tools_Process_nohup.md)、[crontab](0071_Tools_TaskSchedule_crontab.md)
使用。

## 与其他控制手段的区别

| 手段                              | 控制什么                   | 适用                                                              |
| ------------------------------- | ---------------------- | --------------------------------------------------------------- |
| nice / renice                   | 普通进程的 CPU 份额权重         | 让后台任务谦让                                                         |
| `chrt`                          | 调度策略（FIFO/RR/DEADLINE） | 实时任务，见 [chrt](0012_Tools_chrt.md)                               |
| `taskset`                       | 绑定到哪些 CPU 核            | 隔离、缓存亲和，见 [taskset](0034_Tools_Process_taskset.md)              |
| cgroup `cpu.max` / `cpu.weight` | 一组进程的 CPU 限额或权重        | 容器、服务限制，见 [cgroup CPU 控制](0376_Linux_Kernel_Sched_cgroupCPU.md) |
| systemd `Nice=`、`CPUWeight=`    | 服务级别的上述设置              | 见 [unit 文件编写](0254_Linux_systemd_Unit.md)                       |
| `ulimit`                        | 资源上限                   | 见 [ulimit](0041_Tools_OS_ulimit.md)                             |

## 常见问题

1.  **`renice: failed to set priority: Permission denied`**：普通用户不能降低
    nice 值，也不能改别人的进程；用 sudo。
2.  **调了 nice 没效果**：CPU 本来就空闲；或瓶颈是 I/O、内存，而不是 CPU。
3.  **`nice -n -5` 在 sudo 下才可用**：提高优先级需要 root 或 `CAP_SYS_NICE`。
4.  **nice 的"自动分组"**：桌面会话中开启 autogroup 时，nice 仅在同一会话组内生效，见
    `/proc/sys/kernel/sched_autogroup_enabled`。
5.  **容器里不可调**：缺少权限或被 cgroup 限制。

## 相关文章

  - [进程管理总览](0032_Tools_Process.md)
  - [chrt](0012_Tools_chrt.md)、[taskset](0034_Tools_Process_taskset.md)
  - [top](0009_Tools_Process_top.md)
