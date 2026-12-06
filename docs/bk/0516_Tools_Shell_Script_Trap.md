-----

| Title     | Tools Shell Script Trap                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:35Z`                               |
| Updated @ | `2026-12-06T02:55:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/516) |

-----

# trap 与信号处理

`trap` 让脚本在收到信号或退出时执行指定动作，用于**清理临时文件、释放锁、记录错误位置**。信号基础见
[信号详解](0249_Tools_Process_Signal.md)，错误处理见 [错误处理 set -euo
pipefail](0219_Tools_Shell_Script_ErrorHandling.md)。

## 语法

``` bash
trap 'commands' SIGNAL [SIGNAL ...]
trap - SIGNAL        # 恢复默认
trap '' SIGNAL       # 忽略
trap -l              # 列出信号
trap -p              # 显示当前 trap
```

## 常用事件

| 事件            | 触发时机                   |
| ------------- | ---------------------- |
| `EXIT`        | 脚本退出时（正常、出错、被信号终止都会触发） |
| `INT`         | Ctrl-C                 |
| `TERM`        | `kill` 默认信号            |
| `HUP`         | 终端关闭                   |
| `ERR`         | 命令返回非零（配合 `set -E`）    |
| `DEBUG`       | 每条命令执行前                |
| `RETURN`      | 函数/source 返回时          |
| `KILL`、`STOP` | **不能**被捕获              |

## 清理临时文件模板

``` bash
#!/bin/bash
set -euo pipefail
tmp=$(mktemp -d)
cleanup() { rm -rf "$tmp"; }
trap cleanup EXIT
trap 'echo "interrupted" >&2; exit 130' INT TERM

echo work > "$tmp/data"
sleep 60
```

在 `EXIT` 上做清理最稳妥，不需要为每个信号重复写。

## 定位错误

``` bash
set -Eeuo pipefail
trap 'echo "error at line $LINENO: $BASH_COMMAND" >&2' ERR
```

`-E` 让函数和子 Shell 继承 `ERR` trap。

## 单实例锁

``` bash
exec 9>/var/lock/myjob.lock
flock -n 9 || { echo "already running"; exit 1; }
```

用 `flock` 比"检查 pid 文件"可靠，进程退出后锁自动释放。

## 执行时序

``` mermaid
flowchart TD
    A["脚本运行"] --> B{"收到信号或命令失败"}
    B -->|INT TERM| C["执行对应 trap"]
    B -->|ERR| D["执行 ERR trap 记录位置"]
    B -->|正常结束| E["退出"]
    C --> E
    D --> E
    E --> F["最后执行 EXIT trap 清理"]
```

图中：无论怎样结束，`EXIT` trap 最后都会运行一次，所以放置清理逻辑最合适。

## 注意

  - trap 命令字符串用单引号，使变量在触发时再展开。
  - 同一信号再次 `trap` 会覆盖旧的，需要叠加时要先读 `trap -p`。
  - 收到信号后执行完 trap 默认继续脚本；需要结束要显式 `exit`。
  - 脚本等待子进程时，bash 要在前台命令结束后才处理信号；长时间 `sleep` 可用 `sleep 60 & wait $!`。

## Reference

  - [Bash trap
    内建命令](https://www.gnu.org/software/bash/manual/html_node/Bourne-Shell-Builtins.html#index-trap)
