-----

| Title     | Tools Shell Glob                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:09:21Z`                               |
| Updated @ | `2026-11-29T16:09:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/210) |

-----

# 通配符与引号

Shell
在执行命令之前，会先对命令行做一系列"展开"（expansion）：通配符、花括号、变量、命令替换……引号则用来**控制哪些展开发生**。理解这两者是写对命令和脚本的基础。

## 通配符（glob）

通配符由 **Shell** 展开成匹配的文件名列表，再交给命令；命令本身看不到通配符。

| 通配符                 | 含义                             | 示例               |
| ------------------- | ------------------------------ | ---------------- |
| `*`                 | 匹配任意长度的任意字符（不含开头的 `.` 和 `/`）   | `*.txt`          |
| `?`                 | 匹配恰好一个字符                       | `file?.log`      |
| `[abc]`             | 匹配括号内任一字符                      | `file[123].txt`  |
| `[a-z]` `[0-9]`     | 字符范围                           | `data[0-9][0-9]` |
| `[!abc]` 或 `[^abc]` | 不在括号内的字符                       | `[!.]*`          |
| `**`                | 递归匹配子目录（需 `shopt -s globstar`） | `**/*.py`        |

``` bash
ls *.log                  # 展开为 a.log b.log ...
echo *                    # 当前目录所有非隐藏文件
echo .*                   # 隐藏文件（也会匹配 . 和 ..）
shopt -s dotglob          # 让 * 也匹配隐藏文件
shopt -s nullglob         # 无匹配时展开为空而不是保留原样
```

没有匹配时，bash 默认保留原字符串（如 `ls *.xyz` 会报找不到文件 `*.xyz`）。

### 与正则表达式的区别

glob 是**文件名匹配**，`*` 代表"任意字符"；正则里的 `*` 是"前一个字符重复"。`grep '*.txt'` 与 `ls
*.txt` 含义不同，见 [正则表达式](0227_Tools_Text_Regex.md)。

## 花括号展开

``` bash
echo file{1,2,3}.txt          # file1.txt file2.txt file3.txt
echo {a..e}                   # a b c d e
echo {01..10}                 # 01 02 ... 10
mkdir -p proj/{src,docs,test}
cp config.conf{,.bak}         # cp config.conf config.conf.bak
```

花括号展开**不检查文件是否存在**，是纯文本生成。

## 引号

下图总结三种引号对展开的影响。

``` mermaid
flowchart LR
    A["无引号"] -->|"发生：通配符、变量、命令替换、分词"| X[展开]
    B["双引号 \"...\""] -->|"发生：变量、命令替换；阻止：通配符、分词"| Y[部分展开]
    C["单引号 '...'"] -->|"全部原样"| Z[字面量]
```

图中：

  - 无引号：所有展开都会发生，且结果按空白**分词**，容易出问题。
  - 双引号：保留变量 `$x` 和命令替换 `$(cmd)` 的展开，但禁止通配符展开和分词。
  - 单引号：里面的一切都是字面字符，包括 `$` 和反斜杠。

| 写法                         | 结果                   |
| -------------------------- | -------------------- |
| `echo $HOME`               | `/home/alice`        |
| `echo "$HOME"`             | `/home/alice`        |
| `echo '$HOME'`             | `$HOME`              |
| `echo "*.txt"`             | `*.txt`（不展开）         |
| `echo "$(date)"`           | 当前日期                 |
| `echo "a \"quoted\" word"` | `a "quoted" word`    |
| `echo $'a\tb'`             | `a<Tab>b`（ANSI-C 引用） |

## 反斜杠转义

反斜杠让下一个字符失去特殊含义：

``` bash
echo a\ b                 # 空格被转义，作为一个参数
echo \$HOME               # 字面 $HOME
echo "line1\nline2"       # 不会换行；换行用 $'line1\nline2' 或 echo -e
```

## 空格问题：为什么要加引号

``` bash
file="my notes.txt"
rm $file                  # 被拆成 my 和 notes.txt 两个参数！
rm "$file"                # 正确
```

**规则：使用变量几乎总是加双引号。** 同理 `for f in $(ls)` 遇到空格文件名会出错，用 `for f in *`
代替。ShellCheck 会警告这类问题，见
[ShellCheck](0221_Tools_Shell_Script_ShellCheck.md)。

## 与命令行工具参数配合

``` bash
find . -name '*.log'      # 引号让 * 交给 find 解释，而不是被 Shell 展开
grep 'a.*b' file          # 正则放进单引号，避免被 Shell 处理
```

不加引号时，若当前目录恰好有匹配的文件，`find . -name *.log` 会被展开成多个参数而出错，见
[find](0043_Tools_File_find.md)。

## 展开顺序（简化）

1.  花括号展开
2.  波浪线展开 `~`
3.  参数与变量展开 `$var`、命令替换 `$(cmd)`、算术展开 `$((1+2))`
4.  分词（按 `IFS`，默认空白）
5.  文件名展开（通配符）
6.  引号移除

## 常见坑

1.  **通配符匹配过多**：`rm *` 在错误目录很危险，先 `echo *` 或 `ls *` 预览。
2.  **文件名以 `-` 开头被当选项**：`rm -- -file` 或 `rm ./-file`。
3.  **参数过长**：`rm *` 文件太多会 `Argument list too long`，改用 `find . -type f
    -delete` 或 `xargs`，见 [xargs](0022_Tools_xargs.md)。
4.  **zsh 的行为不同**：zsh 默认无匹配即报错，且 `*` 的细节略有差异。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [命令替换与变量](0211_Tools_Shell_Variable.md)
  - [重定向](0183_Tools_Shell_Redirect.md)
  - [ls](0023_Tools_File_ls.md)
