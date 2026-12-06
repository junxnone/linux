-----

| Title     | Tools Text column                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:59:55Z`                               |
| Updated @ | `2026-12-06T02:59:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/527) |

-----

# column 与 printf

`column` 把文本对齐成整齐的表格，`printf` 按格式输出文本。二者常配合管道让命令输出更易读。

## column

``` bash
mount | column -t                        # 按空白自动对齐成列
column -t -s, data.csv                   # 指定分隔符 ,
column -t -s: -N USER,X,UID /etc/passwd | head -3   # -N 指定列名（util-linux 2.35+）
column -J -s, -N a,b data.csv            # 输出 JSON
ls /usr/bin | column -c 100              # 多列排布，宽度 100
```

| 选项          | 含义         |
| ----------- | ---------- |
| `-t`        | 表格模式       |
| `-s SEP`    | 输入分隔符      |
| `-o SEP`    | 输出分隔符      |
| `-N` / `-R` | 列名 / 右对齐的列 |
| `-J`        | JSON 输出    |

## printf

``` bash
printf '%s\n' "hello"
printf '%-10s %5d %8.2f\n' name 42 3.14159     # 左对齐字符串，整数，两位小数
printf '%05d\n' 42                              # 00042
printf '%x %o %e\n' 255 8 12345.6789
printf '%s\n' a b c                             # 格式会被重复使用，逐行输出
printf '\033[1;31m%s\033[0m\n' 'red bold'       # ANSI 颜色
printf '%q\n' 'a b $c'                          # 转义为可再次输入的形式
printf -v var '%03d' 7                          # 结果存入变量，不打印
```

| 转换             | 含义            |
| -------------- | ------------- |
| `%s` `%d` `%f` | 字符串 / 整数 / 浮点 |
| `%x` `%o`      | 十六进制 / 八进制    |
| `%-10s`        | 宽度 10，左对齐     |
| `%.3s`         | 最多取 3 个字符     |
| `%%`           | 字面 `%`        |

## 为什么用 printf 而不是 echo

`echo` 在不同 Shell 对 `-n`、`\n` 的处理不一致；`printf` 行为稳定，脚本里更可靠。

## 组合：对齐报表

``` bash
ps -eo user,pid,%mem,comm --sort=-%mem | head -6 | column -t
df -h | awk 'NR>1{printf "%-20s %6s %6s\n",$1,$2,$5}'
```

`awk` 的 `printf` 见 [awk](0052_Tools_Text_awk.md)。

## Reference

  - `man column`、`man 1 printf`
