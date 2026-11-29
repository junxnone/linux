-----

| Title     | Tools Shell Help                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:08:35Z`                               |
| Updated @ | `2026-11-29T16:08:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/201) |

-----

# 帮助系统

遇到不熟悉的命令，先查本机自带的帮助，比搜索更快、版本也更匹配。Linux 主要有三层帮助：`--help`、`man`、`info`。

## 帮助来源对比

| 方式                      | 适用                          | 特点                      |
| ----------------------- | --------------------------- | ----------------------- |
| `cmd --help` / `cmd -h` | 外部命令                        | 简短，列出选项，适合快速提醒          |
| `help cmd`              | Shell 内建命令（cd、export、alias） | 内建命令没有独立程序，`man` 里可能找不到 |
| `man cmd`               | 几乎所有命令、系统调用、配置文件            | 最权威，分章节                 |
| `info cmd`              | GNU 工具                      | 超链接式文档，更详细              |
| `tldr cmd`              | 常见用法示例                      | 社区维护的"速查"，需额外安装         |
| `/usr/share/doc/`       | 软件包附带文档                     | README、示例配置             |

## 判断命令类型

``` bash
type cd ls grep        # cd 是 shell builtin，ls 是 alias 或文件
which python3          # 可执行文件位置
command -v foo         # 脚本中判断命令是否存在
whatis ls              # 一行简介
apropos "copy file"    # 按关键词搜索手册（等价 man -k）
```

## man 手册

`man` 把文档分为若干章节：

| 章节 | 内容        | 例子             |
| -- | --------- | -------------- |
| 1  | 用户命令      | `man 1 ls`     |
| 2  | 系统调用      | `man 2 open`   |
| 3  | C 库函数     | `man 3 printf` |
| 4  | 设备文件与特殊文件 | `man 4 null`   |
| 5  | 文件格式和配置   | `man 5 passwd` |
| 7  | 概述、约定     | `man 7 signal` |
| 8  | 系统管理命令    | `man 8 mount`  |

表后说明：同名条目可能存在于多个章节，如 `passwd` 既是命令（1）又是文件格式（5），用 `man 5 passwd` 指定。

``` bash
man ls                 # 查看
man 5 passwd           # 指定章节
man -k signal          # 关键词搜索
man -f printf          # 列出各章节的 printf
```

### 在 man 中阅读

man 使用 less 显示，常用快捷键：

| 按键            | 作用                   |
| ------------- | -------------------- |
| `Space` / `b` | 下一页 / 上一页            |
| `/pattern`    | 向下搜索，`n` 下一个，`N` 上一个 |
| `g` / `G`     | 开头 / 末尾              |
| `q`           | 退出                   |

### 看懂 man 的 SYNOPSIS

  - `[ ]`：可选参数。
  - `...`：可重复。
  - `|`：二选一。
  - 粗体：原样输入；下划线或斜体：替换为实际值。
  - 例如 `ls [OPTION]... [FILE]...` 表示可有多个选项和多个文件。

## help 与 info

``` bash
help cd                # 内建命令
help                   # 列出所有内建命令
info coreutils         # GNU coreutils 文档
```

info 中 `n/p` 下一节/上一节，`Enter` 进入链接，`q` 退出。

## tldr 与在线资源

``` bash
sudo apt install tldr
tldr tar               # 常用示例
```

其他：`cheat.sh`（`curl cheat.sh/tar`）、各发行版 Wiki（Arch Wiki 质量很高）、内核文档
`Documentation/`。

## 常见问题

1.  **`No manual entry for xxx`**：可能是内建命令（用 `help`），或手册包未安装（Debian 系
    `sudo apt install manpages-dev` 提供 C 库手册）。
2.  **手册是英文**：可安装 `manpages-zh` 等中文包，但内容可能滞后，疑问以英文为准。
3.  **`man` 显示乱码**：设置合适的 `LANG` 或 `MANPAGER`。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [Shell 快捷键](0135_Tools_Shell_hotkey.md)
  - [Linux Tools 总览](0059_Tools.md)
