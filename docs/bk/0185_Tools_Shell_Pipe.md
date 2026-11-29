-----

| Title     | Tools Shell Pipe                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:14Z`                               |
| Updated @ | `2026-11-29T15:50:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/185) |

-----

# 管道

管道（pipe）把前一个命令的 stdout 接到后一个命令的 stdin，让小工具组合出复杂功能，是 Unix
"一个工具做好一件事"哲学的核心。

## 基本用法

``` bash
ls -l /etc | grep conf | wc -l        # 统计 /etc 下含 conf 的条目数
ps aux | sort -nrk 3 | head -5        # CPU 占用前 5 的进程
cat access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head
```

下图展示三个命令如何串联。

``` mermaid
flowchart LR
    A["ls -l /etc"] -- stdout --> B["grep conf"] -- stdout --> C["wc -l"] --> D[终端]
```

图中：

  - 每个方框是一个独立进程，由 Shell 同时启动。
  - 箭头是内核管道缓冲区：前一个进程写入，后一个进程读取。
  - 只有 stdout 进入管道，stderr 默认仍输出到终端（见
    [重定向](0183_Tools_Shell_Redirect.md)）。

## 管道的工作原理

  - Shell 为每个 `|` 调用 `pipe()` 创建一对 fd（读端、写端），再 `fork` 各命令并把 fd 接到 0/1。
  - 管道是**有容量的内核缓冲区**（Linux 默认 64 KiB）：写满则写端阻塞，读空则读端阻塞，这就是天然的流量控制。
  - 所有命令**并行运行**，不是前一个完全结束后才启动下一个，所以 `yes | head -1` 能正常结束：`head` 退出后
    `yes` 收到 SIGPIPE 终止。
  - 管道只能单向、只能在有亲缘关系的进程之间使用；需要命名的跨进程管道见 FIFO（`mkfifo`）。

## 退出码与 pipefail

管道的退出码默认是**最后一个命令**的退出码，前面失败会被掩盖。

``` bash
false | true; echo $?                       # 0，false 的失败被忽略
set -o pipefail; false | true; echo $?      # 1，任一命令失败则整体失败
echo "${PIPESTATUS[@]}"                     # bash：数组形式给出每个命令的退出码
```

脚本中建议配合 `set -euo pipefail` 使用，详见后续的 Shell 脚本错误处理文章。

## 与相关机制的区别

| 机制    | 写法             | 数据去向                                                |
| ----- | -------------- | --------------------------------------------------- |
| 管道    | `a \| b`       | a 的 stdout → b 的 stdin                              |
| 重定向   | `a > f`        | a 的 stdout → 文件                                     |
| 命令替换  | `$(a)`         | a 的 stdout → 作为字符串嵌入命令行                             |
| 进程替换  | `<(a)`         | a 的 stdout → 以临时文件名形式传给 b，如 `diff <(a) <(b)`        |
| xargs | `a \| xargs b` | a 的输出变成 b 的**命令行参数**，见 [xargs](0022_Tools_xargs.md) |

表后说明：管道传的是**数据流**，而不是参数；要把输出变成参数用 `xargs` 或 `$()`。

## 常见用法

``` bash
cmd 2>&1 | less                 # 错误信息也分页
cmd |& tee run.log              # bash：stderr 也进管道，并保存日志
dmesg | tail -n 50
find . -name '*.log' -print0 | xargs -0 rm   # 安全处理带空格的文件名
```

## 常见坑

1.  **管道中的 `cd`、变量赋值不影响当前 Shell**：管道每一段在子 Shell 中运行（bash 默认），`echo hi |
    read x` 之后 `x` 为空。可用 `read x <<< "hi"` 或 `shopt -s lastpipe`。
2.  **缓冲导致输出延迟**：多数程序在管道下改为全缓冲，`tail -f log | grep x | awk ...`
    可能迟迟没有输出。可给 `grep` 加 `--line-buffered`，或用 `stdbuf
    -oL`。
3.  **useless use of cat**：`cat f | grep x` 可直接写 `grep x f`，少一个进程。
4.  **SIGPIPE**：读端提前关闭会让写端以 141（128+13）退出，开启 `pipefail` 时可能被误判为失败。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [重定向](0183_Tools_Shell_Redirect.md)
  - [grep](0025_Tools_Text_grep.md)、[awk](0052_Tools_Text_awk.md)、[sort](0031_Tools_Text_sort.md)、[xargs](0022_Tools_xargs.md)
