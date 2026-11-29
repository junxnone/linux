-----

| Title     | Tools Shell Alias                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:12:58Z`                               |
| Updated @ | `2026-11-29T16:12:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/212) |

-----

# 别名与函数

别名（alias）和函数（function）都能把常用的长命令封装成短名字。别名适合简单替换；函数能接收参数、含逻辑，更强大。

## 别名

``` bash
alias ll='ls -alF'            # 定义
alias gs='git status'
alias grep='grep --color=auto'
alias                         # 列出所有别名
unalias ll                    # 删除
\ls                           # 反斜杠绕过别名，执行原命令
command ls                    # 同样绕过别名和函数
```

要点：

  - 别名只是**文本替换**，发生在命令行解析的最前面，不能接收位置参数（`$1` 无效）。
  - 别名默认只在**交互式** Shell 中生效，脚本里不会展开（需 `shopt -s expand_aliases`，不建议）。
  - 要永久生效，写进 `~/.bashrc`，见 [bashrc](0102_Linux_bashrc.md)。

## 函数

``` bash
mkcd() {
    mkdir -p -- "$1" && cd -- "$1"
}

extract() {
    case "$1" in
        *.tar.gz|*.tgz) tar -xzf "$1" ;;
        *.tar.xz)       tar -xJf "$1" ;;
        *.zip)          unzip "$1" ;;
        *)              echo "unsupported: $1" >&2; return 1 ;;
    esac
}
```

  - 调用：`mkcd newdir`，函数里用 `$1`、`$@` 等位置参数。
  - `return N` 返回退出码；函数的输出通过 stdout 给出。
  - 函数在**当前 Shell**中运行，因此可以 `cd`、修改变量，这是它比"独立脚本"方便的地方。
  - 用 `local` 声明局部变量，避免污染全局：`local tmp=...`，详见
    [函数](0217_Tools_Shell_Script_Function.md)。

## 别名与函数对比

| 项目  | 别名                  | 函数         |
| --- | ------------------- | ---------- |
| 本质  | 文本替换                | 真正的代码块     |
| 参数  | 不能引用 `$1`           | 可以         |
| 逻辑  | 不能写条件和循环            | 可以         |
| 优先级 | 最高                  | 次于别名       |
| 适合  | `ll`、`grep --color` | 带参数、多步骤的操作 |

## 命令解析优先级

``` mermaid
flowchart LR
    A[输入命令] --> B[别名]
    B -->|没有| C[关键字 if for while]
    C -->|没有| D[函数]
    D -->|没有| E[内建命令 cd echo]
    E -->|没有| F[PATH 中的可执行文件]
```

图中：

  - Shell 依次查找，先命中者优先；所以同名时别名会盖过函数，函数会盖过外部程序。
  - `type name` 能显示该名字实际指向哪一种；`type -a` 列出所有层级的同名项。
  - 关键结论：覆盖系统命令（如 `alias rm='rm -i'`）要谨慎，脚本里请使用 `command rm`
    或绝对路径避免被改变行为。

## 查看与管理

``` bash
type ll                  # ll is aliased to `ls -alF'
type mkcd                # 显示函数定义
declare -f mkcd          # 打印函数源码
declare -F               # 仅列出函数名
unset -f mkcd            # 删除函数
```

## 实用示例

``` bash
alias ..='cd ..'
alias ...='cd ../..'
alias df='df -h'
alias du='du -h'
alias please='sudo $(history -p !!)'    # 简单的重试
alias myip='curl -s ifconfig.me'
alias ports='ss -tulpn'
```

``` bash
# 带参数的"别名"必须用函数
backup() { cp -a -- "$1" "$1.bak.$(date +%Y%m%d-%H%M%S)"; }
```

## 组织方式

  - 少量别名直接放 `~/.bashrc`；较多时拆到 `~/.bash_aliases`（Ubuntu 的默认 `.bashrc`
    会自动加载它）。
  - 修改后 `source ~/.bashrc` 立即生效。
  - 想让 `sudo ll` 也能用别名：`alias sudo='sudo '`（末尾空格使后一个单词也进行别名展开）。

## 常见问题

1.  **别名里想用参数**：改用函数。
2.  **脚本里别名不生效**：脚本中不要依赖别名，直接写完整命令。
3.  **函数名与命令同名导致递归**：函数内部想调用原命令，用 `command name`，如 `ls() { command ls
    --color=auto "$@"; }`。
4.  **别名里使用引号嵌套困难**：改写成函数。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [Shell 快捷键](0135_Tools_Shell_hotkey.md)
  - [命令替换与变量](0211_Tools_Shell_Variable.md)
  - [history](0049_Tools_history.md)
