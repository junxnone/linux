-----

| Title     | Tools Process pgrep                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:03Z`                               |
| Updated @ | `2026-12-07T04:06:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/558) |

-----

# pgrep 与 pkill

`pgrep` 按名称或属性**查找进程并输出 PID**，`pkill` 则直接给匹配的进程**发送信号**。它们取代 `ps aux |
grep xxx | grep -v grep | awk '{print $2}'` 的老写法，避免匹配到 grep 自身。信号见
[kill](0019_Tools_Process_kill.md)，进程查看见 [ps 与
pstree](0246_Tools_Process_ps.md)。

## pgrep

``` bash
pgrep nginx                    # 匹配进程名，输出 PID
pgrep -l nginx                 # 同时显示名称
pgrep -a nginx                 # 显示完整命令行
pgrep -f 'python app.py'       # 匹配完整命令行而不只是进程名
pgrep -u alice                 # 某用户的进程
pgrep -x sshd                  # 精确匹配进程名
pgrep -n firefox               # 最新启动的；-o 最老的
pgrep -P 1234                  # 指定父进程的子进程
pgrep -c chrome                # 计数
pgrep -t pts/1                 # 某终端上的进程
```

## pkill

``` bash
pkill nginx                    # 默认 SIGTERM
pkill -9 -f 'java -jar app'    # 强制结束命令行匹配的进程
pkill -HUP nginx               # 让 nginx 重载配置
pkill -u alice                 # 结束某用户全部进程
pkill -P 1234                  # 结束某进程的所有子进程
pkill -t pts/3                 # 结束某终端上的进程
pkill -SIGUSR1 -x myapp
```

| 选项        | 含义          |
| --------- | ----------- |
| `-f`      | 匹配完整命令行     |
| `-x`      | 精确匹配名称      |
| `-u/-U`   | 有效 / 真实用户   |
| `-n/-o`   | 最新 / 最老     |
| `-l/-a`   | 列出名称 / 完整命令 |
| `-signal` | `pkill` 的信号 |

## 安全实践

  - **先 `pgrep -a` 预览，再 `pkill`**，避免误杀（例如 `pkill python` 会杀掉所有 Python）。
  - 使用 `-x` 精确匹配，`-f` 的正则可能匹配到别的进程（包括调用它的 shell 命令行）。
  - 脚本里保存 PID 文件更可靠；服务用 `systemctl` 管理而不是 pkill。

<!-- end list -->

``` bash
pids=$(pgrep -f 'worker.py') && kill -TERM $pids
pgrep -x myapp >/dev/null || systemctl restart myapp     # 判断存活
```

## 匹配原理

``` mermaid
flowchart LR
    A["pgrep 模式"] --> B["遍历 /proc/PID/ 读取 comm cmdline status"]
    B --> C["按选项过滤 名称 用户 父进程 终端"]
    C --> D["输出 PID pkill 则 kill 系统调用"]
```

图中：pgrep 本质是读取 `/proc` 做过滤，进程名（`comm`）最多 15 个字符，超长名称需要 `-f`，见 [proc
进程信息解读](0559_Tools_Process_Proc.md)。

## Reference

  - `man pgrep`、`man pkill`
