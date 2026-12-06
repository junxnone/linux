-----

| Title     | Tools Misc seq                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:05:20Z`                               |
| Updated @ | `2026-12-06T03:05:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/555) |

-----

# seq 与 yes

`seq` 生成数字序列，`yes` 无限重复输出一个字符串。它们是脚本里造数据、做循环、压测、自动确认的小工具。

## seq

``` bash
seq 5                    # 1 2 3 4 5
seq 2 5                  # 2 3 4 5
seq 1 2 10               # 1 3 5 7 9，步长 2
seq 10 -3 0              # 10 7 4 1
seq -s, 1 5              # 1,2,3,4,5，-s 分隔符
seq -w 1 10              # 01 02 ... 10，等宽补零
seq -f 'file%03g.txt' 1 3     # file001.txt 等，格式化
seq 0 0.25 1             # 0.00 0.25 0.50 ...，支持小数
```

| 选项       | 含义          |
| -------- | ----------- |
| `-s STR` | 分隔符（默认换行）   |
| `-w`     | 等宽，左补零      |
| `-f FMT` | printf 风格格式 |

典型用法：

``` bash
for i in $(seq 1 10); do curl -s "https://example.com/p/$i" -o "p$i.html"; done
seq 1 100 | xargs -P 8 -I{} ./job {}                 # 并行，见 [xargs](0022_Tools_xargs.md)
seq 1 1000000 | awk '{s+=$1} END{print s}'            # 求和
printf 'user%s\n' $(seq -w 1 5) | xargs -n1 sudo useradd
```

bash 自带的 `{1..10}`、`{01..10}` 与 `for ((i=1;i<=10;i++))`
在循环中更快，但变量不能用在大括号展开里：

``` bash
n=5; seq 1 $n       # 可以
echo {1..$n}        # 不行，输出 {1..5}
```

## yes

``` bash
yes                         # 无限输出 y
yes no | head -3            # 输出 3 行 no
yes "" | cmd                # 一直回车
yes | sudo apt remove foo   # 自动回答 y（更好用 -y）
yes | head -1000000 > big.txt     # 造数据
yes > /dev/null             # 让一个 CPU 核满载（测试用）
```

## 压测 CPU

``` bash
for i in $(seq $(nproc)); do yes > /dev/null & done     # 占满所有核
sleep 30; kill $(jobs -p)
```

更专业的压力工具见 [stress-ng](0334_Tools_Benchmark_stressng.md)。

## yes 的工作方式

``` mermaid
flowchart LR
    A["yes 字符串"] --> B["反复写入 stdout 大缓冲区"]
    B --> C["管道"]
    C --> D["下游读取 并 在 SIGPIPE 时退出"]
```

图中：下游命令（如 `head`）结束后，管道关闭，`yes` 收到 SIGPIPE 退出；这也是它能无限输出却不会卡住的原因。

## 注意

  - `yes | cmd` 自动确认有风险（可能确认了不该确认的操作），先理解提示内容。
  - 许多命令有 `-y`、`--force`、`--assume-yes` 选项，优先使用。

## Reference

  - `man seq`、`man yes`
