-----

| Title     | Tools Text diff                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:38Z`                               |
| Updated @ | `2026-11-29T16:18:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/231) |

-----

# diff 与 patch

`diff` 比较两个文件或目录的差异，输出"如何把 A 变成 B"的描述；`patch`
按这份描述修改文件。两者合起来就是"生成补丁、应用补丁"的基础，也是
Git 和内核开发中补丁流程的底层格式。

## diff：比较文件

``` bash
diff a.txt b.txt              # 默认格式
diff -u a.txt b.txt           # unified 格式（最常用，Git 也是此格式）
diff -y a.txt b.txt           # 左右并排
diff -q a b                   # 只说明是否有差异
diff -r dirA dirB             # 递归比较目录
diff -rq dirA dirB            # 递归，仅列出有差异的文件
diff -ruN old/ new/ > my.patch   # 生成补丁：递归、统一格式、把缺失文件视为空
diff --color=auto -u a b      # 着色
diff -w a b                   # 忽略所有空白差异
diff -B a b                   # 忽略空行差异
```

## unified 格式详解

``` diff
--- a.txt   2026-11-29 10:00:00
+++ b.txt   2026-11-30 10:00:00
@@ -1,4 +1,5 @@
 line1
-line2
+line two
 line3
+line3.5
 line4
```

| 部分                        | 含义                                      |
| ------------------------- | --------------------------------------- |
| `--- a.txt` / `+++ b.txt` | 旧文件 / 新文件及时间                            |
| `@@ -1,4 +1,5 @@`         | 差异块（hunk）：旧文件从第 1 行起 4 行，新文件从第 1 行起 5 行 |
| 以空格开头的行                   | 上下文（未变化，默认 3 行）                         |
| 以 `-` 开头                  | 在旧文件中有、新文件中被删除的行                        |
| 以 `+` 开头                  | 新文件中新增的行                                |

退出码：0 表示相同，1 表示有差异，2 表示出错，脚本可据此判断。

## patch：应用补丁

``` bash
patch -p1 < my.patch              # 在源码根目录应用补丁
patch -p0 < my.patch
patch -p1 --dry-run < my.patch    # 先试运行，不修改
patch -R -p1 < my.patch           # 反向应用，撤销补丁
patch a.txt < a.diff              # 指定目标文件
patch -p1 -i my.patch -b          # 修改前生成 .orig 备份
```

### \-p 参数

补丁里的路径形如 `a/src/main.c`、`b/src/main.c`。`-pN` 表示去掉路径前的 N 层目录：

| 补丁中的路径                    | 使用    | 实际目标         |
| ------------------------- | ----- | ------------ |
| `a/src/main.c`            | `-p1` | `src/main.c` |
| `src/main.c`              | `-p0` | `src/main.c` |
| `/home/u/proj/src/main.c` | `-p5` | `src/main.c` |

Git 生成的补丁基本都用 `-p1`。

## 工作流程

``` mermaid
flowchart LR
    A[原始目录 old] --> D["diff -ruN old new"]
    B[修改后目录 new] --> D
    D --> P[(my.patch)]
    P --> E["patch -p1 在他人的 old 上应用"]
    E --> F[得到与 new 相同的结果]
```

图中：

  - `diff` 比较两份目录，生成补丁文件，补丁体积小，只含变更。
  - 补丁可以通过邮件、PR 等方式分享；接收方在相同基线上用 `patch` 复现修改。
  - 关键结论：补丁依赖基线版本，基线不同可能产生冲突或"offset/fuzz"提示。

## 冲突与拒绝

应用失败时：

``` text
Hunk #2 FAILED at 45.
1 out of 3 hunks FAILED -- saving rejects to file src/main.c.rej
```

  - `.rej` 文件保存没能应用的差异块，需要手工合并。
  - `offset`、`fuzz` 提示表示位置略有偏移但仍匹配成功，建议复核。
  - 使用 `--dry-run` 提前发现问题，避免半成品状态。

## 与 Git 的对应

| 需求     | 命令                                           |
| ------ | -------------------------------------------- |
| 生成补丁   | `git diff > a.patch`、`git format-patch -1`   |
| 应用补丁   | `git apply a.patch`、`git am *.patch`（保留提交信息） |
| 检查能否应用 | `git apply --check a.patch`                  |

`git apply` 比 `patch` 更严格、更安全；内核补丁流程见 [git
与补丁](0467_Driver_Dev_Patch.md)。

## 其他对比工具

| 工具                 | 用途                                                |
| ------------------ | ------------------------------------------------- |
| `cmp a b`          | 按字节比较（适合二进制），输出第一个不同的位置                           |
| `comm a b`         | 对已排序的两个文件，输出 独有/共有 行                              |
| `vimdiff` / `meld` | 图形/可视化比较，见 [meld](0004_Tools_TextCompare_meld.md) |
| `sdiff`            | 并排对比并可交互合并                                        |
| `colordiff`        | 带颜色的 diff                                         |

``` bash
diff <(sort a.txt) <(sort b.txt)        # 用进程替换比较处理后的内容
diff <(ssh host1 cat /etc/hosts) /etc/hosts
```

## 常见问题

1.  **`patch: **** malformed patch`**：补丁被邮件客户端改动（换行折行、空白丢失），改用附件，或 `git
    am`。
2.  **换行符差异（CRLF）**：`diff` 显示整行不同，先 `dos2unix` 或使用
    `--strip-trailing-cr`。
3.  **目录比较输出过多**：加 `-q` 或 `--exclude='*.o'`。
4.  **新增文件没出现在补丁里**：`diff -N` 才会把不存在的文件当作空文件。
5.  **`-p` 层数错误**：提示 "can't find file to patch"，调整 `-p` 值。

## 相关文章

  - [文本对比总览](0054_Tools_TextCompare.md)、[meld](0004_Tools_TextCompare_meld.md)
  - [文本工具总览](0078_Tools_Text.md)
  - [git](0244_Tools_git.md)
