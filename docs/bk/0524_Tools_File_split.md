-----

| Title     | Tools File split                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:33Z`                               |
| Updated @ | `2026-12-06T02:56:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/524) |

-----

# split 与 csplit

`split` 按**大小或行数**把大文件切成多个小文件，`csplit`
按**内容模式**（如行号、正则）切分。常用于上传大文件、拆分日志、分批导入数据。合并回去用
`cat`。

## split

``` bash
split -b 100M big.iso part_            # 每份 100MB，生成 part_aa part_ab ...
split -l 10000 data.csv chunk_         # 每份 10000 行
split -n 4 big.log                     # 平均分成 4 份（按字节）
split -n l/4 big.log                   # 按行平均分成 4 份（不拆断行）
split -d -a 3 -l 1000 file part_       # 数字后缀 part_000 part_001
split --additional-suffix=.csv -l 1000 d.csv p_
```

| 选项             | 含义           |
| -------------- | ------------ |
| `-b SIZE`      | 每份大小（K M G）  |
| `-l N`         | 每份行数         |
| `-n N`         | 份数；`l/N` 按行  |
| `-d` / `-a N`  | 数字后缀 / 后缀长度  |
| `--filter=CMD` | 对每份用命令处理，如压缩 |

``` bash
split -b 1G --filter='gzip > $FILE.gz' big.dump dump_    # 切分并压缩
```

## 合并

``` bash
cat part_* > big.iso
sha256sum big.iso                      # 与原文件校验
# 压缩流水：
tar czf - dir | split -b 1G - dir.tgz.part_
cat dir.tgz.part_* | tar xzf -
```

## csplit

``` bash
csplit file.txt 100                    # 在第 100 行前切分，生成 xx00 xx01
csplit file.txt '/^Chapter/' '{*}'     # 每遇到以 Chapter 开头的行就切一份
csplit -f ch_ -b '%02d.txt' book.txt '/^## /' '{*}'
csplit -k log '/ERROR/' '{3}'          # 只切前 3 处，-k 出错时保留已生成的文件
```

| 参数            | 含义            |
| ------------- | ------------- |
| `N`           | 在第 N 行切       |
| `/regex/`     | 在匹配行**之前**切   |
| `%regex%`     | 跳过到匹配位置，不输出   |
| `{N}` / `{*}` | 重复 N 次 / 直到结束 |
| `-f` `-b`     | 前缀 / 后缀格式     |

## 选择

``` mermaid
flowchart TD
    A["要切分文件"] --> B{"按什么切"}
    B -->|大小 行数 份数| C["split"]
    B -->|内容标记 章节 日志段| D["csplit"]
    B -->|复杂规则| E["awk 写脚本 见 awk"]
```

图中：按固定粒度用 `split`；按文本结构用 `csplit`；规则更复杂就用 [awk](0052_Tools_Text_awk.md)。

## 注意

  - 切分后务必保留校验和，合并后校验。
  - 文本切分用 `-l` 或 `-n l/N`，避免把一行从中间截断。
  - 并行处理切分后的文件见 [并行执行 parallel](0518_Tools_Shell_Script_Parallel.md)。

## Reference

  - `man split`、`man csplit`
