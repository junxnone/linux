-----

| Title     | Tools Shell fzf                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:52:28Z`                               |
| Updated @ | `2026-12-07T04:06:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/510) |

-----

# fzf 与 zoxide

**fzf** 是通用的命令行模糊查找器，**zoxide** 是智能
`cd`（记住常去目录）。二者能把"找文件、翻历史、跳目录"从逐字输入变成输入几个字符即可。

## fzf

``` bash
sudo apt install fzf
fzf                                  # 在当前目录文件中模糊搜索
vim $(fzf)                           # 选中后编辑
git branch | fzf | xargs git checkout
ps -ef | fzf --header-lines=1 | awk '{print $2}'
```

启用快捷键与补全（写入 `~/.bashrc`）：

``` bash
eval "$(fzf --bash)"                 # fzf 0.48+ ；旧版 source /usr/share/doc/fzf/examples/key-bindings.bash
```

| 快捷键       | 功能                                          |
| --------- | ------------------------------------------- |
| `Ctrl-R`  | 模糊搜索命令历史，见 [history](0049_Tools_history.md) |
| `Ctrl-T`  | 模糊选择文件，插入命令行                                |
| `Alt-C`   | 模糊选择目录并 `cd`                                |
| `**<Tab>` | 触发路径补全，如 `vim **<Tab>`                      |

## 配置

``` bash
export FZF_DEFAULT_COMMAND='fd --type f --hidden --exclude .git'
export FZF_DEFAULT_OPTS='--height 40% --layout=reverse --border'
export FZF_CTRL_T_OPTS="--preview 'bat --color=always {} | head -100'"
```

`fd`、`ripgrep` 比 `find` 更快，见 [fd 与 ripgrep](0519_Tools_File_fdrg.md)。

## zoxide

``` bash
sudo apt install zoxide
echo 'eval "$(zoxide init bash)"' >> ~/.bashrc
z proj                # 跳到最匹配 "proj" 的常用目录
z foo bar             # 同时匹配多个关键字
zi                    # 交互式选择（需要 fzf）
zoxide query -ls      # 查看数据库与得分
```

## zoxide 原理

``` mermaid
flowchart LR
    A["每次 cd 时记录目录"] --> B["数据库 访问次数 与 最近时间"]
    B --> C["z 关键字 按 frecency 评分"]
    C --> D["跳转到得分最高目录"]
```

图中：frecency 综合频率（frequency）与最近性（recency），常用且近期去过的目录得分最高。

## 搭配使用

  - 在 [tmux](0051_Tools_Remote_tmux.md) 里：fzf 选择会话、窗口。
  - 在 git：`git log --oneline | fzf --preview 'git show {1}'`。
  - 在 [提示符](0508_Tools_Shell_Prompt.md) 中不会冲突，两者独立。

## Reference

  - [fzf](https://github.com/junegunn/fzf)
  - [zoxide](https://github.com/ajeetdsouza/zoxide)
