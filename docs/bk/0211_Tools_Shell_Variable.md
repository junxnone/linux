-----

| Title     | Tools Shell Variable                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:09:26Z`                               |
| Updated @ | `2026-11-29T16:09:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/211) |

-----

# 命令替换与变量

变量用来保存和复用值；命令替换把命令的输出当作值使用。两者结合是写脚本的基础。

## 变量

``` bash
name="Alice"           # 赋值：等号两边不能有空格
echo "$name"           # 使用：加 $，并建议加双引号
echo "${name}_01"      # 花括号界定变量名边界
readonly PI=3.14       # 只读
unset name             # 删除
```

要点：

  - 赋值 `a=1` 等号两侧**不能有空格**，否则会被当成命令 `a`。
  - 变量默认是字符串；需要计算时用算术展开 `$((...))`。
  - 作用域：Shell 变量仅当前 Shell 可见；`export` 后成为环境变量，见 [环境变量与
    PATH](0202_Tools_Shell_Env.md)。

## 特殊变量

| 变量                  | 含义                    |
| ------------------- | --------------------- |
| `$0`                | 脚本名                   |
| `$1` … `$9` `${10}` | 位置参数                  |
| `$#`                | 参数个数                  |
| `$@`                | 所有参数，每个独立（`"$@"` 最常用） |
| `$*`                | 所有参数合并为一个字符串（`"$*"`）  |
| `$?`                | 上一条命令的退出码，0 为成功       |
| `$$`                | 当前 Shell 的 PID        |
| `$!`                | 最近一个后台进程的 PID         |
| `$_`                | 上一条命令的最后一个参数          |

## 参数展开

| 形式                                   | 含义                        |
| ------------------------------------ | ------------------------- |
| `${var:-default}`                    | var 未设置或为空时用 default（不赋值） |
| `${var:=default}`                    | 同上，并把 default 赋给 var      |
| `${var:?msg}`                        | var 未设置或为空时报错退出           |
| `${var:+alt}`                        | var 非空时用 alt，否则为空         |
| `${#var}`                            | 字符串长度                     |
| `${var:2:3}`                         | 子串：从下标 2 取 3 个字符          |
| `${var#pattern}` / `${var##pattern}` | 去掉开头最短 / 最长匹配             |
| `${var%pattern}` / `${var%%pattern}` | 去掉结尾最短 / 最长匹配             |
| `${var/old/new}` / `${var//old/new}` | 替换第一个 / 所有                |
| `${var^^}` / `${var,,}`              | 转大写 / 小写（bash 4+）         |

``` bash
file="/home/alice/report.tar.gz"
echo "${file##*/}"      # report.tar.gz   （basename）
echo "${file%/*}"       # /home/alice     （dirname）
echo "${file%%.*}"      # /home/alice/report
echo "${file%.gz}"      # /home/alice/report.tar
echo "${HOME:?HOME is not set}"
```

## 命令替换

把命令的 **stdout** 捕获后替换到原位置。

``` bash
today=$(date +%F)                    # 推荐写法
count=$(ls | wc -l)
echo "Kernel: $(uname -r)"
old=`date`                           # 反引号，旧写法，不便嵌套
echo "$(basename "$(pwd)")"          # $() 可以嵌套
```

要点：

  - `$(...)` 会去掉输出末尾的所有换行。
  - 只捕获 stdout，stderr 仍显示在终端，见 [重定向](0183_Tools_Shell_Redirect.md)。
  - 命令的退出码可通过 `$?` 获取，但 `local x=$(cmd)` 会掩盖退出码，应分开写。
  - 子 Shell 中的变量修改不会影响父 Shell。

<!-- end list -->

``` mermaid
flowchart LR
    A["echo today is $(date +%F)"] --> B[Shell 先执行 date +%F]
    B --> C["捕获输出 2026-11-30"]
    C --> D["替换回命令行：echo today is 2026-11-30"]
    D --> E[再执行 echo]
```

图中：

  - 命令替换发生在**主命令执行之前**：Shell 先运行括号内的命令，用其输出替换整个 `$(...)`，再执行外层命令。
  - 关键结论：替换后的文本如果没有加引号，还会再被分词和通配符展开，所以写成 `"$(cmd)"`。

## 算术展开

``` bash
a=5; b=3
echo $((a + b))          # 8
echo $((a * b))          # 15
echo $((a % b))          # 2
(( a > b )) && echo yes  # 算术判断，不需要 $
let c=a+b
i=$((i + 1))             # 自增
```

只支持整数；浮点运算用 `bc` 或 `awk`，见
[bc](0030_Tools_bc.md)、[awk](0052_Tools_Text_awk.md)。

## 数组（bash）

``` bash
arr=(apple banana "cherry pie")
echo "${arr[0]}"          # apple
echo "${arr[@]}"          # 所有元素
echo "${#arr[@]}"         # 元素个数
arr+=(date)               # 追加
for x in "${arr[@]}"; do echo "$x"; done

declare -A age            # 关联数组（bash 4+）
age[alice]=30
echo "${age[alice]}"
```

## 常见坑

1.  **`a = 1`（带空格）**：被当作运行命令 `a`，报 `command not found`。
2.  **未加引号的变量**：含空格或通配符时被拆分，见 [通配符与引号](0210_Tools_Shell_Glob.md)。
3.  **管道里赋值丢失**：`echo hi | read x` 在子 Shell 里完成，见
    [管道](0185_Tools_Shell_Pipe.md)。
4.  **单引号里不展开**：`echo '$name'` 输出字面 `$name`。
5.  **使用未设置变量**：脚本中加 `set -u` 暴露拼写错误，见
    [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [bashrc](0102_Linux_bashrc.md)
  - [别名与函数](0212_Tools_Shell_Alias.md)
