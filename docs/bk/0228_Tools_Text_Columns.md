-----

| Title     | Tools Text Columns                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:22Z`                               |
| Updated @ | `2026-11-29T16:18:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/228) |

-----

# cut paste join

三个按"列"处理文本的小工具：`cut` 提取列，`paste` 横向拼接，`join` 按关键字合并两个文件（类似数据库的 JOIN）。

## cut：提取列

``` bash
cut -d: -f1 /etc/passwd             # 以 : 分隔，取第 1 列（用户名）
cut -d: -f1,3 /etc/passwd           # 取第 1、3 列
cut -d: -f3- /etc/passwd            # 第 3 列到末尾
cut -c1-10 file                     # 按字符位置取前 10 个字符
cut -b1-4 file                      # 按字节
cut -d, -f2 data.csv --output-delimiter=' '
```

| 选项             | 含义                          |
| -------------- | --------------------------- |
| `-d CHAR`      | 字段分隔符（单个字符，默认 Tab）          |
| `-f LIST`      | 选择字段，如 `1`、`1,3`、`2-4`、`3-` |
| `-c LIST`      | 按字符位置                       |
| `-b LIST`      | 按字节位置                       |
| `--complement` | 反选                          |
| `-s`           | 只输出含分隔符的行                   |

局限：`cut` 只能用**单个字符**分隔，且对多个连续空格视为多个分隔符。处理对齐的列（如 `ps`、`df` 输出）用 `awk
'{print $2}'`，见 [awk](0052_Tools_Text_awk.md)；也可先用 `tr -s ' '` 压缩空格，见
[tr](0026_Tools_Text_tr.md)。

``` bash
ls -l | tr -s ' ' | cut -d' ' -f1,9
```

## paste：横向合并

``` bash
paste a.txt b.txt                   # 逐行合并，用 Tab 分隔
paste -d, a.txt b.txt               # 用逗号分隔
paste -s a.txt                      # 把一个文件的所有行合并成一行（serial）
paste -sd, a.txt                    # 用逗号拼接所有行：1,2,3
paste - - - < file                  # 每 3 行合并成 1 行
```

与 `cat` 的区别：`cat a b` 是**纵向**连接（先 a 后 b），`paste a b` 是**横向**连接（行与行对齐）。

## join：按键合并

`join` 要求两个文件**按连接字段排序**，然后把键相同的行合并：

``` bash
# users.txt:  1 alice      scores.txt:  1 90
#             2 bob                     2 85
join users.txt scores.txt               # 1 alice 90 / 2 bob 85
join -1 1 -2 1 a.txt b.txt              # 指定两个文件的连接字段（默认第 1 列）
join -t, a.csv b.csv                    # 逗号分隔
join -a1 a.txt b.txt                    # 左连接：保留 a 中没匹配的行
join -v1 a.txt b.txt                    # 只输出 a 中没有匹配的行
join <(sort a.txt) <(sort b.txt)        # 先排序（进程替换）
```

| 选项              | 含义                    |
| --------------- | --------------------- |
| `-1 N` / `-2 N` | 文件 1/文件 2 的连接字段号      |
| `-t CHAR`       | 字段分隔符                 |
| `-a N`          | 额外输出文件 N 中不匹配的行       |
| `-v N`          | 只输出文件 N 中不匹配的行        |
| `-o LIST`       | 自定义输出列，如 `-o 1.1,2.2` |

排序见 [sort](0031_Tools_Text_sort.md)。

## 三者的数据流

``` mermaid
flowchart LR
    A[文件] -->|cut -f| B[提取若干列]
    C[文件1] --> P[paste 逐行并排]
    D[文件2] --> P
    E[已排序文件1] --> J[join 按键匹配]
    F[已排序文件2] --> J
    J --> K[合并后的行]
```

图中：

  - `cut` 把一个文件"竖切"，保留需要的列。
  - `paste` 把多个文件按行号对应"并排"，不看内容。
  - `join` 根据键的值匹配，更像数据库的内连接；前提是两侧已排序。

## 组合示例

``` bash
# 统计登录 Shell 的分布
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -nr

# 把用户名和 UID 配对输出
paste <(cut -d: -f1 /etc/passwd) <(cut -d: -f3 /etc/passwd) | head -3

# 两个 CSV 按第一列合并
join -t, <(sort -t, -k1,1 a.csv) <(sort -t, -k1,1 b.csv)

# 转换行为逗号分隔的一行
seq 1 5 | paste -sd,        # 1,2,3,4,5
```

`uniq` 见 [uniq 与 wc](0229_Tools_Text_uniq.md)。

## 常见问题

1.  **`cut: the delimiter must be a single
    character`**：分隔符只能是一个字符，复杂分隔改用
    `awk -F`。
2.  **`join` 结果为空**：输入没有按连接字段排序，或排序时用了不同的 locale（先 `export LC_ALL=C`）。
3.  **CSV 含引号内逗号**：`cut`/`join` 无法正确处理，使用 `csvkit`、`awk` 或脚本语言。
4.  **`paste` 行数不一致**：短的文件用空串补齐。
5.  **中文按字符截取**：`cut -c` 在部分环境按字节，使用 `cut -c` 前确认 `locale` 为 UTF-8。

## 相关文章

  - [文本工具总览](0078_Tools_Text.md)
  - [sort](0031_Tools_Text_sort.md)
  - [管道](0185_Tools_Shell_Pipe.md)
