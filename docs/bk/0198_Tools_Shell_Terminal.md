-----

| Title     | Tools Shell Terminal                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:35Z`                               |
| Updated @ | `2026-11-29T16:04:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/198) |

-----

# 终端与 Shell

初学者常把"终端""Shell""控制台""命令行"混为一谈。它们是**不同层次**的东西：终端负责显示和输入，Shell 负责解释命令。

## 概念区分

| 术语                               | 是什么                                               | 例子                                            |
| -------------------------------- | ------------------------------------------------- | --------------------------------------------- |
| 终端（terminal / terminal emulator） | 提供文本输入输出窗口的程序（原指物理终端设备）                           | GNOME Terminal、Konsole、Windows Terminal、xterm |
| Shell                            | 命令解释器：读取你输入的命令，启动程序，处理管道、重定向、变量                   | bash、zsh、fish、dash、sh                         |
| tty                              | 内核中的终端设备抽象，如 `/dev/tty1`（虚拟控制台）、`/dev/pts/0`（伪终端） | `tty` 命令可查看                                   |
| 控制台（console）                     | 直接连接在机器上的主终端，通常指内核的虚拟控制台                          | Ctrl+Alt+F3 切换的黑屏文本界面                         |
| 命令行（CLI）                         | 以输入命令方式操作的交互形式，泛指                                 | 终端 + Shell 的使用方式                              |

表后说明：伪终端（pty）是软件模拟的 tty，终端模拟器和 ssh 都使用它。

## 它们如何协作

下图展示你敲击键盘后，各组件之间的数据流。

``` mermaid
flowchart LR
    K[键盘] --> T[终端模拟器 GNOME Terminal]
    T -- 写入 --> PTY[(伪终端 /dev/pts/N)]
    PTY -- 标准输入 --> SH[Shell bash]
    SH -- 启动子进程 --> P[ls / grep / vim ...]
    P -- 标准输出 --> PTY
    SH -- 提示符 --> PTY
    PTY --> T --> S[屏幕]
```

图中：

  - 终端模拟器负责绘制窗口、接收键盘、渲染字符；它自己不理解命令。
  - 伪终端是内核提供的一对虚拟设备，一端接终端模拟器，另一端接 Shell。
  - Shell 读到完整一行后，解析并创建子进程执行命令，输出回到同一个 pty，终端再显示出来。
  - 关键结论：**换终端不影响命令行为，换 Shell 会影响语法和功能**。

## 查看当前环境

``` bash
echo $SHELL        # 登录 Shell（默认）
echo $0            # 当前正在运行的 Shell
tty                # 当前终端设备，如 /dev/pts/0
cat /etc/shells    # 系统允许的 Shell 列表
ps -p $$           # 当前 Shell 进程
```

## 常见 Shell 对比

| Shell | 特点                             | 适合      |
| ----- | ------------------------------ | ------- |
| bash  | 大多数发行版默认，功能全面，脚本最通用            | 日常和脚本   |
| dash  | 极简、快；Debian/Ubuntu 的 `/bin/sh` | 系统启动脚本  |
| zsh   | 强大补全，主题插件丰富（Oh My Zsh）         | 追求体验的交互 |
| fish  | 开箱即用的补全和高亮，语法不兼容 POSIX         | 交互使用    |

注意 Ubuntu 的 `sh` 指向 dash，写 `#!/bin/sh` 的脚本里不要用 bash 特性（数组、`[[ ]]`）。

## 切换 Shell

``` bash
chsh -s /usr/bin/zsh      # 修改默认登录 Shell，重新登录生效
zsh                       # 临时进入另一个 Shell，exit 返回
```

## 登录 Shell 与交互 Shell

  - **登录 Shell**：登录时启动，读取 `/etc/profile`、`~/.profile` 等。
  - **交互非登录 Shell**：在已登录桌面里打开终端窗口，读取 `~/.bashrc`，见
    [bashrc](0102_Linux_bashrc.md)。
  - 配置放哪里的详细规则见 [环境变量与 PATH](0202_Tools_Shell_Env.md)。

## 虚拟控制台

不进图形界面也能使用 Linux：`Ctrl+Alt+F3`\~`F6` 切换到文本控制台登录，`Ctrl+Alt+F1/F2`
回到图形界面。桌面卡死时这是常用的救急手段。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [Shell 快捷键](0135_Tools_Shell_hotkey.md)
  - [history](0049_Tools_history.md)
  - [tmux](0051_Tools_Remote_tmux.md)
