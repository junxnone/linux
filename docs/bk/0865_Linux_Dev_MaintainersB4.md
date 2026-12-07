-----

| Title     | Linux Dev MaintainersB4                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:22Z`                               |
| Updated @ | `2026-12-07T03:44:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/865) |

-----

# MAINTAINERS 与 b4

向 Linux 内核提交补丁要**发给正确的维护者与邮件列表**，并遵循邮件流程。**MAINTAINERS
文件**记录每个子系统的维护者、列表、仓库；**`get_maintainer.pl`**
自动查出收件人；**`b4`** 把"从 lore 邮件列表下载补丁、应用、整理系列、发送"自动化。流程见 [邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。

## MAINTAINERS 文件

``` text
FOO DRIVER
M:  Alice Dev <alice@example.org>
R:  Bob Reviewer <bob@example.org>
L:  linux-foo@vger.kernel.org
S:  Maintained
W:  https://foo.example.org
T:  git git://git.kernel.org/pub/scm/linux/kernel/git/alice/foo.git
F:  drivers/foo/
F:  Documentation/devicetree/bindings/foo/
N:  foo
```

| 字段                 | 含义                                                          |
| ------------------ | ----------------------------------------------------------- |
| `M:`               | **维护者（Maintainer）**，负责合入                                    |
| `R:`               | **评审者（Reviewer）**，建议抄送                                      |
| `L:`               | 邮件列表                                                        |
| `S:`               | 状态：`Supported`/`Maintained`/`Odd Fixes`/`Orphan`/`Obsolete` |
| `T:`               | 代码树                                                         |
| `F:` / `X:` / `N:` | 文件匹配 / 排除 / 正则                                              |
| `K:`               | 补丁内容关键词匹配                                                   |

## get\_maintainer.pl

``` bash
scripts/get_maintainer.pl 0001-foo-fix.patch                 # 按补丁修改的文件给出 To/Cc
scripts/get_maintainer.pl -f drivers/foo/foo.c               # 按文件
scripts/get_maintainer.pl --no-rolestats --nogit-fallback 0001.patch
git send-email --cc-cmd='scripts/get_maintainer.pl --norolestats' *.patch --to linux-foo@vger.kernel.org
```

输出包括维护者、评审者、列表，以及**近期修改该文件的人**（git 提交者）。\*\*务必抄送
LKML（<linux-kernel@vger.kernel.org>）\*\*或子系统列表；不同子系统树（net-next、drm-misc、staging、tip）合入策略不同。

## b4 工具

``` bash
pip install b4 ; sudo apt install b4
b4 mbox <message-id 或 lore URL>                             # 下载整个线程为 mbox
b4 am <message-id>                                           # 下载补丁并生成可 git am 的文件（带 trailers 如 Reviewed-by）
git am ./20250101_xxx.mbx                                    # 应用到本地树
b4 shazam <message-id>                                       # 一步下载并应用
b4 diff <message-id>                                         # 对比补丁新旧版本（v2 vs v3）
b4 prep -n myfeature -f master                               # 开始一个补丁系列分支（版本管理 + cover letter）
b4 prep --edit-cover ; b4 prep --auto-to-cc                  # 自动填充收件人（调用 get_maintainer.pl）
b4 send --dry-run ; b4 send                                  # 发送（通过 web 端点或 SMTP）
b4 prep --check                                              # 运行 checkpatch 检查
b4 trailers -u                                               # 自动收集回信中的 Reviewed-by/Tested-by 加到提交上
```

``` mermaid
flowchart TD
    A["b4 prep -n 开始系列 创建分支 与 cover letter"] --> B["git commit 写补丁 加 Signed-off-by"]
    B --> C["b4 prep --check 与 checkpatch"]
    C --> D["b4 prep --auto-to-cc 查维护者 与 列表"]
    D --> E["b4 send 发送 v1"]
    E --> F["评审意见 修改 b4 prep --reroll 生成 v2"]
    F --> E
    G["b4 trailers -u 收集 Reviewed-by Acked-by"] --> F
```

图中：`b4` 管理**多版本系列**（v1、v2…）、自动生成版本变更说明、收集 `Reviewed-by` 等
trailers，并在对方回复后帮助维护者一键 `b4 am` 合入。

## 好补丁的邮件规范

| 要点                                          | 说明                                                     |
| ------------------------------------------- | ------------------------------------------------------ |
| 主题                                          | `[PATCH v2 3/5] subsystem: 简短祈使句`，≤ 75 字符              |
| 正文                                          | 说明**问题、原因、如何修复**，不是复述代码；贴复现与日志                         |
| `Signed-off-by:`                            | DCO（Developer Certificate of Origin）声明，必须有             |
| `Fixes:`                                    | `Fixes: 123456789abc ("title")` 指明引入 bug 的提交           |
| `Cc: stable@vger.kernel.org`                | 需要回移到稳定版，见 [稳定版回移流程](0868_Linux_Dev_StableBackport.md) |
| `Reported-by:`/`Suggested-by:`/`Tested-by:` | 致谢                                                     |
| `Link:`/`Closes:`                           | 指向 bug 报告                                              |
| 纯文本邮件                                       | **不要 HTML、不要附件**，补丁在正文内；`git send-email`               |
| 回复规范                                        | 底部/行内回复，不 top-post                                     |
| 版本说明                                        | `---` 之后写 v1→v2 变化，不进入提交信息                             |

## 使用场景

  - **提交者**：`b4 prep/send` 简化多版本补丁系列。
  - **评审者/维护者**：`b4 am` 应用别人的系列、`b4 diff` 看版本差异、`b4 ty`（thank-you）回复合入。
  - **测试者**：拿到补丁用 `b4 shazam` 应用后测试，再回 `Tested-by:`（lore 上的邮件）。

结合 [git
与补丁](0467_Driver_Dev_Patch.md)、[第一个内核补丁](0869_Linux_Dev_FirstPatch.md)、[KernelCI
与 0-day](0867_Linux_Dev_KernelCI.md)；邮件网页档案：`lore.kernel.org`。

## Reference

  - [b4 文档](https://b4.docs.kernel.org/)
  - [内核文档
    submitting-patches](https://docs.kernel.org/process/submitting-patches.html)
