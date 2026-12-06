-----

| Title     | Tools Shell Prompt                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:52:14Z`                               |
| Updated @ | `2026-12-06T02:52:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/508) |

-----

# 提示符 PS1 与 starship

提示符（prompt）是 Shell 每条命令前显示的文字。bash 通过变量 **PS1** 控制，zsh 为
`PROMPT`。**starship** 是跨 Shell 的快速提示符，自动显示 git 分支、语言版本、命令耗时等。

## PS1 转义

| 序列          | 含义                   |
| ----------- | -------------------- |
| `\u`        | 用户名                  |
| `\h` / `\H` | 主机名                  |
| `\w` / `\W` | 当前目录（完整 / 仅最后一级）     |
| `\$`        | 普通用户 `$`，root `#`    |
| `\t` `\d`   | 时间、日期                |
| `\n`        | 换行                   |
| `\[ \]`     | 包裹不可见字符（颜色），避免行宽计算错误 |

``` bash
PS1='\u@\h:\w\$ '
PS1='\[\e[32m\]\u@\h\[\e[0m\]:\[\e[34m\]\w\[\e[0m\]\$ '     # 绿色用户，蓝色路径
```

写入 `~/.bashrc` 永久生效，见 [bashrc](0102_Linux_bashrc.md)。

## 动态内容

``` bash
parse_git_branch() { git branch 2>/dev/null | sed -n 's/^\* //p'; }
PS1='\w $(parse_git_branch) \$ '        # 注意单引号，让每次重新求值
PROMPT_COMMAND='history -a'             # 每次显示提示符前执行
```

PS2 为续行提示符，PS4 是 `set -x` 调试前缀，见
[脚本调试](0220_Tools_Shell_Script_Debug.md)。

## starship

``` bash
curl -sS https://starship.rs/install.sh | sh
echo 'eval "$(starship init bash)"' >> ~/.bashrc     # zsh 改为 zsh，fish 用 starship init fish | source
mkdir -p ~/.config && starship preset nerd-font-symbols -o ~/.config/starship.toml
```

``` toml
# ~/.config/starship.toml
add_newline = true
[character]
success_symbol = "[➜](bold green)"
error_symbol = "[✗](bold red)"
[directory]
truncation_length = 3
[git_branch]
symbol = " "
[cmd_duration]
min_time = 2000
```

图标需要 Nerd Font，见 [终端模拟器与字体](0488_Linux_Basic_Terminal.md)。

## 工作原理

``` mermaid
flowchart LR
    A["命令执行完毕"] --> B["Shell 调用 starship prompt"]
    B --> C["检测目录 git 语言 环境"]
    C --> D["渲染 modules 为字符串"]
    D --> E["作为提示符显示"]
```

图中：starship 是独立的二进制，Shell 每次出提示符前调用它；因此跨 bash/zsh/fish 统一，且用 Rust
编写所以延迟低。

## Reference

  - [starship](https://starship.rs/)
  - `man bash` 的 PROMPTING 一节
