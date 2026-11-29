-----

| Title     | Tools Shell Script ShellCheck                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:13:53Z`                               |
| Updated @ | `2026-11-29T16:13:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/221) |

-----

# ShellCheck

ShellCheck 是 Shell 脚本的静态分析工具，能在运行前发现引号遗漏、未定义变量、可移植性问题和常见的逻辑陷阱。写 Shell
脚本时配合使用，能避免大量低级错误。

## 安装

``` bash
sudo apt install shellcheck          # Debian / Ubuntu
sudo dnf install ShellCheck          # Fedora / RHEL（EPEL）
brew install shellcheck              # macOS
snap install shellcheck              # 或 snap
```

也可使用在线版 shellcheck.net，粘贴脚本即可检查；VS Code 安装 ShellCheck 扩展，保存时即显示问题。

## 基本使用

``` bash
shellcheck script.sh                 # 检查
shellcheck -x script.sh              # 同时跟踪 source 的文件
shellcheck -s bash script.sh         # 指定 Shell 方言（sh、bash、dash、ksh）
shellcheck -S warning script.sh      # 仅显示 warning 及以上
shellcheck -f gcc script.sh          # 输出格式，便于 IDE/CI 解析（也有 json、diff）
shellcheck -f diff script.sh | patch -p1    # 自动应用建议的修复
```

## 输出示例

``` bash
#!/bin/bash
file=$1
rm $file
for f in $(ls *.txt); do echo $f; done
```

``` text
In a.sh line 3:
rm $file
   ^---^ SC2086 (info): Double quote to prevent globbing and word splitting.

In a.sh line 4:
for f in $(ls *.txt); do echo $f; done
         ^---------^ SC2045 (error): Iterating over ls output is fragile. Use globs.
```

阅读方法：

  - `SCxxxx`：规则编号，可在 `https://www.shellcheck.net/wiki/SCxxxx`
    查看详细解释与修复建议。
  - 括号内是级别：`error` / `warning` / `info` / `style`。
  - `^---^` 标出出问题的位置。

## 常见告警

| 编号     | 含义                     | 修复                 |
| ------ | ---------------------- | ------------------ |
| SC2086 | 变量未加引号，可能分词或通配         | 写 `"$var"`         |
| SC2046 | 命令替换未加引号               | `"$(cmd)"`         |
| SC2164 | `cd` 可能失败              | `cd dir \|\| exit` |
| SC2155 | `local x=$(cmd)` 掩盖退出码 | 声明与赋值分开            |
| SC2034 | 变量定义了但未使用              | 删除或 `export`       |
| SC2045 | 遍历 `ls` 输出             | 使用 glob 或 `find`   |
| SC2181 | 间接检查 `$?`              | 直接 `if cmd; then`  |
| SC2016 | 单引号中的变量不会展开            | 确认意图，必要时改双引号       |
| SC2148 | 缺少 shebang             | 在首行添加              |

这些问题的背景知识见
[通配符与引号](0210_Tools_Shell_Glob.md)、[错误处理](0219_Tools_Shell_Script_ErrorHandling.md)。

## 忽略与配置

对确认无问题的行显式忽略，并写明原因：

``` bash
# shellcheck disable=SC2086   # 这里需要分词，$flags 含多个参数
cmd $flags

# shellcheck source=lib.sh
source ./lib.sh                # 告诉 ShellCheck 从哪里找被引入的文件
```

项目根目录的 `.shellcheckrc`：

``` text
shell=bash
disable=SC1091
external-sources=true
```

## 在工作流中使用

``` mermaid
flowchart LR
    A[编辑器扩展 实时提示] --> B[git pre-commit 钩子]
    B --> C[CI：shellcheck 失败则阻断]
    C --> D[合并]
```

图中：

  - 编辑器阶段：边写边改，成本最低。
  - 提交前：用 `pre-commit` 框架或简单钩子 `shellcheck $(git ls-files '*.sh')` 拦截。
  - CI 阶段：作为合并门槛，保证主分支脚本质量。
  - 关键结论：越早发现越便宜，三道关口叠加最稳。

CI 示例：

``` bash
git ls-files -z '*.sh' | xargs -0 -r shellcheck -x
```

见 [xargs](0022_Tools_xargs.md)。

## 局限

  - ShellCheck 是静态分析，不理解运行时的真实值，偶有误报，也无法发现逻辑错误。
  - 对 zsh 不支持；对 fish 不适用。
  - 配合 [脚本调试](0220_Tools_Shell_Script_Debug.md) 与测试（如 bats）使用效果更好。

## 相关文章

  - [脚本基础](0214_Tools_Shell_Script_Basic.md)
  - [错误处理](0219_Tools_Shell_Script_ErrorHandling.md)
  - [脚本调试](0220_Tools_Shell_Script_Debug.md)
