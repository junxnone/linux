-----

| Title     | Tools Shell Script Template                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:42Z`                               |
| Updated @ | `2026-12-06T02:55:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/517) |

-----

# 脚本最佳实践与模板

写出可维护的 Shell
脚本，靠的是一套固定的约定：严格模式、变量引用、函数化、日志、参数解析、清理。下面是一份可以直接复制的模板和对应的检查清单。基础见
[脚本基础与 shebang](0214_Tools_Shell_Script_Basic.md)。

## 模板

``` bash
#!/usr/bin/env bash
#
# deploy.sh - 简述脚本作用
# Usage: deploy.sh [-v] [-e env] target
set -Eeuo pipefail
IFS=$'\n\t'

readonly SCRIPT_NAME=${0##*/}
readonly SCRIPT_DIR=$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)

log()  { printf '%s [%s] %s\n' "$(date +%F\ %T)" "$1" "${*:2}" >&2; }
info() { log INFO "$@"; }
die()  { log ERROR "$@"; exit 1; }

usage() {
  cat <<EOF
Usage: $SCRIPT_NAME [-v] [-e env] target
  -e env   环境 (default: dev)
  -v       详细输出
EOF
}

cleanup() { [[ -n ${tmp:-} ]] && rm -rf "$tmp"; }
trap cleanup EXIT
trap 'die "failed at line $LINENO: $BASH_COMMAND"' ERR

env=dev; verbose=0
while getopts ':e:vh' opt; do
  case $opt in
    e) env=$OPTARG ;;
    v) verbose=1 ;;
    h) usage; exit 0 ;;
    *) usage; exit 2 ;;
  esac
done
shift $((OPTIND - 1))
[[ $# -eq 1 ]] || { usage; exit 2; }
target=$1

main() {
  tmp=$(mktemp -d)
  info "deploying $target to $env"
  # ...
}
main "$@"
```

## 检查清单

| 类别   | 规则                                                                     |
| ---- | ---------------------------------------------------------------------- |
| 严格模式 | `set -euo pipefail`，见 [错误处理](0219_Tools_Shell_Script_ErrorHandling.md) |
| 引用   | 变量一律加双引号 `"$var"`，数组用 `"${arr[@]}"`                                    |
| 条件   | 用 `[[ ]]`，数值比较用 `(( ))`                                                |
| 变量   | 函数内用 `local`，常量用 `readonly`，名字有意义                                      |
| 路径   | 不要假设当前目录，用 `SCRIPT_DIR`                                                |
| 临时文件 | `mktemp` + `trap EXIT` 清理                                              |
| 命令检查 | `command -v jq >/dev/null \|\| die "jq required"`                      |
| 输出   | 日志写 stderr，结果写 stdout，便于管道                                             |
| 退出码  | 0 成功，1 一般错误，2 用法错误                                                     |
| 危险操作 | `rm -rf "${dir:?}/"` 防止变量为空删根                                          |
| 可移植  | 需要 bash 特性就写 `#!/usr/bin/env bash`                                     |
| 静态检查 | 用 [ShellCheck](0221_Tools_Shell_Script_ShellCheck.md) 与 `shfmt`        |

## 结构

``` mermaid
flowchart TD
    A["shebang 与注释"] --> B["set 严格模式"]
    B --> C["常量 函数 trap"]
    C --> D["解析参数 getopts"]
    D --> E["校验输入与依赖"]
    E --> F["main 主流程"]
    F --> G["trap EXIT 清理"]
```

图中：自上而下的固定结构让脚本一眼能看懂；业务逻辑集中在 `main`，便于测试和复用。

## 何时不要用 Shell

脚本超过约 200 行、需要复杂数据结构、JSON 处理或并发时，换用 Python 等更合适的语言。调试见
[脚本调试](0220_Tools_Shell_Script_Debug.md)。

## Reference

  - [Google Shell Style
    Guide](https://google.github.io/styleguide/shellguide.html)
  - [Bash Pitfalls](https://mywiki.wooledge.org/BashPitfalls)
