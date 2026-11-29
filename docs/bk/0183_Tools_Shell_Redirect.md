-----

| Title     | Tools Shell Redirect                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:10Z`                               |
| Updated @ | `2026-11-29T15:50:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/183) |

-----

# 重定向

Shell 启动的每个进程默认有三个标准文件描述符（fd）。重定向就是在命令执行前，由 Shell 改变这些 fd 指向的目标（文件、另一个
fd 或管道）。

## 标准流

| fd | 名称     | 默认指向   | 说明           |
| -- | ------ | ------ | ------------ |
| 0  | stdin  | 键盘（终端） | 标准输入         |
| 1  | stdout | 终端屏幕   | 标准输出，正常结果    |
| 2  | stderr | 终端屏幕   | 标准错误，错误与诊断信息 |

表后说明：三个流各自独立，所以可以把正常输出和错误信息分别送往不同位置；`fd` 是 file descriptor（文件描述符）的缩写。

## 基本语法

| 写法                     | 含义                       |
| ---------------------- | ------------------------ |
| `cmd > file`           | stdout 覆盖写入 file         |
| `cmd >> file`          | stdout 追加到 file          |
| `cmd < file`           | 从 file 读取 stdin          |
| `cmd 2> file`          | stderr 覆盖写入 file         |
| `cmd 2>> file`         | stderr 追加到 file          |
| `cmd > file 2>&1`      | stdout 和 stderr 都写入 file |
| `cmd &> file`          | 同上（bash 简写）              |
| `cmd 2>&1 \| other`    | stderr 并入 stdout 后进入管道   |
| `cmd > /dev/null 2>&1` | 丢弃所有输出                   |

表后说明：`N>&M` 的意思是"让 fd N 指向 fd M 当前指向的位置"；`/dev/null` 是丢弃一切写入的特殊文件。

``` bash
ls /etc /nonexistent > out.txt 2> err.txt   # 正常与错误分开保存
ls /etc /nonexistent > all.txt 2>&1         # 合并保存
echo "line" >> log.txt                      # 追加
wc -l < /etc/passwd                         # 从文件读 stdin
```

## 顺序很重要

重定向按**从左到右**依次生效。

``` bash
cmd > file 2>&1   # 正确：先把 stdout 指向 file，再让 stderr 跟随 stdout
cmd 2>&1 > file   # 不同：stderr 先指向终端（stdout 当时的位置），之后 stdout 才指向 file
```

下图对比这两种写法最终的 fd 指向。

``` mermaid
flowchart LR
    subgraph A["cmd > file 2>&1"]
        A1[stdout] --> AF[file]
        A2[stderr] --> AF
    end
    subgraph B["cmd 2>&1 > file"]
        B1[stdout] --> BF[file]
        B2[stderr] --> BT[终端]
    end
```

图中：

  - 左侧 A：两个流最终都进入 file，适合保存完整日志。
  - 右侧 B：只有 stdout 进入 file，stderr 仍显示在终端；这是常见的写反错误。
  - 箭头表示 fd 最终指向的位置；关键结论是 `2>&1` 复制的是**执行那一刻**的 stdout 目标。

## Here Document 与 Here String

``` bash
cat > hello.sh <<'EOF'
echo "$HOME"
EOF
```

  - `<<EOF ... EOF`：here-document，把多行文本作为 stdin。
  - 分隔符加引号（`<<'EOF'`）时，正文中的 `$var`、反引号不会被展开；不加引号则会展开。
  - `<<<"text"`：here-string，把一个字符串作为 stdin，例如 `grep foo <<<"foo bar"`。
  - `<<-EOF`：去掉正文行首的 Tab 缩进，便于脚本内排版。

## 常见用法

``` bash
cmd > /dev/null              # 只保留错误信息
cmd 2> /dev/null             # 只保留正常输出
cmd 2>&1 | tee run.log       # 终端显示同时保存到文件
exec > script.log 2>&1       # 让当前脚本之后的所有输出都进入日志
```

## 常见坑

1.  **`>` 会先清空文件**：`sort a.txt > a.txt` 会得到空文件，因为 Shell 先截断再启动
    sort。应写到临时文件再 `mv`，或用 `sort -o a.txt a.txt`。
2.  **`sudo cmd > /root/file` 失败**：重定向由当前用户的 Shell 完成，不是 sudo。改用 `cmd |
    sudo tee /root/file` 或 `sudo sh -c 'cmd > /root/file'`。
3.  **`set -o noclobber`**：开启后 `>` 不会覆盖已有文件，需要 `>|` 强制覆盖。
4.  **`&>` 与 `|&` 是 bash 扩展**：写给 `sh`/dash 的脚本里请使用 `> file 2>&1`。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [Shell 快捷键](0135_Tools_Shell_hotkey.md)
