-----

| Title     | Linux Basic Terminal                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:30Z`                               |
| Updated @ | `2026-12-07T03:39:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/488) |

-----

# 终端模拟器与字体

终端模拟器是图形界面里模拟传统终端（TTY）的程序，Shell 在其中运行。它负责字符显示、键盘输入、颜色、滚动。概念区分见 [终端与
Shell 的区别](0198_Tools_Shell_Terminal.md)。

## 常见终端模拟器

| 终端               | 特点                                           |
| ---------------- | -------------------------------------------- |
| GNOME Terminal   | GNOME 默认，稳定                                  |
| Konsole          | KDE 默认，功能丰富                                  |
| Alacritty        | GPU 加速，配置为 TOML                              |
| kitty            | GPU 加速，支持图片与连字                               |
| WezTerm          | 跨平台，Lua 配置                                   |
| Windows Terminal | 配合 [WSL](0195_Linux_Install_WSL.md) 使用       |
| tmux/screen      | 复用器，不是终端，见 [tmux](0051_Tools_Remote_tmux.md) |

## 终端栈

``` mermaid
flowchart LR
    K["键盘"] --> T["终端模拟器 GUI"]
    T --> P["PTY 伪终端 master slave"]
    P --> S["Shell bash zsh"]
    S --> C["命令 程序"]
    C --> P
    P --> T
    T --> D["屏幕渲染 字体"]
```

图中：终端模拟器持有 PTY 的 master 端，Shell 与程序连接 slave
端，像一台真正的终端；程序输出的转义序列由终端解释为颜色、光标移动。

## 字体

  - 等宽字体：`DejaVu Sans Mono`、`JetBrains Mono`、`Fira Code`（带编程连字）。
  - **Nerd Font**：补充图标字形，供 starship、powerline 使用。
  - 安装：

<!-- end list -->

``` bash
mkdir -p ~/.local/share/fonts
cp *.ttf ~/.local/share/fonts/
fc-cache -fv
fc-list | grep -i "JetBrains"
```

## 常用设置

| 项      | 建议                                                 |
| ------ | -------------------------------------------------- |
| `TERM` | `xterm-256color`，`echo $TERM`                      |
| 真彩色    | `COLORTERM=truecolor`                              |
| 字符编码   | UTF-8，见 [locale 与字符编码](0489_Linux_Basic_Locale.md) |
| 配色     | Solarized、Dracula、Nord                             |

## Reference

  - [Terminal emulator -
    Wikipedia](https://en.wikipedia.org/wiki/Terminal_emulator)
  - [Nerd Fonts](https://www.nerdfonts.com/)
