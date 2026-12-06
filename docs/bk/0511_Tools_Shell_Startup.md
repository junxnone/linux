-----

| Title     | Tools Shell Startup                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:52:35Z`                               |
| Updated @ | `2026-12-06T02:52:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/511) |

-----

# Shell 启动文件加载顺序

环境变量没生效、别名在 ssh 里没有、`cron` 里 PATH 不对……多数问题来自**不清楚哪个启动文件在什么情况下被读取**。bash
把 Shell 分成"登录/非登录"与"交互/非交互"四种组合。配置文件介绍见
[bashrc](0102_Linux_bashrc.md)，环境变量见 [环境变量与
PATH](0202_Tools_Shell_Env.md)。

## 加载规则

| 场景                                | 读取的文件                                                                  |
| --------------------------------- | ---------------------------------------------------------------------- |
| 登录 Shell（ssh 登录、`bash -l`、tty 登录） | `/etc/profile` → 第一个存在的 `~/.bash_profile`、`~/.bash_login`、`~/.profile` |
| 交互式非登录（桌面里新开终端、直接敲 `bash`）        | `/etc/bash.bashrc`（Debian 系）→ `~/.bashrc`                              |
| 非交互（运行脚本）                         | 不读取以上文件；读取 `$BASH_ENV` 指向的文件                                           |
| 退出登录 Shell                        | `~/.bash_logout`                                                       |

## 流程

``` mermaid
flowchart TD
    A["启动 bash"] --> B{"登录 Shell"}
    B -->|是| C["/etc/profile"]
    C --> D["~/.bash_profile 或 ~/.bash_login 或 ~/.profile 取第一个"]
    D --> E["常见写法 在其中 source ~/.bashrc"]
    B -->|否| F{"交互式"}
    F -->|是| G["/etc/bash.bashrc 与 ~/.bashrc"]
    F -->|否| H["只读 BASH_ENV 通常什么都不读"]
```

图中：登录 Shell 不会自动读 `~/.bashrc`，所以 `~/.profile` 里通常有一段"若是 bash 则 source
\~/.bashrc"；非交互脚本不加载任何别名与函数。

## 验证

``` bash
# 在每个文件里加一行 echo，再用不同方式启动
echo 'echo "[profile]"' >> ~/.profile
echo 'echo "[bashrc]"'  >> ~/.bashrc
bash -l -c true         # 登录非交互 → profile
bash -i -c true         # 交互非登录 → bashrc
bash -c true            # 都不读
shopt login_shell       # 是否登录 Shell
[[ $- == *i* ]] && echo interactive
```

## 放置建议

| 内容                           | 放哪里                                                       |
| ---------------------------- | --------------------------------------------------------- |
| `PATH`、`EDITOR`、`LANG` 等环境变量 | `~/.profile`（对登录一次生效，会被子进程继承）                             |
| 别名、函数、提示符、补全                 | `~/.bashrc`                                               |
| 系统级环境变量                      | `/etc/environment`（PAM，无 Shell 语法）或 `/etc/profile.d/*.sh` |
| 所有登录方式一致                     | 在 `~/.bash_profile` 里 `source ~/.profile` 和 `~/.bashrc`   |

## 其它场景

  - **图形桌面**登录通常不经过 `~/.profile`，需要时放 `~/.profile` 并重新登录，或使用
    `~/.config/environment.d/*.conf`（systemd 用户环境）。
  - **cron / systemd** 环境很干净，须在 crontab 或 unit 里显式写 `PATH`，见
    [crontab](0071_Tools_TaskSchedule_crontab.md)。
  - zsh 的对应顺序：`.zshenv` → `.zprofile` → `.zshrc` → `.zlogin`，见 [zsh 与
    oh-my-zsh](0506_Tools_Shell_zsh.md)。

## Reference

  - `man bash` 的 INVOCATION 一节
  - [Bash Startup
    Files](https://www.gnu.org/software/bash/manual/html_node/Bash-Startup-Files.html)
