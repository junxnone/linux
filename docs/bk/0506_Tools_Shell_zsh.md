-----

| Title     | Tools Shell zsh                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:50Z`                               |
| Updated @ | `2026-12-07T04:06:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/506) |

-----

# zsh 与 oh-my-zsh

zsh 是功能强大的交互式 Shell，兼容大多数 bash 语法，但补全、通配、主题更出色。macOS 已默认使用。**oh-my-zsh**
是社区的 zsh 配置框架，带插件和主题。Shell 基础见 [Shell](0134_Tools_Shell.md)。

## zsh 相比 bash 的优势

| 特性   | 说明                                     |
| ---- | -------------------------------------- |
| 智能补全 | 菜单选择，补全参数、选项、远程路径                      |
| 扩展通配 | `**/*.py` 递归，`*.(jpg\|png)`，`*(.)` 仅文件 |
| 拼写纠错 | `setopt correct`                       |
| 共享历史 | `setopt share_history`                 |
| 目录栈  | `cd -`、`d` 列表、`setopt auto_cd`         |
| 主题   | 提示符更易定制                                |

## 安装

``` bash
sudo apt install zsh
chsh -s $(which zsh)                  # 设为默认 Shell，重新登录生效
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

## oh-my-zsh 配置

``` bash
# ~/.zshrc
ZSH_THEME="robbyrussell"
plugins=(git z sudo extract colored-man-pages)
source $ZSH/oh-my-zsh.sh
```

| 插件                      | 作用                 |
| ----------------------- | ------------------ |
| git                     | 大量别名 `gst`、`gco`   |
| z                       | 按使用频率跳转目录          |
| sudo                    | 连按两下 ESC 给命令加 sudo |
| zsh-autosuggestions     | 根据历史灰字提示（需单独安装）    |
| zsh-syntax-highlighting | 命令实时高亮（需单独安装）      |

``` bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
```

## 启动流程

``` mermaid
flowchart LR
    A[".zshenv 所有 zsh"] --> B[".zprofile 登录"]
    B --> C[".zshrc 交互"]
    C --> D["oh-my-zsh.sh 加载主题与插件"]
    D --> E[".zlogin 登录后"]
```

图中：几个启动文件按顺序加载；环境变量放 `.zshenv`/`.zprofile`，交互设置放 `.zshrc`。顺序详情见 [Shell
启动文件加载顺序](0511_Tools_Shell_Startup.md)。

## 注意

  - 启动慢时用 `zprof` 排查插件；插件不超过 10 个。
  - 脚本仍用 `#!/bin/bash`，不要依赖 zsh 特性。
  - 轻量替代：`zinit`/`antidote` 插件管理器，或 [fish](0507_Tools_Shell_fish.md)。

## Reference

  - [oh-my-zsh](https://ohmyz.sh/)
  - [zsh 手册](https://zsh.sourceforge.io/Doc/)
