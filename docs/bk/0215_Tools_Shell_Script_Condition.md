-----

| Title     | Tools Shell Script Condition                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:13Z`                               |
| Updated @ | `2026-11-29T16:13:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/215) |

-----

# 条件判断

脚本通过条件判断决定走哪个分支。Shell 里"条件"的真假由**命令的退出码**决定：0 为真，非 0 为假。

## if 语句

``` bash
if [[ -f /etc/os-release ]]; then
    echo "found"
elif [[ -d /etc ]]; then
    echo "only dir"
else
    echo "none"
fi
```

`if` 后面可以接**任意命令**，不止 `[ ]`：

``` bash
if grep -q "root" /etc/passwd; then echo "has root"; fi
if ! command -v git >/dev/null; then echo "git not installed"; fi
cmd1 && cmd2        # cmd1 成功才执行 cmd2
cmd1 || cmd2        # cmd1 失败才执行 cmd2
```

## test、\[ \] 与 \[\[ \]\]

| 形式                       | 来源            | 特点                                     |
| ------------------------ | ------------- | -------------------------------------- |
| `test expr` / `[ expr ]` | POSIX，外部或内建命令 | 可移植，但变量必须加引号，`<` `>` 需转义               |
| `[[ expr ]]`             | bash/zsh 关键字  | 不会分词和通配符展开，支持 `&&` `\|\|`、正则 `=~`、模式匹配 |

在 bash 脚本中推荐 `[[ ]]`；需要 POSIX sh 兼容时用 `[ ]`。`[ ]` 里的方括号两侧**必须有空格**。

## 文件测试

| 表达式              | 为真的条件         |
| ---------------- | ------------- |
| `-e f`           | 存在            |
| `-f f`           | 是普通文件         |
| `-d f`           | 是目录           |
| `-L f`           | 是符号链接         |
| `-r` `-w` `-x f` | 可读 / 可写 / 可执行 |
| `-s f`           | 存在且大小大于 0     |
| `f1 -nt f2`      | f1 比 f2 新     |
| `f1 -ot f2`      | f1 比 f2 旧     |

## 字符串测试

| 表达式                    | 含义               |
| ---------------------- | ---------------- |
| `-z "$s"`              | 长度为 0            |
| `-n "$s"`              | 长度非 0            |
| `"$a" == "$b"`         | 相等（`[ ]` 中用 `=`） |
| `"$a" != "$b"`         | 不等               |
| `[[ $s == pre* ]]`     | 模式匹配（右侧不加引号）     |
| `[[ $s =~ ^[0-9]+$ ]]` | 正则匹配             |

## 数值比较

| 在 `[ ]` / `[[ ]]` 中 | 在 `(( ))` 中 | 含义        |
| ------------------- | ----------- | --------- |
| `-eq`               | `==`        | 等于        |
| `-ne`               | `!=`        | 不等于       |
| `-lt` / `-le`       | `<` / `<=`  | 小于 / 小于等于 |
| `-gt` / `-ge`       | `>` / `>=`  | 大于 / 大于等于 |

``` bash
n=5
if [[ $n -gt 3 ]]; then echo big; fi
if (( n > 3 && n < 10 )); then echo mid; fi   # 算术判断更直观
```

注意：`[[ 10 < 9 ]]` 是**字符串**比较，数字比较请用 `-lt` 或 `(( ))`。

## 逻辑组合

``` bash
[[ -f a && -r a ]]          # 与
[[ -d a || -d b ]]          # 或
[[ ! -e a ]]                # 非
if [ -f a ] && [ -r a ]; then ...    # POSIX 写法：多个 [ ] 用 && 连接
```

## case 语句

多分支匹配时比 if/elif 更清晰：

``` bash
case "$1" in
    start)        echo "starting" ;;
    stop|halt)    echo "stopping" ;;
    -h|--help)    usage ;;
    [0-9]*)       echo "starts with digit" ;;
    *)            echo "unknown: $1" >&2; exit 1 ;;
esac
```

每个分支以 `;;` 结束，模式用 glob 规则，见 [通配符与引号](0210_Tools_Shell_Glob.md)。

## 判断流程示意

``` mermaid
flowchart TD
    A[执行条件命令] --> B{退出码 == 0}
    B -->|是 真| C[then 分支]
    B -->|否 假| D{还有 elif}
    D -->|是| A
    D -->|否| E[else 分支]
    C --> F[fi]
    E --> F
```

图中：

  - 判定对象是**退出码**，而不是 true/false 值；`[ ]` 只是一个根据测试结果返回 0 或 1 的命令。
  - 任何命令都能当条件，如 `if grep -q ...`，`-q` 让 grep 只返回退出码而不输出。

## 常见坑

1.  **变量没加引号**：`[ $a = x ]` 在 `a` 为空时变成 `[ = x ]` 报错；用 `[[ ]]` 或加引号。
2.  **`=` 周围缺少空格**：`[[ $a=b ]]` 恒为真（只有一个字符串）。
3.  **`==` 在 `[ ]` 中**：POSIX 只有 `=`，dash 不认 `==`。
4.  **`-eq` 用于字符串**：会报 `integer expression expected`。
5.  **在 `set -e` 下判断命令失败**：if 条件中的命令失败不会触发退出，见
    [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)。

## 相关文章

  - [脚本基础](0214_Tools_Shell_Script_Basic.md)
  - [循环](0216_Tools_Shell_Script_Loop.md)
  - [正则表达式](0227_Tools_Text_Regex.md)
