-----

| Title     | Tools Text uniq                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:28Z`                               |
| Updated @ | `2026-11-29T16:18:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/229) |

-----

# uniq wc

`uniq` 处理**相邻重复行**，`wc` 统计行数、单词数和字节数。两者常和 `sort` 组合，完成去重、计数和排行。

## uniq

**重要前提：`uniq` 只比较相邻的行**，因此通常要先 `sort`。

``` bash
sort file | uniq                # 去重
sort -u file                    # 等价于上一条，更简洁
sort file | uniq -c             # 每行前面加上出现次数
sort file | uniq -d             # 只显示重复过的行（每组一条）
sort file | uniq -u             # 只显示只出现一次的行
uniq -i file                    # 忽略大小写比较
uniq -f1 file                   # 跳过前 1 个字段后比较
uniq -s3 -w5 file               # 跳过 3 个字符，比较随后的 5 个字符
```

| 选项                       | 含义                               |
| ------------------------ | -------------------------------- |
| `-c`                     | 在每行前面显示重复次数                      |
| `-d`                     | 仅输出重复的行                          |
| `-D`                     | 输出所有重复的行（不合并）                    |
| `-u`                     | 仅输出不重复的行                         |
| `-i`                     | 忽略大小写                            |
| `-f N` / `-s N` / `-w N` | 跳过 N 个字段 / 跳过 N 个字符 / 只比较前 N 个字符 |

## wc

``` bash
wc file                         # 行数 单词数 字节数 文件名
wc -l file                      # 只统计行数
wc -w file                      # 单词数
wc -c file                      # 字节数
wc -m file                      # 字符数（多字节编码下与 -c 不同）
wc -L file                      # 最长一行的显示宽度
ls | wc -l                      # 当前目录条目数
wc -l *.log                     # 多个文件，并显示总计
```

读取标准输入时不显示文件名：`cat a.txt | wc -l` 只输出数字，便于脚本使用。

## 经典组合：排行统计

``` bash
# 访问日志里请求次数最多的 10 个 IP
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -10
```

``` mermaid
flowchart LR
    A[access.log] --> B["awk 取第 1 列 IP"]
    B --> C["sort 让相同 IP 相邻"]
    C --> D["uniq -c 统计每个 IP 的次数"]
    D --> E["sort -nr 按次数降序"]
    E --> F["head -10 取前 10"]
```

图中：

  - 每一步都是一个小工具：提取 → 排序 → 计数 → 再排序 → 截取。
  - 第一个 `sort` 是必须的，否则相同 IP 不相邻，`uniq` 会把它们当成多组；第二个 `sort -nr`
    是**数值逆序**排序。
  - 关键结论：这个 `sort | uniq -c | sort -nr` 是 Shell 里的"GROUP BY + COUNT +
    ORDER BY"。

更多例子：

``` bash
cut -d: -f7 /etc/passwd | sort | uniq -c | sort -rn      # 各登录 Shell 的用户数
history | awk '{print $2}' | sort | uniq -c | sort -rn | head   # 最常用命令
sort a.txt b.txt | uniq -d                                # 两个文件的共同行
sort a.txt b.txt | uniq -u                                # 只出现在一个文件中的行（对称差，前提各自无重复）
comm -12 <(sort a.txt) <(sort b.txt)                      # 交集的另一种做法
```

## 去重但保持原始顺序

`sort | uniq` 会改变顺序。要保持首次出现的顺序，用 awk：

``` bash
awk '!seen[$0]++' file
```

其中 `seen` 是关联数组，`seen[$0]++` 第一次出现时值为 0（取反后为真，打印该行），之后递增，不再打印。

## 其他统计技巧

``` bash
wc -l < file                    # 重定向输入，只输出数字，不含文件名
find . -type f | wc -l          # 文件数量
grep -c pattern file            # 匹配行数（比 grep | wc -l 更快）
grep -r pattern . | wc -l
```

见
[find](0043_Tools_File_find.md)、[grep](0025_Tools_Text_grep.md)、[sort](0031_Tools_Text_sort.md)。

## 常见问题

1.  **`uniq` 没去重**：忘记先 `sort`。
2.  **`sort | uniq -c` 输出的计数前有空格**：`sed 's/^ *//'` 清理，或用 `awk '{print
    $2, $1}'` 重排。
3.  **`wc -c` 与 `wc -m` 不同**：中文 UTF-8 一个字符占 3 字节。
4.  **统计最后一行没有换行符**：`wc -l` 统计的是换行符个数，少数情况下会少算 1。
5.  **locale 影响排序**：对结果敏感时设置 `LC_ALL=C`。

## 相关文章

  - [文本工具总览](0078_Tools_Text.md)
  - [cut paste join](0228_Tools_Text_Columns.md)
  - [管道](0185_Tools_Shell_Pipe.md)
