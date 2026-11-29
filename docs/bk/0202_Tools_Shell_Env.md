-----

| Title     | Tools Shell Env                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:08:40Z`                               |
| Updated @ | `2026-11-29T16:08:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/202) |

-----

# 环境变量

环境变量是进程携带的一组"名称=值"，子进程会继承父进程的环境变量。其中最重要的是 `PATH`：Shell 依靠它找到要执行的命令。

## 查看与设置

``` bash
env                     # 列出所有环境变量
printenv HOME           # 查看单个
echo "$PATH"            # 使用变量要加 $
set                     # 列出 Shell 变量与函数（含未导出的）

FOO=bar                 # Shell 变量，仅当前 Shell 可见
export FOO=bar          # 环境变量，子进程可见
FOO=bar cmd             # 仅对这一条命令生效
unset FOO               # 删除
```

Shell 变量与环境变量的区别：

| 类型       | 创建方式             | 子进程可见 |
| -------- | ---------------- | ----- |
| Shell 变量 | `FOO=bar`        | 否     |
| 环境变量     | `export FOO=bar` | 是     |

## 常见环境变量

| 变量                           | 含义                                                              |
| ---------------------------- | --------------------------------------------------------------- |
| `PATH`                       | 查找可执行文件的目录列表，以 `:` 分隔                                           |
| `HOME`                       | 当前用户家目录                                                         |
| `USER` / `LOGNAME`           | 当前用户名                                                           |
| `SHELL`                      | 默认登录 Shell                                                      |
| `PWD` / `OLDPWD`             | 当前 / 上一次工作目录                                                    |
| `LANG` / `LC_ALL`            | 语言、编码、排序规则                                                      |
| `EDITOR` / `VISUAL`          | 默认编辑器                                                           |
| `LD_LIBRARY_PATH`            | 额外的动态库搜索路径，见 [ldd](0124_Tools_ldd.md)                           |
| `http_proxy` / `https_proxy` | 命令行代理，见 [proxychains](0140_Tools_Networks_Proxy_proxychains.md) |
| `TERM`                       | 终端类型                                                            |

## PATH 的工作方式

输入一个不含 `/` 的命令名时，Shell 依次在 `PATH` 的每个目录里找同名可执行文件，**先找到的先用**。

``` mermaid
flowchart LR
    A[输入 python] --> B{含 / 吗}
    B -->|是| C[按路径直接执行]
    B -->|否| D[别名 / 函数 / 内建]
    D -->|未命中| E[PATH 第 1 个目录]
    E -->|无| F[第 2 个目录 ...]
    F -->|找到| G[执行]
    F -->|都没有| H[command not found]
```

图中：

  - Shell 先看是否是别名、函数、内建命令，再去查 `PATH`。
  - 顺序决定谁优先：把 `$HOME/bin` 放在最前，自己的同名程序就会覆盖系统的。
  - 关键结论：`command not found` 的第一反应是检查程序是否存在且其目录在 `PATH` 内。

<!-- end list -->

``` bash
echo "$PATH" | tr ':' '\n'                 # 逐行查看 PATH
export PATH="$HOME/.local/bin:$PATH"       # 追加到前面
export PATH="$PATH:/opt/tool/bin"          # 追加到后面
which -a python3                           # 列出 PATH 中所有同名程序
hash -r                                    # 清除 Shell 缓存的命令位置
```

## 永久配置：写在哪里

不同的启动方式读取不同的文件：

| 文件                                   | 何时读取                                 | 适合放                                        |
| ------------------------------------ | ------------------------------------ | ------------------------------------------ |
| `/etc/environment`                   | 登录时（PAM 读取），仅 `KEY=value`，无 Shell 语法 | 系统级变量                                      |
| `/etc/profile`、`/etc/profile.d/*.sh` | 登录 Shell                             | 系统级 PATH、变量                                |
| `~/.profile` / `~/.bash_profile`     | 登录 Shell（bash 优先读 `.bash_profile`）   | 个人环境变量                                     |
| `~/.bashrc`                          | 交互式非登录 Shell（打开终端窗口）                 | 别名、函数、提示符，见 [bashrc](0102_Linux_bashrc.md) |

经验做法：环境变量写 `~/.profile`，别名函数写 `~/.bashrc`，并让 `~/.profile` 在末尾加载
`~/.bashrc`（Ubuntu 默认如此）。修改后用 `source ~/.bashrc` 立即生效，或重新登录。

## 常见坑

1.  **`export PATH=$PATH:...` 写成 `PATH=...` 少了 `$PATH`**：会覆盖掉原有路径，导致
    `ls` 都找不到；此时用 `/bin/ls` 或重新打开终端恢复。
2.  **图形程序读不到 `~/.bashrc` 变量**：从桌面启动的程序不经过交互 Shell，用 `~/.profile` 或
    `/etc/environment`。
3.  **sudo 后变量丢失**：`sudo` 默认清理环境，用 `sudo -E` 保留，或 `sudo VAR=value cmd`。
4.  **cron 的环境很干净**：cron 只有极少的 `PATH`，脚本中使用绝对路径，见
    [crontab](0071_Tools_TaskSchedule_crontab.md)。
5.  **PATH 里放 `.`**：有安全风险，不要把当前目录加入 `PATH`。

## 相关文章

  - [终端与 Shell](0198_Tools_Shell_Terminal.md)
  - [路径](0200_Linux_Path.md)
  - [Shell](0134_Tools_Shell.md)
  - [update-alternatives](0016_Tools_OS_updatealternatives.md)
