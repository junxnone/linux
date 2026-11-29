-----

| Title     | Linux Path                                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:45Z`                               |
| Updated @ | `2026-11-29T16:04:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/200) |

-----

# 路径

路径（path）是定位文件和目录的"地址"。Linux 路径用 `/` 分隔，大小写敏感，没有盘符。

## 绝对路径与相对路径

| 类型   | 特点                                                | 示例                                |
| ---- | ------------------------------------------------- | --------------------------------- |
| 绝对路径 | 以 `/` 开头，从根目录 [FHS](0199_Linux_FHS.md) 起算，与当前位置无关 | `/etc/passwd`、`/home/alice/a.txt` |
| 相对路径 | 不以 `/` 开头，从当前工作目录（cwd）起算                          | `a.txt`、`../b/c.txt`、`./run.sh`   |

## 特殊符号

| 符号       | 含义                               |
| -------- | -------------------------------- |
| `.`      | 当前目录                             |
| `..`     | 上一级目录                            |
| `~`      | 当前用户的家目录（由 Shell 展开，等价于 `$HOME`） |
| `~alice` | 用户 alice 的家目录                    |
| `-`      | `cd -` 回到上一个目录（`$OLDPWD`）        |
| `/`      | 根目录；用作分隔符                        |

下图用一个目录树说明相对路径的计算。

``` mermaid
flowchart TD
    H["/home/alice"] --> P[project]
    H --> D[docs]
    P --> S[src]
    D --> R[report.md]
```

图中：

  - 假设当前目录为 `/home/alice/project/src`。
  - 访问 `report.md`：相对路径 `../../docs/report.md`，每个 `..` 向上一级；绝对路径
    `/home/alice/docs/report.md`。
  - 关键结论：相对路径依赖当前目录，换目录后同一个字符串可能指向不同文件。

## 基本命令

``` bash
pwd                    # 显示当前目录（print working directory）
cd /var/log            # 切换到绝对路径
cd ..                  # 上一级
cd                     # 回家目录（等价 cd ~）
cd -                   # 回到上一次所在目录
pushd /etc; popd       # 目录栈：压入并切换，弹出并返回
```

``` bash
realpath ../docs/report.md    # 解析为规范绝对路径
dirname /a/b/c.txt            # /a/b
basename /a/b/c.txt           # c.txt
basename /a/b/c.txt .txt      # c
readlink -f link              # 解析符号链接
```

## 路径解析规则

  - 多个连续的 `/` 等价于一个：`/etc//passwd` 与 `/etc/passwd` 相同。
  - 路径中间的 `.` 会被忽略，`..` 会回退一级。
  - 符号链接：`cd` 默认按"逻辑路径"进入，`cd -P` 使用物理路径；`pwd -P` 显示物理路径。
  - 文件名可以含空格和特殊字符，使用时必须加引号或转义：`cd "My Documents"`、`rm ./-rf`（以 `-`
    开头的文件名要用 `./` 或 `--` 避免被当作选项）。

## 隐藏文件

以 `.` 开头的文件和目录是"隐藏"的（如 `.bashrc`、`.ssh`），`ls` 默认不显示，用 `ls -a` 查看，见
[ls](0023_Tools_File_ls.md)。

## 命令的"路径"：PATH

输入 `ls` 却没有写路径，Shell 是依据环境变量 `PATH` 里的目录列表依次查找的，详见 [环境变量与
PATH](0202_Tools_Shell_Env.md)。要运行当前目录的脚本必须写 `./run.sh`，因为当前目录通常不在
`PATH` 中。

## 常见坑

1.  **脚本里用相对路径，换目录执行就失败**：脚本中可用 `cd "$(dirname "$0")"` 或
    `SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"` 固定基准。
2.  **`rm -rf $DIR/*` 变量为空时变成 `rm -rf /*`**：始终加引号并检查变量，或用 `${DIR:?}`。
3.  **文件名含空格未加引号**：被拆成多个参数。
4.  **Windows 与 Linux 路径差异**：反斜杠 `\` 与盘符；WSL 中 `C:\` 对应 `/mnt/c`，见
    [WSL](0195_Linux_Install_WSL.md)。

## 相关文章

  - [FHS](0199_Linux_FHS.md)
  - [find](0043_Tools_File_find.md)、[tree](0035_Tools_File_tree.md)、[ln](0033_Tools_File_ln.md)
  - [Shell](0134_Tools_Shell.md)
