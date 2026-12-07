-----

| Title     | Tools Shell Completion                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:52:21Z`                               |
| Updated @ | `2026-12-07T04:06:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/509) |

-----

# 命令补全机制

按 Tab 补全命令、选项、文件名，是命令行效率的关键。bash 的补全由 **bash-completion** 包及 `complete`
内建命令实现。

## 补全层次

| 层次       | 补全内容                                     |
| -------- | ---------------------------------------- |
| 命令名      | 来自 `PATH`、别名、函数、内建                       |
| 文件名      | 默认回退                                     |
| 命令参数     | 由该命令的补全规则决定，如 `git ch<Tab>` → `checkout` |
| 变量/用户/主机 | `$HO<Tab>`、`~us<Tab>`、`ssh <Tab>`        |

## 安装与启用

``` bash
sudo apt install bash-completion
# ~/.bashrc 中确保已 source
[ -f /usr/share/bash-completion/bash_completion ] && . /usr/share/bash-completion/bash_completion
```

补全脚本位于 `/usr/share/bash-completion/completions/` 或
`/etc/bash_completion.d/`。为 kubectl、docker、helm 等工具生成：

``` bash
kubectl completion bash | sudo tee /etc/bash_completion.d/kubectl
source <(helm completion bash)
```

## 工作原理

``` mermaid
flowchart LR
    A["用户按 Tab"] --> B["readline 触发补全"]
    B --> C["查找 complete 注册的规则"]
    C --> D["调用补全函数 _git _ssh"]
    D --> E["填充 COMPREPLY 数组"]
    E --> F["显示候选 补全公共前缀"]
```

图中：每个命令通过 `complete -F 函数 命令` 注册；补全函数读 `COMP_WORDS`（已输入的词）与
`COMP_CWORD`（当前词序号），把候选写入 `COMPREPLY`。

## 自定义补全

``` bash
_mydeploy() {
  local cur=${COMP_WORDS[COMP_CWORD]}
  COMPREPLY=( $(compgen -W "dev staging prod" -- "$cur") )
}
complete -F _mydeploy mydeploy

complete -W "start stop restart" myservice      # 固定词表
complete -A directory cdp                       # 内置类型：目录
complete -p                                     # 列出所有规则
```

`compgen` 用于生成候选，`-W` 词表、`-f` 文件、`-d` 目录、`-c` 命令。

## 设置技巧

``` bash
# ~/.inputrc
set completion-ignore-case on
set show-all-if-ambiguous on
set colored-stats on
"\e[A": history-search-backward
"\e[B": history-search-forward
```

zsh 使用 `compinit` 与 `_arguments` 系统，补全能力更强，见 [zsh 与
oh-my-zsh](0506_Tools_Shell_zsh.md)；模糊补全可用 [fzf 与
zoxide](0510_Tools_Shell_fzf.md)。

## Reference

  - [bash-completion](https://github.com/scop/bash-completion)
  - `man bash` 的 Programmable Completion 一节
