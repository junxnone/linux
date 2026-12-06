-----

| Title     | Tools Text csvkit                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:00:17Z`                               |
| Updated @ | `2026-12-06T03:00:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/530) |

-----

# csvkit

csvkit 是一组处理 CSV 的命令行工具，把 CSV 当作表格而不是文本：能正确处理引号、逗号、换行，并能做类似 SQL 的查询。用
`awk -F,` 处理含引号逗号的 CSV 很容易出错，这时就该用 csvkit。

## 安装

``` bash
pip install csvkit       # 或 sudo apt install csvkit
```

## 常用命令

| 命令         | 作用               |
| ---------- | ---------------- |
| `csvlook`  | 在终端漂亮地显示         |
| `csvcut`   | 选列               |
| `csvgrep`  | 按列过滤行            |
| `csvsort`  | 排序               |
| `csvstat`  | 统计               |
| `csvsql`   | 对 CSV 执行 SQL     |
| `csvjoin`  | 按列连接             |
| `csvstack` | 纵向合并             |
| `csvjson`  | 转 JSON           |
| `in2csv`   | Excel/JSON 转 CSV |
| `sql2csv`  | 数据库查询结果导出 CSV    |

## 示例

``` bash
csvlook data.csv | head
csvcut -n data.csv                         # 列出列名和序号
csvcut -c name,age data.csv                # 选列
csvgrep -c city -m Beijing data.csv        # 过滤
csvgrep -c age -r '^[3-4][0-9]$' data.csv  # 正则
csvsort -c age -r data.csv                 # 倒序
csvstat --mean --max -c salary data.csv
csvjoin -c id a.csv b.csv > ab.csv
csvstack a.csv b.csv > all.csv
in2csv report.xlsx > report.csv
csvjson --indent 2 data.csv
csvsql --query "select city, avg(age) from data group by city" data.csv | csvlook
```

## 管道组合

``` bash
curl -s https://example.com/data.csv \
  | csvgrep -c status -m active \
  | csvcut -c id,email \
  | csvsort -c id > active_users.csv
```

## 原理

``` mermaid
flowchart LR
    A["CSV 输入"] --> B["Python csv 模块解析 处理引号转义"]
    B --> C["类型推断 数字 日期 文本"]
    C --> D["命令处理 选列 过滤 查询"]
    D --> E["CSV 输出 可继续管道"]
```

图中：csvkit 先正确解析 CSV 再处理，输出仍是 CSV，所以所有命令可以串成管道；`csvsql` 内部借助 SQLite。

## 其它同类工具

  - **miller (`mlr`)**：同时支持 CSV/TSV/JSON，速度快。
  - **xsv**、**qsv**：Rust 实现，大文件极快。
  - **DuckDB**：`duckdb -c "select * from 'a.csv'"` 直接查询。

简单切列也可以用 [cut paste join](0228_Tools_Text_Columns.md)；数据含引号时改用本文工具。

## Reference

  - [csvkit 文档](https://csvkit.readthedocs.io/)
