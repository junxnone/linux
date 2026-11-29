-----

| Title     | Tools Text nano                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:01Z`                               |
| Updated @ | `2026-11-29T16:23:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/233) |

-----

# nano

nano 是一个简单易用的终端文本编辑器，所有常用快捷键都显示在屏幕底部，没有"模式"概念，打开即可编辑。是 Ubuntu
等发行版默认的轻量编辑器，非常适合新手和快速修改配置文件。更强大的选择见
[Vi](0039_Tools_Text_Vi.md)。

## 基本使用

``` bash
nano file.txt                  # 打开（不存在则新建）
nano +25 file.txt              # 打开并定位到第 25 行
sudo nano /etc/hosts           # 编辑需要 root 的文件
nano -w file                   # 不自动换行
nano -l file                   # 显示行号
```

界面底部显示形如 `^G Help ^O Write Out ^X Exit`：**`^` 表示 Ctrl 键**，`M-` 表示 Alt 键。

## 常用快捷键

| 快捷键                 | 功能                                        |
| ------------------- | ----------------------------------------- |
| `Ctrl+O`            | 保存（Write Out），回车确认文件名                     |
| `Ctrl+X`            | 退出；有未保存改动时提示是否保存                          |
| `Ctrl+G`            | 打开帮助                                      |
| `Ctrl+W`            | 搜索；`Alt+W` 查找下一个                          |
| `Ctrl+\`            | 搜索并替换                                     |
| `Ctrl+K`            | **剪切**当前行                                 |
| `Ctrl+U`            | 粘贴（Uncut）                                 |
| `Alt+6`             | 复制当前行                                     |
| `Alt+A`             | 开始选择（标记），移动光标选区，再 `Ctrl+K` 剪切或 `Alt+6` 复制 |
| `Ctrl+_`            | 跳转到指定行列                                   |
| `Alt+U` / `Alt+E`   | 撤销 / 重做                                   |
| `Ctrl+A` / `Ctrl+E` | 行首 / 行尾                                   |
| `Ctrl+Y` / `Ctrl+V` | 上一页 / 下一页                                 |
| `Alt+/` / `Alt+\`   | 文件末尾 / 开头                                 |
| `Ctrl+C`            | 显示当前光标位置                                  |
| `Alt+#`             | 显示 / 隐藏行号                                 |

表后说明：不同版本的快捷键略有差异，以底部的提示为准；某些终端中 `Alt` 键需要设为"Meta"。

## 编辑流程

``` mermaid
flowchart LR
    A["nano file"] --> B[直接输入内容]
    B --> C["Ctrl+O 保存 回车确认"]
    C --> D["Ctrl+X 退出"]
```

图中：

  - 三步完成"打开 → 修改 → 保存 → 退出"，没有 Vi 的命令模式和插入模式切换。
  - 如果不保存直接 `Ctrl+X`，nano 会询问 `Save modified buffer?`，按 `Y` 保存，`N` 放弃。

## 配置：\~/.nanorc

``` text
set linenumbers          # 显示行号
set tabsize 4            # Tab 宽度
set tabstospaces         # Tab 转为空格
set autoindent           # 自动缩进
set mouse                # 启用鼠标
set softwrap             # 软换行
set smooth               # 平滑滚动
include "/usr/share/nano/*.nanorc"    # 启用语法高亮
```

全局配置在 `/etc/nanorc`。语法高亮文件位于 `/usr/share/nano/`。

## 设为默认编辑器

``` bash
export EDITOR=nano                  # 写入 ~/.profile 或 ~/.bashrc，见环境变量文章
sudo update-alternatives --config editor    # Debian 系的系统级选择，见 update-alternatives
```

`git commit`、`crontab -e`、`visudo` 等会根据 `EDITOR`/`VISUAL` 调用编辑器，见 [环境变量与
PATH](0202_Tools_Shell_Env.md)、[update-alternatives](0016_Tools_OS_updatealternatives.md)。

## nano 与 Vi 的对比

| 对比项       | nano   | Vi/Vim                                              |
| --------- | ------ | --------------------------------------------------- |
| 学习成本      | 极低     | 较高（模式、命令）                                           |
| 快捷键提示     | 屏幕底部常显 | 需记忆                                                 |
| 编辑效率（熟练后） | 一般     | 很高                                                  |
| 扩展能力      | 弱      | 强（插件，见 [Vi Plugins](0017_Tools_Text_Vi_Plugins.md)） |
| 默认存在      | 常见     | 几乎所有系统                                              |
| 适用场景      | 偶尔改配置  | 长期开发、大量编辑                                           |

## 常见问题

1.  **粘贴时缩进乱了**：终端粘贴时开启 `autoindent` 会叠加缩进，临时按 `Alt+I` 关闭自动缩进。
2.  **保存时提示 permission denied**：没用 sudo；用 `Ctrl+X` 退出后 `sudo nano file`
    重新编辑。
3.  **想保留备份**：`set backup`，或启动时加 `-B`。
4.  **Windows 换行**：`Alt+D` 切换 DOS 格式，或用 `dos2unix`。
5.  **中文乱码**：确认终端和 `locale` 为 UTF-8。

## 相关文章

  - [Vi](0039_Tools_Text_Vi.md)、[Vim 配置](0234_Tools_Text_Vi_Config.md)
  - [文本工具总览](0078_Tools_Text.md)
  - [sudo 与 sudoers](0204_Tools_OS_sudo.md)
