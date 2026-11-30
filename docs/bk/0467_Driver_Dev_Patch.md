-----

| Title     | Driver Dev Patch                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:43Z`                               |
| Updated @ | `2026-11-30T03:38:43Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/467) |

-----

# git 与补丁

Linux 内核的开发流程以 **git**
与**邮件列表上的补丁**为核心：每个改动是一个**小而独立的补丁（patch）**，附带规范的提交说明，经**邮件**发给维护者与社区评审，被接受后进入子系统树，再逐级汇入
Linus 的主线。理解"补丁"与"提交说明"的写法，是参与内核开发的基础。git 通用用法见
[git](0244_Tools_git.md)，风格检查见 [代码风格
checkpatch](0466_Driver_Dev_CodeStyle.md)，发送方法见 [邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。

## 内核开发的树结构

``` mermaid
flowchart TD
    A["开发者 本地 git 分支"] -->|"补丁邮件"| B["子系统邮件列表 与 维护者"]
    B -->|"评审通过 git am 应用"| C["子系统树 如 net-next drm-next 或 maintainer tree"]
    C -->|"pull request 合并窗口"| D["Linus 主线 torvalds linux.git"]
    D --> E["rc1 到 rc7 只收 bug 修复 约 9 到 10 周"]
    E --> F["正式发布 6.x"]
    F --> G["stable 树 稳定版 backport 修复"]
    C -.-> H["linux-next 集成树 每日合并所有子系统树 发现冲突"]
```

图中：

  - 补丁先给**子系统维护者**（`get_maintainer.pl` 找），在子系统树里累积；每个发布周期的 **2
    周合并窗口（merge window）** 内，维护者向 Linus 发 pull request；之后
    **rc1–rc7** 只接受 bug 修复，约 9–10 周发布一个版本。
  - **linux-next** 是每日集成树，提前发现跨子系统冲突。
  - 已发布版本的修复由 **stable 树**回移（`Cc: stable@vger.kernel.org` 标注），LTS
    版本维护数年，见 [编译与安装内核](0355_Linux_Kernel_Build.md)。

## 获取源码与建立分支

``` bash
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git ; cd linux
git remote add next https://git.kernel.org/pub/scm/linux/kernel/git/next/linux-next.git
# 需要基于子系统树开发时，添加对应的 remote（如 net-next、drm-misc、staging）
git fetch --all
git switch -c my-feature origin/master            # 在最新主线上建分支
git config user.name "Your Name" ; git config user.email "you@example.com"
git config format.signoff true                    # 自动加 Signed-off-by
```

## 提交说明（commit message）的格式

好的提交说明是补丁最重要的部分：

``` text
subsystem: short imperative summary (<= 70-75 chars)

Describe the problem first: what is wrong or missing, and why it matters
(what the user sees: crash, wrong value, performance). Then describe how
this patch solves it, and any alternatives considered. Wrap at 75 columns.

If this fixes a regression, say which commit introduced it.

Fixes: 1234567890ab ("subsystem: original commit summary")
Reported-by: Alice <alice@example.com>
Closes: https://lore.kernel.org/r/...
Cc: stable@vger.kernel.org
Signed-off-by: Your Name <you@example.com>
```

| 部分                                                                        | 要求                                                                                          |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| **标题**                                                                    | `子系统: 祈使句概述`（如 `usb: dwc3: fix NULL pointer in probe`），前缀参考 `git log --oneline -- <文件>` 的历史 |
| 正文                                                                        | 先说**问题与影响**，再说**怎么修**；不写"本补丁…"，而用祈使/陈述；换行 ≤ 75 列                                            |
| `Fixes:`                                                                  | 引入 bug 的提交（12 位以上哈希 + 原标题）；`git log -1 --pretty='%h ("%s")' <hash>` 生成                      |
| `Reported-by` / `Tested-by` / `Reviewed-by` / `Acked-by` / `Suggested-by` | 致谢，保留他人给出的标签（`Reviewed-by:` 只能由评审人本人给出）                                                     |
| `Cc: stable@vger.kernel.org`                                              | 要求回移到稳定版（可写 `# 6.1+`）                                                                       |
| **`Signed-off-by:`**                                                      | **必须**：声明遵守 **DCO（Developer Certificate of Origin）**，表示你有权提交这份代码；`git commit -s` 自动添加       |
| `Link:`/`Closes:`                                                         | 讨论串或 bug 报告链接                                                                               |

**一个补丁只做一件事**（"一个逻辑改动"），系列补丁（patch series）中每个补丁都应**独立可编译、可通过测试**（便于 `git
bisect`，见 [git](0244_Tools_git.md) 的二分排查）。

## 生成与检查补丁

``` bash
git add drivers/misc/mydrv.c && git commit -s               # 写提交说明（-s 加 Signed-off-by）
git commit --amend -s                                       # 修改最近的提交
git rebase -i origin/master                                 # 交互式整理：squash、reword、reorder 补丁序列
git format-patch -3 -o outgoing/                            # 生成最近 3 个提交的补丁文件 0001-*.patch
git format-patch -v2 --cover-letter -o outgoing/ origin/master..HEAD    # v2 版本，带封面信 0000-cover-letter.patch
./scripts/checkpatch.pl --strict outgoing/*.patch           # 风格检查，见 代码风格
./scripts/get_maintainer.pl outgoing/0001-*.patch           # 收件人
git range-diff origin/master v1-branch v2-branch            # 对比两个版本的补丁系列
```

一个补丁文件（`0001-...patch`）是一封邮件：头部（From/Subject/Date）+ 提交说明 + `---` 分隔后的
diffstat 与 diff。`---` 之后的内容**不会进入提交说明**，可写版本变更说明：

``` text
Signed-off-by: Your Name <you@example.com>
---
v2: use devm_* helpers as suggested by Bob; drop unused include
v1: https://lore.kernel.org/r/...

 drivers/misc/mydrv.c | 12 ++++++------
 1 file changed, 6 insertions(+), 6 deletions(-)
```

## 应用别人的补丁

``` bash
git am < 0001-fix-foo.patch                  # 应用邮件格式补丁（保留作者与提交说明）
git am -3 *.patch                            # 三方合并处理冲突
git am --abort ; git am --skip ; git am --continue
git apply --check my.diff                    # 只检查能否应用，不修改
git apply my.diff                            # 仅修改工作区，不生成提交
b4 am <message-id>                           # 从 lore.kernel.org 下载整个系列并生成 mbox（需 b4 工具）
```

## 评审后的迭代

| 动作      | 说明                                                      |
| ------- | ------------------------------------------------------- |
| 回应每条评论  | 在邮件中**行内回复**（inline），同意就改，不同意要说明理由                      |
| 版本号     | `[PATCH v2]`、`v3`…；每次变更列在 `---` 之后                      |
| 保留标签    | 已收到的 `Reviewed-by`/`Acked-by` 若代码有实质改动要去掉               |
| 不要一次发太多 | 系列补丁 ≤ \~15 个，大改动拆成多个系列                                 |
| 耐心      | 至少等待 1 周（遇到合并窗口更久）再 ping；礼貌地"ping"                      |
| 回归保护    | 提供测试或说明如何测试，见 [kselftest](0469_Driver_Dev_kselftest.md) |

## 查找历史与上下文

``` bash
git log --oneline -- drivers/misc/mydrv.c | head          # 子系统前缀与风格参考
git log -S'my_function' --oneline                          # 字符串引入/删除的提交（pickaxe）
git blame -L 50,80 drivers/misc/mydrv.c                    # 每行来源，再 git show <hash> 看原因
git bisect start ; git bisect bad HEAD ; git bisect good v6.6 ; git bisect run ./test.sh    # 自动二分定位引入 bug 的提交
git describe --contains <hash>                             # 该提交首次出现在哪个版本
git log --grep='Fixes: abcdef'                             # 哪些提交声称修复了它
```

`git bisect` 能把"从 v6.6 到 v6.8 之间坏了"在约 10 步内定位到具体提交，是回归 bug 报告中最有力的信息。

## 常见问题

1.  **漏了 `Signed-off-by`**：补丁会被拒绝；`git rebase --exec 'git commit --amend
    --no-edit -s' origin/master` 批量补上。
2.  **补丁在邮件里被换行/缩进破坏**：用 `git send-email` 发送，不要从客户端复制粘贴，见 [邮件列表与
    send-email](0468_Driver_Dev_Mailing.md)。
3.  **基于哪个分支开发**：修复 bug 基于最新的子系统树（`MAINTAINERS` 文件的 `T:`
    行）；功能开发基于下个版本的树（如 `net-next`）。
4.  **提交说明太长/太短**：说明"为什么"最重要；一行描述加详细上下文，不要只写"fix bug"。
5.  **Gerrit/GitHub PR 能提交内核补丁吗**：不能，内核使用邮件列表；GitHub 仅作镜像。
6.  **`Fixes:` 的哈希错误**：不要用本地 rebase 前的哈希，用主线上的稳定哈希。

## 相关文章

  - [git](0244_Tools_git.md)
  - [代码风格 checkpatch](0466_Driver_Dev_CodeStyle.md)
  - [邮件列表与 send-email](0468_Driver_Dev_Mailing.md)
  - [kselftest](0469_Driver_Dev_kselftest.md)
