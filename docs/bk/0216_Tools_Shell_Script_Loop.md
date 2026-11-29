-----

| Title     | Tools Shell Script Loop                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:18Z`                               |
| Updated @ | `2026-11-29T16:13:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/216) |

-----

# 循环

Shell 提供 `for`、`while`、`until` 三种循环，以及 `break`、`continue` 控制流程。

## for：遍历列表

``` bash
for name in alice bob carol; do
    echo "hello $name"
done

for f in *.log; do                    # 遍历文件（glob）
    [[ -e $f ]] || continue           # 无匹配时 glob 保持原样，需要判断
    gzip -- "$f"
done

for i in {1..5}; do echo "$i"; done   # 花括号序列
for i in $(seq 1 2 10); do echo "$i"; done   # 步长

for arg in "$@"; do echo "$arg"; done # 遍历所有脚本参数
```

C 风格：

``` bash
for (( i = 0; i < 5; i++ )); do
    echo "$i"
done
```

## while：条件为真时重复

``` bash
n=0
while (( n < 3 )); do
    echo "n=$n"
    n=$((n + 1))
done

while true; do                         # 无限循环
    check_service || break
    sleep 5
done
```

## until：条件为假时重复

``` bash
until ping -c1 -W1 example.com >/dev/null 2>&1; do
    echo "waiting for network..."
    sleep 2
done
```

`until` 与 `while` 的区别只是判断条件取反。

## 逐行读取文件

``` bash
while IFS= read -r line; do
    echo "line: $line"
done < input.txt

# 读取命令输出：用进程替换避免子 Shell 丢失变量
count=0
while IFS= read -r line; do
    count=$((count + 1))
done < <(grep ERROR app.log)
echo "$count"
```

其中：

  - `IFS=`：不去除行首尾空白。
  - `-r`：不处理反斜杠转义。
  - `< input.txt`：重定向见 [重定向](0183_Tools_Shell_Redirect.md)。
  - `< <(cmd)`：进程替换，让循环在当前 Shell 中执行。若写成 `cmd | while read ...`，循环在管道的子
    Shell 内，循环结束后变量修改会丢失，见 [管道](0185_Tools_Shell_Pipe.md)。

按字段拆分：

``` bash
while IFS=: read -r user _ uid _; do
    echo "$user -> $uid"
done < /etc/passwd
```

## break 与 continue

``` bash
for i in {1..10}; do
    (( i % 2 == 0 )) && continue       # 跳过偶数
    (( i > 7 )) && break               # 超过 7 退出循环
    echo "$i"
done
break 2                                # 跳出两层循环
```

## 循环流程

``` mermaid
flowchart TD
    A[开始] --> B{while 条件 为真}
    B -->|否| E[结束循环]
    B -->|是| C[执行循环体]
    C -->|continue| B
    C -->|break| E
    C --> B
```

图中：

  - 每轮先判断条件；为真才进入循环体。
  - `continue` 跳回判断，`break` 直接离开。
  - `until` 的流程相同，只是条件取反；`for` 则是遍历到列表末尾自动结束。

## 常见写法

``` bash
# 重试 3 次
for i in 1 2 3; do
    curl -fsS https://example.com && break
    sleep $((i * 2))
done

# 并行执行再等待
for h in host1 host2 host3; do
    ssh "$h" uptime &
done
wait

# 批量重命名（更复杂的情形见 rename）
for f in *.jpeg; do mv -- "$f" "${f%.jpeg}.jpg"; done
```

批量重命名可参考 [rename](0050_Tools_File_rename.md)；批量处理文件还可使用
[find](0043_Tools_File_find.md) 与 [xargs](0022_Tools_xargs.md)。

## 常见坑

1.  **`for f in $(ls)`**：文件名含空格会被拆开，应使用 `for f in *`。
2.  **管道中的 while 变量丢失**：用 `< <(...)` 或 `shopt -s lastpipe`。
3.  **循环里的 ssh 吃掉 stdin**：`while read` 循环里调用 `ssh` 会读走剩余输入，加 `ssh -n`，或用
    `< /dev/null`。
4.  **`seq` 与 `{1..$n}`**：花括号序列不能使用变量，变量用 `seq` 或 C 风格 for。
5.  **无限循环忘记 sleep**：占满 CPU。

## 相关文章

  - [条件判断](0215_Tools_Shell_Script_Condition.md)
  - [函数](0217_Tools_Shell_Script_Function.md)
  - [脚本基础](0214_Tools_Shell_Script_Basic.md)
