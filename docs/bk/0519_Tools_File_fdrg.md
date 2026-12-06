-----

| Title     | Tools File fdrg                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:57Z`                               |
| Updated @ | `2026-12-06T02:55:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/519) |

-----

# fd 与 ripgrep

**fd** 是 `find` 的现代替代，**ripgrep（rg）** 是 `grep -r` 的现代替代。二者默认**遵守
.gitignore、忽略隐藏文件、并行搜索、结果高亮**，在代码仓库中通常快一个数量级，语法也更简洁。传统工具见
[find](0043_Tools_File_find.md)、[grep](0025_Tools_Text_grep.md)。

## 安装

``` bash
sudo apt install fd-find ripgrep     # Debian/Ubuntu，fd 命令叫 fdfind
ln -s $(which fdfind) ~/.local/bin/fd
```

## fd

``` bash
fd pattern                  # 按文件名正则搜索（默认忽略大小写，有大写则敏感）
fd -e py                    # 扩展名 .py
fd -t d src                 # 仅目录（f 文件，l 链接，x 可执行）
fd -H -I secret             # -H 含隐藏，-I 不遵守 .gitignore
fd -e log -x gzip           # 对结果执行命令（并行）
fd -e jpg -X ls -lh         # 一次性传入所有结果
fd --changed-within 1d      # 一天内修改
fd -S +10M                  # 大于 10MB
```

## ripgrep

``` bash
rg 'TODO'                   # 递归搜索内容
rg -i error -t py           # 忽略大小写，仅 Python 文件
rg -n -C 3 'def main'       # 行号 + 上下文
rg -l 'import os'           # 只列文件名
rg -g '*.{c,h}' 'malloc'    # glob 过滤
rg -w word                  # 整词
rg -F 'a.b'                 # 固定字符串，不是正则
rg --stats pattern          # 统计
rg -U 'foo\nbar'            # 多行匹配
rg -z 'x' archive.gz        # 搜索压缩文件
rg --files | rg README      # 列出被搜索的文件
```

## 对照

| 需求                       | find / grep                   | fd / rg           |
| ------------------------ | ----------------------------- | ----------------- |
| 找 `.py` 文件               | `find . -name '*.py'`         | `fd -e py`        |
| 目录下含内容                   | `grep -rn foo .`              | `rg -n foo`       |
| 排除 `.git` `node_modules` | 手工 `-prune` / `--exclude-dir` | 默认遵守 `.gitignore` |
| 对结果执行                    | `find ... -exec` / `xargs`    | `fd -x`           |

## 为什么快

``` mermaid
flowchart LR
    A["遍历目录 并行"] --> B["跳过 gitignore 与二进制"]
    B --> C["有限自动机 正则 SIMD 加速"]
    C --> D["内存映射读取 多线程"]
    D --> E["高亮输出"]
```

图中：并行遍历、少读文件、高效正则引擎三者叠加；在大仓库里可以替代编辑器的全局搜索。

## 与 fzf 联用

``` bash
export FZF_DEFAULT_COMMAND='fd --type f'
rg -n . | fzf
```

见 [fzf 与 zoxide](0510_Tools_Shell_fzf.md)。

## Reference

  - [fd](https://github.com/sharkdp/fd)
  - [ripgrep](https://github.com/BurntSushi/ripgrep)
