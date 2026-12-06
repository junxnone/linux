-----

| Title     | Linux Dev FirstPatch                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:51Z`                               |
| Updated @ | `2026-12-06T04:39:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/869) |

-----

# 第一个内核补丁

向 Linux 内核提交补丁是学习内核的最佳方式。从**修正拼写、清理警告**这类**简单补丁**入手，走完一遍**完整流程**：取代码 →
修改 → 检查 → 提交信息 → 发邮件 → 回应评审。流程细节见 [git
与补丁](0467_Driver_Dev_Patch.md)、[邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。

## 1 准备

``` bash
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"            # 与 Signed-off-by 一致，使用真实姓名
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git ; cd linux
# 或对应子系统树（从 MAINTAINERS 的 T: 字段）；新手常用 staging / drm-misc / linux-next
git checkout -b my-first-patch
sudo apt install git-email                                   # 配置 SMTP：git config sendemail.smtpserver ...
```

找适合新手的修改：

| 来源                     | 方法                                                                                            |
| ---------------------- | --------------------------------------------------------------------------------------------- |
| **`drivers/staging/`** | 待清理代码，维护者对新手友好；编译 `W=1` 看警告，`scripts/checkpatch.pl -f 文件` 看风格问题                               |
| 拼写/文档                  | `scripts/checkpatch.pl --codespell`、`Documentation/` 里的错别字与失效链接（`make refcheckdocs`）          |
| 编译警告                   | `make W=1` / `make C=2`（sparse，见 [sparse 与 Coccinelle](0862_Linux_Debug_SparseCoccinelle.md)） |
| KernelNewbies          | Outreachy / "Kernel Janitors" TODO 列表                                                         |
| `scripts/coccinelle/`  | `make coccicheck MODE=report` 发现的简单问题                                                         |

## 2 修改与自检

``` bash
vim drivers/staging/foo/foo.c
make drivers/staging/foo/ W=1                               # 编译警告
make C=2 drivers/staging/foo/                               # sparse
scripts/checkpatch.pl --strict -f drivers/staging/foo/foo.c  # 风格检查
git diff
```

编码风格：Tab 缩进（8 宽）、行宽 ≤ 80（宽松到 100）、`if (x) {`、函数命名 `snake_case`，见 [代码风格
checkpatch](0466_Driver_Dev_CodeStyle.md)。**一个补丁只做一件事**。

## 3 提交信息

``` bash
git add -u ; git commit -s                                   # -s 自动加 Signed-off-by
```

``` text
staging: foo: fix typo in comment

Fix the spelling of "recieve" to "receive" in the comment above
foo_read_data().

Signed-off-by: Your Name <you@example.com>
```

| 要求                                                   | 说明                                                                   |
| ---------------------------------------------------- | -------------------------------------------------------------------- |
| 主题                                                   | `子系统: 简短描述`（祈使句、小写，≤ 75 字符），前缀看该目录 `git log --oneline -- <path>` 的惯例 |
| 正文                                                   | 说明**为什么**需要改与如何验证；换行 ≤ 72 列；Bug 修复写现象与原因                             |
| `Signed-off-by:`                                     | **必须**，表示遵守 DCO，用真实姓名                                                |
| 修 bug 加 `Fixes:` 与 `Cc: stable@vger.kernel.org`（如适用） | 见 [稳定版回移流程](0868_Linux_Dev_StableBackport.md)                        |
| 不要                                                   | 空洞标题如 "fix bug"，一个提交里混多件事                                            |

## 4 生成与发送

``` bash
git format-patch -1 -o out/                                  # 生成 out/0001-staging-foo-fix-typo-in-comment.patch
scripts/checkpatch.pl --strict out/0001-*.patch              # 对补丁再检查一次
scripts/get_maintainer.pl out/0001-*.patch                   # 查收件人，见 [MAINTAINERS 与 b4](0865_Linux_Dev_MaintainersB4.md)
git send-email --to="maintainer@x.org" --cc="linux-staging@lists.linux.dev" --cc="linux-kernel@vger.kernel.org" out/0001-*.patch
# 先测试：发给自己
git send-email --to=you@example.com out/0001-*.patch
```

先**发给自己**，用 `git am` 应用验证：`git am < 收到的邮件.mbox`。**纯文本邮件**，不要用 Gmail
网页客户端（会破坏格式）；Gmail 用应用专用密码配 `send-email`。

``` mermaid
flowchart TD
    A["选题 staging 警告 拼写"] --> B["修改 并 编译 W=1 sparse checkpatch"]
    B --> C["提交 git commit -s 写好 changelog"]
    C --> D["format-patch get_maintainer 发给自己测试"]
    D --> E["git send-email 发到 维护者 与 列表"]
    E --> F["等待 评审 通常 几天 内回复"]
    F --> G{"意见"}
    G -->|修改| H["改 并 发 v2 附 变更说明 回复 评审者"]
    H --> E
    G -->|Reviewed-by 或 合入| I["进入维护者树 然后 linux-next 然后 主线"]
```

图中：评审是**迭代**过程，v2/v3 常见，**礼貌回复每条意见**（"Fixed in v2" 或解释不改的理由）。

## 5 回应评审

| 情形                          | 做法                                                                                                                                     |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 收到修改意见                      | 修改后重新发送，主题 `[PATCH v2]`，在 `---` 下面写变更说明：`v2: fix typo, add Fixes tag`；用 `git format-patch -v2`、`git send-email --in-reply-to`（或用 `b4`） |
| 一周没回复                       | 礼貌 ping（`Ping?`），可能因为合并窗口/维护者忙                                                                                                         |
| 被拒绝                         | 不要气馁，理解原因，常见：无必要改动、风格、拆分不当                                                                                                             |
| 收到 `Reviewed-by`/`Acked-by` | 下一个版本把 trailers 加进提交信息（`b4 trailers -u`）                                                                                               |
| 0-day 报告                    | 修复并致谢，见 [KernelCI 与 0-day](0867_Linux_Dev_KernelCI.md)                                                                                 |

## 6 提交后

补丁进入**维护者的树 → linux-next → 下个合并窗口进入主线**。可在 `git log --author` 或
`lore.kernel.org` 看到记录。贡献统计、署名出现在 Git 历史里。

## 常见新手错误

  - 补丁基于过旧的树（先 `git pull`，针对**子系统树的最新分支**）。
  - 在 Windows/HTML 邮件客户端发补丁（自动换行/缩进被破坏）。
  - 一个补丁改动太多；补丁系列没有 cover letter（`git format-patch --cover-letter`）。
  - 没跑 checkpatch / 编译未通过。
  - 邮件不抄送列表或抄送错误维护者。
  - 冗余修改（只改空白、命名偏好）。
  - **不要发垃圾补丁**（机械/AI 生成而未验证的修改）。

## 学习建议

先读
`Documentation/process/{1.Intro,submitting-patches,coding-style}.rst`，见
[内核文档阅读方法](0702_Linux_Kernel_ReadDocs.md)；跟随一个子系统邮件列表；环境搭建见
[驱动开发环境搭建](0800_Driver_Dev_Environment.md)、学习路线 [Linux
驱动学习路线](0801_Driver_Dev_Learning.md)。

## Reference

  - [Your first kernel patch
    (KernelNewbies)](https://kernelnewbies.org/FirstKernelPatch)
  - [内核文档
    submitting-patches](https://docs.kernel.org/process/submitting-patches.html)
