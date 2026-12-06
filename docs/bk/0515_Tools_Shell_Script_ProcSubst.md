-----

| Title     | Tools Shell Script ProcSubst                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:28Z`                               |
| Updated @ | `2026-12-06T02:55:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/515) |

-----

# 进程替换

进程替换（process substitution）`<(cmd)` 把命令的输出当作**一个文件名**传给另一个命令，`>(cmd)`
则把一个命令的输入当作文件。它让只接受文件参数的工具（`diff`、`comm`、`paste`）可以直接处理命令输出，免去临时文件。管道见
[管道](0185_Tools_Shell_Pipe.md)。

## 基本用法

``` bash
diff <(sort a.txt) <(sort b.txt)          # 比较排序后的内容
comm -12 <(sort a) <(sort b)              # 交集
paste <(cut -f1 x) <(cut -f2 y)
echo <(true)                              # 打印 /dev/fd/63
```

bash 把 `<(cmd)` 展开为类似 `/dev/fd/63` 的路径，命令会像读文件一样读取它。

## 与管道的区别

| 项目             | 管道 `a \| b`            | 进程替换 `b <(a)`                               |
| -------------- | ---------------------- | ------------------------------------------- |
| 数据通路           | a 的 stdout → b 的 stdin | a 的输出 → 一个文件路径参数                            |
| 输入个数           | 一路                     | 多路（`diff <(a) <(b)`）                        |
| 对 `while read` | 循环在子 Shell 里，变量丢失      | `while read ...; done < <(cmd)` 保持在当前 Shell |

## 保留变量

``` bash
count=0
cat file | while read -r l; do ((count++)); done
echo $count                       # 0，循环在子 Shell 中执行

count=0
while read -r l; do ((count++)); done < <(cat file)
echo $count                       # 正确
```

## 输出替换

``` bash
# 同时写入文件并过滤
cmd 2> >(tee err.log >&2)
# 日志既保存又压缩
tar cf - dir | tee >(sha256sum > sum.txt) | gzip > dir.tgz
```

`tee >(...)` 可以把一份数据分发给多个消费者。

## 原理

``` mermaid
flowchart LR
    A["bash 解析 b <(a)"] --> B["创建匿名管道"]
    B --> C["启动 a 其 stdout 接管道写端"]
    B --> D["把读端 /dev/fd/N 作为参数传给 b"]
    D --> E["b 打开该路径读取数据"]
```

图中：本质仍是管道，只是**用 `/dev/fd/N` 路径表示**，所以只能顺序读取，不能 `seek`，也不能多次读。

## 注意

  - 仅 bash/zsh/ksh 支持；POSIX `sh`（如 dash）不支持。
  - 有些程序要求可 `seek` 的真实文件（如部分 `zip`、`unzip`），不适用。
  - 命令参数里不能含空格路径的限制不存在，因为 fd 路径固定。

## Reference

  - [Process
    Substitution](https://www.gnu.org/software/bash/manual/html_node/Process-Substitution.html)
