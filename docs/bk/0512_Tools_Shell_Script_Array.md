-----

| Title     | Tools Shell Script Array                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:55:06Z`                               |
| Updated @ | `2026-12-06T02:55:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/512) |

-----

# 数组与关联数组

bash 支持**索引数组**（下标为整数）和**关联数组**（下标为字符串，bash
4+）。用数组可以安全地保存含空格的参数列表，比拼接字符串可靠得多。函数与参数见
[函数](0217_Tools_Shell_Script_Function.md)。

## 索引数组

``` bash
arr=(apple "red banana" cherry)
arr+=(date)                    # 追加
echo "${arr[1]}"               # red banana
echo "${arr[@]}"               # 所有元素（每个元素独立成词）
echo "${#arr[@]}"              # 元素个数 4
echo "${!arr[@]}"              # 所有下标
echo "${arr[@]:1:2}"           # 切片：从下标1取2个
unset 'arr[0]'                 # 删除元素（下标不会重排）
for x in "${arr[@]}"; do echo "$x"; done
```

**务必加双引号** `"${arr[@]}"`，否则含空格元素会被拆开。

## 关联数组

``` bash
declare -A age
age[alice]=30
age[bob]=25
echo "${age[alice]}"
for k in "${!age[@]}"; do echo "$k=${age[$k]}"; done
[[ -v age[carol] ]] || echo "carol 不存在"
```

必须先 `declare -A`，否则下标会被当作算术表达式。

## 常见用法

| 场景       | 写法                                                                 |
| -------- | ------------------------------------------------------------------ |
| 命令输出读入数组 | `mapfile -t lines < file` 或 `readarray -t lines < <(cmd)`          |
| 字符串分割    | `IFS=, read -ra parts <<< "a,b,c"`                                 |
| 构造命令参数   | `cmd=(rsync -av --delete); cmd+=("$src" "$dst"); "${cmd[@]}"`      |
| 统计词频     | `declare -A c; for w in $(cat f); do ((c[$w]++)); done`            |
| 去重       | `declare -A seen; [[ ${seen[$x]} ]] \|\| { seen[$x]=1; echo $x; }` |

## 类型对比

``` mermaid
flowchart LR
    A["标量变量 str"] --> B["索引数组 declare -a"]
    B --> C["关联数组 declare -A"]
    C --> D["键值映射 ：统计 去重 配置表"]
```

图中：从左到右表达能力递增；需要"按名字取值"时用关联数组，需要保持顺序时用索引数组（关联数组遍历顺序不保证）。

## 注意

  - 数组不能导出给子进程（`export` 对数组无效）。
  - POSIX `sh` 不支持数组，脚本头要用 `#!/bin/bash`；ShellCheck 会帮助发现，见
    [ShellCheck](0221_Tools_Shell_Script_ShellCheck.md)。
  - `${arr[*]}` 与 `${arr[@]}` 在引号内的行为不同：前者合并为一个词。

## Reference

  - [Bash
    Arrays](https://www.gnu.org/software/bash/manual/html_node/Arrays.html)
