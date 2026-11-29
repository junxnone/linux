-----

| Title     | Tools Shell Script Basic                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:08Z`                               |
| Updated @ | `2026-11-29T16:13:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/214) |

-----

# 脚本基础

Shell 脚本是把一组命令写进文本文件，批量、可重复地执行。适合自动化运维、构建、部署和日常小工具。

## 第一个脚本

``` bash
#!/usr/bin/env bash
# hello.sh - 打印问候
name="${1:-world}"
echo "Hello, $name!"
```

``` bash
chmod +x hello.sh      # 赋予执行权限，见权限文章
./hello.sh Alice       # 执行
bash hello.sh Alice    # 不需要执行权限也可运行
```

## shebang

脚本首行的 `#!` 称为 shebang，告诉内核用哪个解释器执行这个文件。

| 写法                       | 说明                                   |
| ------------------------ | ------------------------------------ |
| `#!/bin/bash`            | 固定路径的 bash                           |
| `#!/usr/bin/env bash`    | 通过 PATH 查找 bash，更可移植                 |
| `#!/bin/sh`              | POSIX sh（Ubuntu 上是 dash，不支持 bash 扩展） |
| `#!/usr/bin/env python3` | 同样适用于其他语言                            |

用 `./script.sh` 执行时，内核读到 shebang 才知道调用谁；用 `bash script.sh` 则忽略 shebang。

## 执行方式对比

| 方式                       | 是否需要 x 权限 | 运行环境           | 变量是否影响当前 Shell |
| ------------------------ | --------- | -------------- | -------------- |
| `./a.sh`                 | 需要        | 新子进程，按 shebang | 否              |
| `bash a.sh`              | 不需要       | 新子进程           | 否              |
| `source a.sh` 或 `. a.sh` | 不需要       | **当前 Shell**   | 是              |

``` mermaid
flowchart LR
    A["./a.sh 或 bash a.sh"] --> B[创建子进程]
    B --> C[脚本中的 cd 和变量只在子进程有效]
    D["source a.sh"] --> E[在当前 Shell 内逐行执行]
    E --> F[cd 和变量保留，影响当前环境]
```

图中：

  - 上路径适用于"执行任务"；下路径适用于"加载配置"，例如 `source ~/.bashrc`、`source
    .venv/bin/activate`。
  - 关键结论：想让脚本里的 `cd` 或 `export` 在执行后保留，必须 `source`。

## 退出码

每个命令结束都返回一个退出码，0 表示成功，非 0 表示失败：

``` bash
ls /nonexistent; echo $?        # 2
exit 0                          # 脚本以成功结束
exit 1                          # 脚本失败
cmd && echo ok || echo failed   # 根据退出码分支
```

脚本的退出码是最后执行命令的退出码，或 `exit N` 指定的值。调用方（如 CI、cron）依靠它判断成败。

## 位置参数

``` bash
#!/usr/bin/env bash
echo "script: $0"
echo "first : $1"
echo "count : $#"
echo "all   : $@"
```

更复杂的选项解析见 [参数与 getopts](0218_Tools_Shell_Script_Getopts.md)。

## 注释与多行

``` bash
# 单行注释
: <<'COMMENT'
多行注释（here-doc 技巧）
COMMENT
cmd1 && \
  cmd2          # 反斜杠续行（反斜杠后不能有空格）
```

## 建议的脚本骨架

``` bash
#!/usr/bin/env bash
set -euo pipefail          # 严格模式，见错误处理文章

usage() { echo "Usage: $0 <file>" >&2; exit 2; }
[[ $# -ge 1 ]] || usage

main() {
    local file=$1
    [[ -r $file ]] || { echo "cannot read: $file" >&2; exit 1; }
    wc -l -- "$file"
}

main "$@"
```

用到的 `set -euo pipefail` 见
[错误处理](0219_Tools_Shell_Script_ErrorHandling.md)，条件判断见
[条件判断](0215_Tools_Shell_Script_Condition.md)，函数见
[函数](0217_Tools_Shell_Script_Function.md)。

## 编码与换行问题

  - 脚本必须使用 Unix 换行（LF）。在 Windows 编辑后可能变为 CRLF，运行报 `bad interpreter:
    /bin/bash^M`，用 `dos2unix a.sh` 或 `sed -i 's/\r$//' a.sh` 修复。
  - 保存为 UTF-8，shebang 之前不要有 BOM 或空行。

## 常见问题

1.  **`Permission denied`**：缺少执行权限，`chmod +x`；或挂载点带 `noexec`。
2.  **`command not found` 运行当前目录脚本**：要写 `./a.sh`，因为当前目录通常不在 `PATH`，见
    [环境变量与 PATH](0202_Tools_Shell_Env.md)。
3.  **`[[: not found`**：用 `sh a.sh` 执行了 bash 脚本，改用 `bash a.sh`。
4.  **`#!/bin/sh` 脚本里用了 bash 数组**：dash 不支持，请改为 `#!/usr/bin/env bash`。

## 相关文章

  - [Shell](0134_Tools_Shell.md)
  - [script 记录终端](0006_Tools_script.md)
  - [权限](0184_Linux_Permission.md)
