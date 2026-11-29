-----

| Title     | Tools Shell Script Getopts                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:38Z`                               |
| Updated @ | `2026-11-29T16:13:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/218) |

-----

# 参数与 getopts

好用的脚本要能处理命令行选项，如 `-v`、`-o file`、`--help`。简单脚本用位置参数即可，选项较多时使用 `getopts`
或手写解析。

## 位置参数回顾

``` bash
./a.sh one "two words" three
# $1=one  $2="two words"  $3=three  $#=3
```

| 变量                | 含义            |
| ----------------- | ------------- |
| `$0`              | 脚本名           |
| `$1`…`$9`，`${10}` | 第 N 个参数       |
| `$#`              | 参数个数          |
| `"$@"`            | 所有参数，各自独立（推荐） |
| `"$*"`            | 所有参数合并为一个字符串  |

``` bash
shift            # 去掉 $1，后面的参数依次前移
shift 2          # 去掉前两个
```

## getopts：解析短选项

`getopts` 是 Shell 内建命令，用法：`getopts OPTSTRING VAR`。

``` bash
#!/usr/bin/env bash
verbose=0; output=""

usage() { echo "Usage: $0 [-v] [-o file] [-h] input..." >&2; exit 2; }

while getopts ":vo:h" opt; do
    case $opt in
        v) verbose=1 ;;
        o) output=$OPTARG ;;
        h) usage ;;
        :) echo "option -$OPTARG requires an argument" >&2; exit 2 ;;
        \?) echo "unknown option: -$OPTARG" >&2; usage ;;
    esac
done
shift $((OPTIND - 1))          # 丢掉已处理的选项，剩下的是普通参数

echo "verbose=$verbose output=$output"
echo "inputs: $*"
```

其中：

  - `":vo:h"`：选项字符串。开头的 `:` 表示静默模式（自己处理错误）；字母后面带 `:` 表示该选项需要一个参数（如
    `o:`）。
  - `opt`：当前解析到的选项字符。
  - `OPTARG`：带参数选项的参数值，或出错选项的名字。
  - `OPTIND`：下一个待处理参数的下标，`shift $((OPTIND-1))` 之后 `$@` 只剩非选项参数。

调用示例：

``` bash
./a.sh -v -o out.txt file1 file2
./a.sh -vo out.txt file1        # 选项可合并
```

## 解析流程

``` mermaid
flowchart TD
    A[读取下一个参数] --> B{以 - 开头}
    B -->|否| E[停止，剩余为普通参数]
    B -->|是| C{在 OPTSTRING 中}
    C -->|否| D[opt 设为 ?]
    C -->|是| F{需要参数}
    F -->|是| G[OPTARG 设为参数值]
    F -->|否| H[opt 设为该字符]
    G --> A
    H --> A
    D --> A
```

图中：

  - `getopts` 每次循环处理一个选项字符，遇到第一个非选项参数就结束，循环自然退出。
  - 缺少参数或遇到未知选项时，按静默模式设置 `opt` 为 `:` 或 `?`，由脚本自行报错。
  - 关键结论：getopts **只支持短选项**，且选项必须出现在普通参数之前。

## 支持长选项：手写 case 循环

``` bash
while [[ $# -gt 0 ]]; do
    case $1 in
        -v|--verbose) verbose=1; shift ;;
        -o|--output)  output=$2; shift 2 ;;
        --output=*)   output=${1#*=}; shift ;;
        -h|--help)    usage ;;
        --)           shift; break ;;
        -*)           echo "unknown option: $1" >&2; exit 2 ;;
        *)            break ;;
    esac
done
echo "remaining: $*"
```

  - `--` 约定：其后的参数全部视为普通参数，常用于处理以 `-` 开头的文件名。
  - 也可以使用外部命令 `getopt`（GNU 版支持长选项），但行为在不同系统上不一致，可移植性较差。

## 参数校验

``` bash
[[ $# -ge 1 ]]       || usage
[[ -f $1 ]]          || { echo "not a file: $1" >&2; exit 1; }
[[ $n =~ ^[0-9]+$ ]] || { echo "n must be integer" >&2; exit 1; }
: "${API_KEY:?API_KEY must be set}"      # 必须有环境变量
```

条件判断见 [条件判断](0215_Tools_Shell_Script_Condition.md)。

## 惯例

  - `-h` / `--help` 打印用法到 stdout，退出码 0；用法错误则输出到 stderr，退出码 2。
  - 错误信息写 stderr，见 [重定向](0183_Tools_Shell_Redirect.md)。
  - 选项含义尽量与常见工具一致（`-v` 详细、`-q` 安静、`-n` 干跑、`-f` 强制）。

## 常见问题

1.  **`getopts` 在函数里只能用一次**：在函数中使用前需 `local OPTIND=1` 重置。
2.  **选项在参数之后被忽略**：`./a.sh file -v` 中 `-v` 不会被识别；这是 getopts 的特性。
3.  **`$@` 不加引号**：带空格的参数被拆开。
4.  **忘记 `shift $((OPTIND-1))`**：剩余参数中仍包含选项。

## 相关文章

  - [脚本基础](0214_Tools_Shell_Script_Basic.md)
  - [函数](0217_Tools_Shell_Script_Function.md)
  - [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)
