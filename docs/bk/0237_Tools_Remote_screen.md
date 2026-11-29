-----

| Title     | Tools Remote screen                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:22Z`                               |
| Updated @ | `2026-11-29T16:24:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/237) |

-----

# screen

GNU Screen 是经典的终端复用器：在一个终端里创建多个窗口，并且**会话可以断开后重新连接**。通过 ssh
运行长任务时，即使网络断了、终端关了，任务仍在 screen
里继续运行。现代更常用的同类工具是
[tmux](0051_Tools_Remote_tmux.md)，二者思想一致。

## 基本概念

``` mermaid
flowchart TD
    S[screen 服务进程] --> A[会话 Session]
    A --> W1[窗口 1 bash]
    A --> W2[窗口 2 vim]
    A --> W3[窗口 3 tail -f]
    C1[终端连接 attach] --> A
```

图中：

  - 一个 screen 会话包含多个窗口，每个窗口运行一个独立的 Shell 或程序。
  - 会话由后台的 screen
    进程持有，不依赖你当前的终端；终端断开（detach）后程序继续运行，之后可以从任意终端重新连接（attach）。
  - 关键结论：**screen 让"任务的生命周期"与"终端连接"解耦**。

## 常用命令

``` bash
sudo apt install screen          # 安装
screen                           # 新建会话
screen -S build                  # 新建并命名为 build
screen -ls                       # 列出会话
screen -r build                  # 重新连接（reattach）
screen -d -r build               # 先从别处断开，再在此连接
screen -x build                  # 多人/多终端同时连接同一会话（共享）
screen -S job -dm ./long.sh      # 直接在后台启动并分离
screen -X -S build quit          # 结束指定会话
```

## 快捷键

screen 的所有快捷键都以前缀 `Ctrl+a` 开头，再按功能键：

| 按键                         | 功能                      |
| -------------------------- | ----------------------- |
| `Ctrl+a` `d`               | **分离**会话（detach），任务继续运行 |
| `Ctrl+a` `c`               | 新建窗口                    |
| `Ctrl+a` `n` / `p`         | 下一个 / 上一个窗口             |
| `Ctrl+a` `0`–`9`           | 切到指定编号窗口                |
| `Ctrl+a` `"`               | 窗口列表，选择切换               |
| `Ctrl+a` `A`               | 重命名当前窗口                 |
| `Ctrl+a` `k`               | 杀掉当前窗口                  |
| `Ctrl+a` `S` / `Ctrl+a` \` | \`                      |
| `Ctrl+a` `Tab`             | 切换分屏区域                  |
| `Ctrl+a` `[`               | 进入复制/滚动模式（`Esc` 退出）     |
| `Ctrl+a` `?`               | 帮助                      |
| `Ctrl+a` `\`               | 退出并结束所有窗口               |

## 典型工作流

``` bash
ssh server
screen -S train            # 1. 创建会话
python train.py            # 2. 启动长任务
# Ctrl+a d                 # 3. 分离，随后可以断开 ssh
exit
# 稍后
ssh server
screen -r train            # 4. 重新连接，查看进度
```

与 [nohup 与 disown](0251_Tools_Process_nohup.md) 相比，screen
可以**重新看到并操作**程序的终端，而 `nohup` 只能事后读日志。

## 配置：\~/.screenrc

``` text
startup_message off              # 关闭启动画面
defscrollback 10000              # 回滚缓冲 10000 行
termcapinfo xterm* ti@:te@       # 让终端滚轮可用
hardstatus alwayslastline '%{= kG}[%H] %{= kw}%-w%{= BW}%n %t%{-}%+w %=%{= kc}%d %M %c'
escape ^Aa                       # 前缀键，默认 Ctrl+a
shell -$SHELL                    # 以登录 Shell 运行
```

## screen 与 tmux 对比

| 项目     | screen                           | tmux                                              |
| ------ | -------------------------------- | ------------------------------------------------- |
| 前缀键    | `Ctrl+a`                         | `Ctrl+b`                                          |
| 分屏     | 支持，较简陋                           | 强大，窗格管理好                                          |
| 配置与脚本化 | 一般                               | 更好                                                |
| 插件生态   | 少                                | 丰富，见 [tmux 插件](0112_Tools_Remote_tmux_plugins.md) |
| 预装     | 常见于旧系统、嵌入式                       | 新系统常见                                             |
| 串口调试   | `screen /dev/ttyUSB0 115200` 很方便 | 不直接支持                                             |

## 串口调试

screen 也常被用作串口终端：

``` bash
screen /dev/ttyUSB0 115200          # 打开串口
# 退出：Ctrl+a k，再按 y
```

## 常见问题

1.  **`There is no screen to be resumed`**：没有可连接的会话，`screen -ls`
    检查；是否已结束。
2.  **`There is a screen on ... (Attached)`**：被另一个终端占用，用 `screen -d -r`
    夺取。
3.  **`Cannot open your terminal '/dev/pts/0'`**：用 `sudo -i` 或 `su`
    切换用户后无法 attach，先 `script /dev/null` 或使用原用户。
4.  **前缀键与其他程序冲突**：`Ctrl+a` 在 bash 里是"回到行首"，在 screen 中需要连按 `Ctrl+a a`
    发送；或改前缀键。
5.  **滚动不方便**：进入复制模式 `Ctrl+a [` 后用方向键/PageUp。

## 相关文章

  - [tmux](0051_Tools_Remote_tmux.md)
  - [作业控制](0213_Tools_Shell_JobControl.md)
  - [远程工具总览](0075_Tools_Remote.md)
