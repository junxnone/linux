-----

| Title     | Tools Misc time                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:05:06Z`                               |
| Updated @ | `2026-12-06T03:05:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/553) |

-----

# time 与 timeout

`time` 统计命令的**耗时**，`timeout` 给命令设**最长运行时间**，到时间就终止。二者是脚本里测量性能和防止卡死的基础工具。

## time

``` bash
time ls -R /usr > /dev/null
# real 0m0.231s   墙钟时间（实际流逝）
# user 0m0.080s   用户态 CPU 时间
# sys  0m0.140s   内核态 CPU 时间
```

| 指标   | 含义               |
| ---- | ---------------- |
| real | 从开始到结束的实际时间      |
| user | 进程在用户态使用的 CPU 时间 |
| sys  | 进程在内核态使用的 CPU 时间 |

判断：`real ≈ user + sys` 说明 CPU 密集；`real` 远大于二者说明在等待（I/O、锁、网络）；`user + sys
> real` 说明多线程并行。

GNU `time`（外部命令，更详细）：

``` bash
/usr/bin/time -v ./app
# Maximum resident set size (kbytes): 53200      最大内存
# Voluntary context switches / Involuntary ...    上下文切换
# Major (requiring I/O) page faults               缺页
/usr/bin/time -f '%e s %M KB' ./app
```

bash 内建 `time` 可用 `TIMEFORMAT` 定制，并能统计整个管道。

## timeout

``` bash
timeout 5 ping 8.8.8.8                  # 5 秒后发 SIGTERM
timeout -s KILL 10 ./hang               # 指定信号
timeout -k 3 10 ./app                   # 10 秒后 TERM，再过 3 秒还没退出就 KILL
timeout 1m curl -s https://example.com
echo $?                                 # 超时的退出码是 124
```

| 退出码     | 含义            |
| ------- | ------------- |
| 124     | 超时            |
| 125     | timeout 自身失败  |
| 126/127 | 命令无法执行 / 不存在  |
| 137     | 被 KILL（128+9） |

## 脚本用法

``` bash
if ! timeout 10 ssh -o BatchMode=yes host true; then
  echo "host unreachable or slow" >&2
fi
for i in 1 2 3; do timeout 30 ./flaky && break || sleep 5; done   # 重试
```

## 性能对比

``` bash
for n in 1 2 3; do /usr/bin/time -f '%e' sort big.txt -o /dev/null; done
hyperfine 'sort big.txt' 'sort -S 1G big.txt'     # 更专业的基准工具
```

## 机制

``` mermaid
flowchart LR
    A["timeout 启动子命令并计时"] --> B{"超过时限"}
    B -->|否| C["子命令正常结束 返回其退出码"]
    B -->|是| D["发送 SIGTERM"]
    D --> E{"-k 宽限期后仍存活"}
    E -->|是| F["发送 SIGKILL"]
```

图中：先发可捕获的 TERM 允许清理，再用 KILL 强制终止；信号见
[信号详解](0249_Tools_Process_Signal.md)。

## 注意

  - 管道前的 `time` 需用括号 `time (a | b)` 或直接使用 bash 内建。
  - `timeout` 只终止直接子进程；其子孙可能残留，可加 `--foreground` 或使用 `setsid` 进程组方式处理。

## Reference

  - `man time`、`man timeout`
