-----

| Title     | Tools Shell Script ErrorHandling                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:43Z`                               |
| Updated @ | `2026-11-29T16:13:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/219) |

-----

# 错误处理

Shell 默认"出错继续执行"：中间某条命令失败，脚本照样往下走，可能造成严重后果（例如 `cd` 失败后 `rm -rf *`
删除了错误目录）。通过严格模式和 `trap` 可以让脚本更可靠。

## 严格模式

``` bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'
```

| 选项            | 作用                           |
| ------------- | ---------------------------- |
| `-e`（errexit） | 命令返回非 0 时立即退出脚本              |
| `-u`（nounset） | 使用未定义的变量时报错退出，抓住拼写错误         |
| `-o pipefail` | 管道中任一命令失败，整个管道视为失败（默认只看最后一个） |
| `IFS=$'\n\t'` | 分词只按换行和 Tab，避免空格拆分文件名        |

## set -e 的例外

`set -e` 不是万能的。下列情况**不会**触发退出：

  - 命令位于 `if`、`while`、`until` 的条件中。
  - 命令后接 `&&` 或 `||`（除最后一个命令外）。
  - 命令前有 `!`。
  - 在子 Shell、命令替换内的失败，如 `x=$(false)` 会触发，但 `echo "$(false)"` 不触发，`local
    x=$(false)` 也不触发。

<!-- end list -->

``` bash
set -e
false || true          # 允许失败：不会退出
cmd || { echo "cmd failed" >&2; exit 1; }   # 失败时给出明确的信息
if ! cmd; then ...; fi
```

## 管道与 pipefail

``` bash
set -o pipefail
grep foo file | sort | head -1      # 任一步失败，整条管道返回非 0
echo "${PIPESTATUS[@]}"              # 逐项查看各命令的退出码
```

见 [管道](0185_Tools_Shell_Pipe.md)。

## trap：捕获信号和退出

`trap` 在特定事件发生时执行指定命令，最常见的用途是**清理临时文件**。

``` bash
tmpdir=$(mktemp -d)
cleanup() {
    rm -rf -- "$tmpdir"
}
trap cleanup EXIT                    # 脚本无论如何退出都执行
trap 'echo "interrupted" >&2; exit 130' INT TERM
trap 'echo "error at line $LINENO" >&2' ERR
```

| 事件             | 触发时机                     |
| -------------- | ------------------------ |
| `EXIT`         | 脚本退出时（正常或出错）             |
| `ERR`          | 命令失败时（受 `set -e` 同类规则约束） |
| `INT` / `TERM` | 收到 Ctrl+C / `kill`       |
| `DEBUG`        | 每条命令执行前，用于调试             |

信号概念见 [信号详解](0249_Tools_Process_Signal.md)。

## 执行与清理流程

``` mermaid
flowchart TD
    A[脚本开始 set -euo pipefail] --> B[trap cleanup EXIT]
    B --> C[创建临时资源 mktemp]
    C --> D[执行业务命令]
    D -->|某命令失败| E[errexit 触发退出]
    D -->|收到 INT 或 TERM| F[trap 处理后退出]
    D -->|全部成功| G[正常结束]
    E --> H[EXIT trap：cleanup]
    F --> H
    G --> H
    H --> I[脚本结束]
```

图中：

  - 无论失败、被信号中断还是正常结束，最后都会经过 EXIT trap，保证临时目录被清理。
  - 关键结论：**先设置 trap，再创建资源**，避免创建之后、设置之前出现遗漏。

## 显式检查与报错

``` bash
die() { echo "ERROR: $*" >&2; exit 1; }

cd "$dir" || die "cannot cd to $dir"
command -v jq >/dev/null || die "jq is required"
[[ -r $cfg ]] || die "config not readable: $cfg"

# 重试
retry() {
    local n=$1; shift
    for ((i = 1; i <= n; i++)); do "$@" && return 0; sleep $((i * 2)); done
    return 1
}
retry 3 curl -fsS https://example.com
```

  - 错误信息写到 stderr；退出码约定：1 通用错误，2 用法错误，126/127 命令不可执行/不存在，128+N 被信号 N 终止。
  - 用 `${var:?message}` 强制检查必要变量，见
    [命令替换与变量](0211_Tools_Shell_Variable.md)。

## 安全的 rm 习惯

``` bash
rm -rf -- "${dir:?}"/*       # dir 为空时直接报错，而不是变成 rm -rf /*
cd "$dir" || exit 1          # 先确认 cd 成功再删除
```

## 常见问题

1.  **`set -e` 下 `grep` 没匹配导致脚本退出**：grep 无匹配返回 1，用 `grep ... || true`
    或放在 if 中。
2.  **`set -u` 下读取未设置的数组或参数报错**：用 `${1:-}` 提供默认值。
3.  **`trap ... EXIT` 被覆盖**：同一信号只有一个 trap，后设置的会覆盖先设置的，需要合并到同一函数中。
4.  **子 Shell 里 exit 只退出子 Shell**：`( ... )` 和管道中的 `exit` 不会终止主脚本。
5.  **依赖 `set -e` 做全部错误处理**：规则复杂，关键步骤仍应显式检查。

## 相关文章

  - [脚本基础](0214_Tools_Shell_Script_Basic.md)
  - [条件判断](0215_Tools_Shell_Script_Condition.md)
  - [脚本调试](0220_Tools_Shell_Script_Debug.md)
  - [ShellCheck](0221_Tools_Shell_Script_ShellCheck.md)
