-----

| Title     | Tools Shell Script Debug                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:48Z`                               |
| Updated @ | `2026-11-29T16:13:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/220) |

-----

# 脚本调试

脚本出问题时，不要靠猜。bash 内置了追踪和语法检查功能，配合少量技巧就能快速定位。

## 三个最常用的开关

| 用法                  | 作用                          |
| ------------------- | --------------------------- |
| `bash -n script.sh` | 只检查语法，不执行                   |
| `bash -x script.sh` | 逐条打印**执行的命令**（展开后），以 `+` 开头 |
| `bash -v script.sh` | 打印脚本的**每一行源码**（读取时）         |
| `set -x` / `set +x` | 在脚本内部开启/关闭追踪，只调试某一段         |

``` bash
bash -n deploy.sh            # 先查语法
bash -x deploy.sh 2>trace.log   # 追踪输出写文件（trace 输出到 stderr）
```

## set -x 示例

``` bash
#!/usr/bin/env bash
name="Alice"
set -x
echo "hello $name"
files=$(ls /etc | head -2)
set +x
```

输出：

``` text
+ echo 'hello Alice'
hello Alice
++ ls /etc
++ head -2
+ files='...'
+ set +x
```

说明：

  - 每行以 `+` 开头表示执行的命令；嵌套层级越深，`+` 越多（如命令替换里的 `++`）。
  - 追踪展示的是**变量展开后的实际命令**，所以能直观看出变量为空、引号问题、路径错误。

## 定制追踪前缀 PS4

`PS4` 是追踪行前缀，默认 ` +  `。加入文件名、行号和函数名更易定位：

``` bash
export PS4='+ ${BASH_SOURCE##*/}:${LINENO}:${FUNCNAME[0]:-main}: '
bash -x script.sh
# + script.sh:12:main: cp a b
```

## 调试流程

``` mermaid
flowchart TD
    A[脚本异常] --> B{语法错误}
    B -->|bash -n 报错| C[修正语法]
    B -->|没有| D[bash -x 查看执行轨迹]
    D --> E{变量和命令是否符合预期}
    E -->|否| F[在可疑段落前后加 set -x / set +x]
    E -->|是| G[检查退出码和管道 PIPESTATUS]
    F --> H[用 echo 或 declare -p 打印变量]
    G --> H
    H --> I[ShellCheck 静态检查]
```

图中：

  - 先静态（语法、ShellCheck），再动态（追踪、打印）；顺序由廉价到昂贵。
  - 缩小范围是核心：先定位到哪一行开始与预期不符，再检查那一行的变量。

## 打印变量与状态

``` bash
declare -p var                 # 完整显示变量（含类型和引号）
declare -p arr                 # 数组内容
echo "DEBUG: x=[$x]" >&2       # 用方括号圈出，看出多余空格
echo "last status: $?"
echo "${PIPESTATUS[@]}"        # 管道中各命令的退出码
printf '%q\n' "$var"           # 转义显示，看清特殊字符
```

## 用 DEBUG trap 单步调试

``` bash
trap 'read -p "[$LINENO] $BASH_COMMAND > "' DEBUG
```

每执行一条命令前暂停，显示行号和命令，按回车继续。调试完成后 `trap - DEBUG` 取消。

## 带开关的调试输出

``` bash
DEBUG=${DEBUG:-0}
debug() { [[ $DEBUG == 1 ]] && echo "[debug] $*" >&2; }
debug "processing $file"
# 运行：DEBUG=1 ./script.sh
[[ ${TRACE:-0} == 1 ]] && set -x
```

## 常用技巧

  - **干跑（dry-run）**：在危险命令前加 `echo`，先看会执行什么：`echo rm -rf "$dir"`。
  - **局部执行**：把可疑片段单独复制到终端执行。
  - **记录整个会话**：用 [script 记录终端](0006_Tools_script.md) 保存运行过程。
  - **隔离环境**：`env -i bash script.sh` 以干净环境运行，排除环境变量影响，见 [环境变量与
    PATH](0202_Tools_Shell_Env.md)。
  - **cron 里失败**：重定向输出到日志并设置完整 PATH，见
    [crontab](0071_Tools_TaskSchedule_crontab.md)。

## 使用调试器 bashdb

可安装 bashdb 实现断点、单步、查看变量，但多数场景下 `set -x` + `PS4` 已经够用。

## 常见问题

1.  **`bad interpreter: /bin/bash^M`**：脚本是 CRLF 换行，`dos2unix` 修复，见
    [脚本基础](0214_Tools_Shell_Script_Basic.md)。
2.  **`set -x` 输出太多**：只包住出问题的一段，或追踪输出写到文件。
3.  **在管道子 Shell 中的追踪缺失**：子 Shell 继承 `-x`，但 `set -x` 写在子 Shell
    外则不会影响已启动的命令。
4.  **`syntax error: unexpected end of file`**：if/for/case 缺少
    `fi`/`done`/`esac`，或引号未闭合。

## 相关文章

  - [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)
  - [ShellCheck](0221_Tools_Shell_Script_ShellCheck.md)
  - [strace](0343_Tools_Trace_strace.md)
