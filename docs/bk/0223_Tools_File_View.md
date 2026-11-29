-----

| Title     | Tools File View                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:17:56Z`                               |
| Updated @ | `2026-11-29T16:17:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/223) |

-----

# cat less head tail

查看文件内容的四个基本工具：`cat` 输出全部，`less` 分页浏览，`head` 看开头，`tail` 看结尾（并可实时追踪）。

## 选择指南

| 需求           | 工具     |
| ------------ | ------ |
| 小文件，直接输出或拼接  | `cat`  |
| 大文件，翻页、搜索    | `less` |
| 只看前几行（表头、格式） | `head` |
| 只看最后几行、追踪日志  | `tail` |

## cat

``` bash
cat file                    # 输出整个文件
cat a b > c                 # 合并（concatenate 之名由来）
cat -n file                 # 显示行号
cat -A file                 # 显示不可见字符：$ 表示行尾，^I 表示 Tab，^M 表示 CR
tac file                    # 倒序输出（cat 反过来）
cat > note.txt <<'EOF'      # 用 here-doc 写文件，见重定向文章
hello
EOF
```

`cat -A` 对排查 Windows 换行（`^M$`）、混用 Tab/空格很有用。`cat file | cmd` 常可直接写成 `cmd
file` 或 `cmd < file`，见 [管道](0185_Tools_Shell_Pipe.md)。

## less

``` bash
less file
less +F app.log             # 类似 tail -f，Ctrl+C 暂停后可以回翻，F 继续
cmd | less                  # 分页查看命令输出
less -S file                # 不折行，横向滚动适合宽表格
less -N file                # 显示行号
```

常用快捷键：

| 按键             | 作用                       |
| -------------- | ------------------------ |
| `Space` / `b`  | 向下 / 向上翻一页               |
| `d` / `u`      | 半页                       |
| `j` / `k` 或方向键 | 一行                       |
| `g` / `G`      | 开头 / 末尾                  |
| `/word`        | 向下搜索；`n` / `N` 下一个 / 上一个 |
| `?word`        | 向上搜索                     |
| `&pattern`     | 只显示匹配的行                  |
| `F`            | 跟随末尾（follow）             |
| `v`            | 用 $EDITOR 编辑             |
| `q`            | 退出                       |

`less` 不会一次性载入全部文件，打开几个 GB 的日志也很快。`more` 是它的前身，功能较少。

## head

``` bash
head file                   # 前 10 行
head -n 20 file             # 前 20 行
head -n -5 file             # 除最后 5 行外的全部
head -c 100 file            # 前 100 字节
head -n 1 *.csv             # 多个文件，每个文件带标题
```

## tail

``` bash
tail file                   # 最后 10 行
tail -n 50 file
tail -n +2 file             # 从第 2 行开始到末尾（跳过表头）
tail -f app.log             # 持续追踪新增内容
tail -F app.log             # 同 -f，且文件被轮转（重新创建）后自动重新打开
tail -f a.log b.log         # 同时追踪多个文件
tail -c 100 file
```

`-f` 与 `-F` 的区别：日志被 [logrotate](0276_Tools_OS_logrotate.md) 切割后，`-f`
仍盯着已被改名的旧文件，`-F` 会跟随新文件。

## 取中间若干行

``` bash
sed -n '100,120p' file                 # 100 到 120 行
head -n 120 file | tail -n 21          # 同样效果
awk 'NR>=100 && NR<=120' file
```

见 [sed](0027_Tools_Text_sed.md)、[awk](0052_Tools_Text_awk.md)。

## 过滤追踪

``` bash
tail -f app.log | grep --line-buffered ERROR
tail -f app.log | grep -E 'ERROR|WARN'
journalctl -f                          # systemd 日志的追踪
```

`--line-buffered` 避免管道缓冲导致输出延迟，见 [grep](0025_Tools_Text_grep.md)。

## 工作方式

``` mermaid
flowchart LR
    A[文件] --> B{工具}
    B -->|cat| C[全部写到 stdout]
    B -->|less| D[按需读取，交互分页]
    B -->|head| E[读够 N 行就退出]
    B -->|tail| F[定位到末尾读取 N 行]
    F -->|-f / -F| G[轮询或 inotify 监视新增]
```

图中：

  - `head`、`tail` 只读取需要的部分，对大文件很快（`tail` 从文件末尾向前定位）。
  - `-f` 通过监视文件变化持续输出，是日常追踪日志的标准方式，日志位置见 [系统 log](0127_Tools_OS_log.md)。

## 常见问题

1.  **`cat` 二进制文件后终端乱码**：执行 `reset`，或之后用 `file`、`xxd`、`strings` 查看，见
    [file stat touch](0224_Tools_File_Stat.md)。
2.  **`tail -f` 突然不更新**：日志被轮转，改用 `-F`。
3.  **`less` 退出后内容消失**：用 `less -X` 保留屏幕，或直接 `cat`。
4.  **大文件 `cat | grep`**：直接 `grep pattern file` 更快。
5.  **按字节而非字符截取**：`head -c` 在多字节字符（如中文 UTF-8）中间截断会乱码。

## 相关文章

  - [文件工具总览](0077_Tools_File.md)
  - [文本工具总览](0078_Tools_Text.md)
  - [重定向](0183_Tools_Shell_Redirect.md)
