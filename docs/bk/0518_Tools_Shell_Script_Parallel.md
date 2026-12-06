-----

| Title     | Tools Shell Script Parallel                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:49Z`                               |
| Updated @ | `2026-12-06T02:55:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/518) |

-----

# 并行执行 parallel

批量处理文件、调用接口、跑测试时，串行 `for` 循环很慢。Linux 有多种并行方式：后台任务 `&` + `wait`、`xargs
-P`、**GNU parallel**。作业控制基础见
[作业控制与后台运行](0213_Tools_Shell_JobControl.md)，`xargs`
见 [xargs](0022_Tools_xargs.md)。

## 三种方式对比

| 方式               | 优点                   | 缺点                   |
| ---------------- | -------------------- | -------------------- |
| `cmd & ... wait` | 无依赖，最灵活              | 难限制并发数、收集退出码         |
| `xargs -P N`     | 几乎处处可用               | 输出可能交错，复杂命令需 `sh -c` |
| GNU parallel     | 功能全：并发控制、顺序输出、重试、跨主机 | 需要安装                 |

## 后台任务限流

``` bash
max=4
for f in *.jpg; do
  convert "$f" "small_$f" &
  while (( $(jobs -rp | wc -l) >= max )); do wait -n; done   # wait -n：等任意一个结束
done
wait
```

## xargs -P

``` bash
ls *.log | xargs -P 4 -n 1 gzip
find . -name '*.png' -print0 | xargs -0 -P "$(nproc)" -I{} optipng {}
```

## GNU parallel

``` bash
sudo apt install parallel
parallel gzip ::: *.log                         # 每个参数一个任务
parallel -j 8 convert {} {.}.webp ::: *.jpg     # {} 参数，{.} 去掉扩展名
cat urls.txt | parallel -j 10 curl -sO {}
parallel --bar -j4 ./job.sh ::: {1..100}        # 进度条
parallel --retries 3 --joblog jobs.log ./job.sh ::: a b c
parallel -k echo ::: 3 1 2                      # -k 保持输入顺序输出
parallel --sshlogin host1,host2 ./task ::: files  # 分发到远程主机
parallel --pipe -N1000 wc -l < big.txt          # 分块处理 stdin
```

常用替换串：

| 符号     | 含义       |
| ------ | -------- |
| `{}`   | 参数       |
| `{.}`  | 去掉扩展名    |
| `{/}`  | basename |
| `{//}` | 目录       |
| `{#}`  | 任务序号     |
| `{%}`  | 槽位号（线程号） |

## 并发模型

``` mermaid
flowchart LR
    A["任务列表"] --> B["调度器 控制 -j 并发数"]
    B --> C["worker 1"]
    B --> D["worker 2"]
    B --> E["worker N"]
    C --> F["收集输出 与 退出码"]
    D --> F
    E --> F
```

图中：调度器始终保持最多 N 个任务在运行，一个结束立刻补一个；N 通常取 CPU 核数（CPU 密集）或更大（IO/网络密集）。

## 注意

  - 任务之间不要写同一个文件；输出交错用 `-k` 或 `--group`（默认）。
  - 注意目标服务的限流与磁盘 IO，不要 `-j` 过大。
  - 失败检测：`parallel` 退出码为失败任务数（最多 101），可结合 `--halt now,fail=1` 快速停止。

## Reference

  - [GNU parallel
    教程](https://www.gnu.org/software/parallel/parallel_tutorial.html)
