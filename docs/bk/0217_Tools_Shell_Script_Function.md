-----

| Title     | Tools Shell Script Function                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:33Z`                               |
| Updated @ | `2026-11-29T16:13:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/217) |

-----

# 函数

函数把一段可重用的命令封装起来，在脚本中复用，让代码更清晰。交互式使用时的简单封装见
[别名与函数](0212_Tools_Shell_Alias.md)，本文偏重脚本中的写法。

## 定义与调用

``` bash
greet() {
    local name=${1:-world}
    echo "Hello, $name"
}

greet              # Hello, world
greet Alice        # Hello, Alice
```

两种等价写法：`name() { ...; }` 和 `function name { ...; }`；前者符合
POSIX，更可移植。**函数必须先定义后调用**。

## 参数

函数内部使用位置参数，与脚本的参数相互独立：

| 变量          | 在函数中的含义    |
| ----------- | ---------- |
| `$1` … `$9` | 函数的参数      |
| `$#`        | 函数参数个数     |
| `"$@"`      | 全部参数（保持独立） |
| `$0`        | 仍是脚本名      |

``` bash
sum() {
    local total=0 n
    for n in "$@"; do total=$((total + n)); done
    echo "$total"
}
result=$(sum 1 2 3)       # 6
```

## 返回值

函数有两种"结果"，不要混用：

| 方式                    | 机制           | 用途       |
| --------------------- | ------------ | -------- |
| 退出码 `return N`（0–255） | `$?`         | 表示成功或失败  |
| 标准输出 `echo`           | `$(func)` 捕获 | 返回字符串或数值 |

``` bash
is_number() { [[ $1 =~ ^[0-9]+$ ]]; }       # 返回码即最后一条命令的结果
if is_number "$x"; then echo "number"; fi

get_ip() { ip -4 -o addr show "$1" | awk '{print $4}'; }
ip=$(get_ip eth0)
```

`ip` 命令见 [ip](0190_Tools_Networks_ip.md)，`awk` 见
[awk](0052_Tools_Text_awk.md)。

## 局部变量

函数内的变量默认是**全局**的。用 `local` 限制作用域：

``` bash
counter=0
inc() { local counter=10; counter=$((counter + 1)); }
inc; echo "$counter"        # 仍为 0
```

注意：`local x=$(cmd)` 会掩盖 cmd 的退出码，应分开写：

``` bash
local x
x=$(cmd) || return 1
```

## 调用栈示意

``` mermaid
flowchart TD
    M["main"] --> F1["parse_args（修改全局 ARGS）"]
    M --> F2["process_file local f"]
    F2 --> F3["log local msg"]
    F3 --> F2
    F2 --> M
```

图中：

  - 函数可以相互调用，调用结束后回到调用点，`local` 变量随之销毁。
  - `parse_args` 修改的是全局变量，调用后其他函数仍能看到；`process_file` 中的 `f`
    仅在该函数及其被调函数中可见（bash 是动态作用域）。
  - 关键结论：减少全局变量，把输入通过参数传入，把输出通过 stdout 或明确的全局变量返回。

## 常见模式

``` bash
log()  { printf '[%s] %s\n' "$(date +%T)" "$*" >&2; }
die()  { log "ERROR: $*"; exit 1; }
need() { command -v "$1" >/dev/null || die "missing command: $1"; }

main() {
    need curl
    log "start"
    ...
}
main "$@"
```

  - 日志函数写到 stderr，避免污染 stdout 的数据，见 [重定向](0183_Tools_Shell_Redirect.md)。
  - 用 `main "$@"` 作为入口，便于组织代码。

## 函数库

可以把通用函数放进 `lib.sh`，在脚本里加载：

``` bash
source "$(dirname "$0")/lib.sh"      # 或 . lib.sh
```

## 常见问题

1.  **在管道的子 Shell 中调用函数修改变量**：改动丢失，见 [管道](0185_Tools_Shell_Pipe.md)。
2.  **函数名与命令冲突**：函数会覆盖同名命令，需要原命令时用 `command name`。
3.  **return 值超过 255**：会被截断；大数值用 echo 输出。
4.  **忘记引号**：`func $arg` 会在传参时分词，写成 `func "$arg"`。
5.  **`export -f`**：想让子 Shell（如 `xargs bash -c`）使用函数，需要 `export -f
    func`。

## 相关文章

  - [脚本基础](0214_Tools_Shell_Script_Basic.md)
  - [条件判断](0215_Tools_Shell_Script_Condition.md)
  - [参数与 getopts](0218_Tools_Shell_Script_Getopts.md)
  - [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)
