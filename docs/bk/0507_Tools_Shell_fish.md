-----

| Title     | Tools Shell fish                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:52:07Z`                               |
| Updated @ | `2026-12-06T02:52:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/507) |

-----

# fish

fish（Friendly Interactive Shell）主张"开箱即用"：自动建议、语法高亮、智能补全无需任何配置。代价是**语法不兼容
POSIX/bash**，所以更适合交互使用，脚本仍写 bash。

## 特点

| 特性     | 说明                    |
| ------ | --------------------- |
| 自动建议   | 根据历史与路径灰字提示，`→` 接受    |
| 语法高亮   | 无效命令变红                |
| 补全     | 解析 man 页自动生成          |
| Web 配置 | `fish_config` 在浏览器改主题 |
| 抽象     | 变量、函数、事件清晰            |

## 语法差异

| 场景         | bash                         | fish                        |
| ---------- | ---------------------------- | --------------------------- |
| 设置变量       | `export A=1`                 | `set -x A 1`                |
| 命令替换       | `$(cmd)`                     | `(cmd)`                     |
| 条件         | `if [ -f f ]; then ...; fi`  | `if test -f f; ...; end`    |
| 循环         | `for i in 1 2; do ...; done` | `for i in 1 2; ...; end`    |
| 上一条命令      | `!!`                         | `$history[1]`（无 `!!`）       |
| 重定向 stderr | `2>&1`                       | `2>&1` 相同，也有 `&>`           |
| 别名         | `alias ll='ls -l'`           | `alias ll 'ls -l'` 或 `abbr` |

## 安装与使用

``` bash
sudo apt install fish
chsh -s /usr/bin/fish
fish_config                       # 配置主题
set -U fish_greeting ""           # 关闭欢迎词，-U 为全局持久变量
abbr -a gco 'git checkout'        # 缩写，输入后展开
function mkcd; mkdir -p $argv[1]; and cd $argv[1]; end
funcsave mkcd                     # 保存函数到 ~/.config/fish/functions/
```

配置文件是 `~/.config/fish/config.fish`。

## 变量作用域

| 选项       | 作用域                |
| -------- | ------------------ |
| `set -l` | 当前块（local）         |
| `set -g` | 当前会话（global）       |
| `set -U` | 所有会话并持久（universal） |
| `set -x` | 导出给子进程             |

## 与其它 Shell 的取舍

``` mermaid
flowchart TD
    A["选择交互 Shell"] --> B{"是否要 bash 兼容"}
    B -->|必须| C["bash 或 zsh"]
    B -->|不需要 追求开箱体验| D["fish"]
    C --> E["zsh 配合 oh-my-zsh 获得类似体验"]
```

图中：需要直接复制网上 bash 命令时用 bash/zsh；追求零配置体验用 fish，必要时用 `bash -c` 运行 bash
片段。参见 [zsh 与 oh-my-zsh](0506_Tools_Shell_zsh.md)。

## Reference

  - [fish 官网](https://fishshell.com/)
