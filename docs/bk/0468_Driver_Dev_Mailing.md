-----

| Title     | Driver Dev Mailing                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:48Z`                               |
| Updated @ | `2026-11-30T03:38:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/468) |

-----

# 邮件列表与 send-email

Linux 内核的协作发生在**邮件列表**上：补丁以**纯文本邮件**发送，评审以**行内回复**进行，所有历史公开存档在
**lore.kernel.org**。这看似老派，却保证了**可追溯、可搜索、不依赖任何平台**。本文介绍如何找到正确的收件人、配置 `git
send-email`、发送补丁、回复评审，以及用 `b4` 简化流程。补丁生成见 [git
与补丁](0467_Driver_Dev_Patch.md)。

## 邮件流程

``` mermaid
flowchart LR
    A["git format-patch 生成补丁邮件"] --> B["get_maintainer.pl 找收件人 与 列表"]
    B --> C["git send-email 经 SMTP 发出"]
    C --> D["维护者 与 评审者 邮箱"]
    C --> E["邮件列表 vger.kernel.org 或 lists.infradead.org"]
    E --> F["lore.kernel.org 公开存档"]
    D -->|"行内回复 评审意见"| E
    E -->|"v2 v3 迭代"| C
```

图中：

  - 补丁邮件发给**维护者（To）**和**相关邮件列表（Cc）**；所有人都能在列表上看到并评审，之后在
    **lore.kernel.org** 永久存档（可用 Message-ID 引用）。
  - 评审意见以**回复邮件、行内引用**的形式出现；作者根据意见修改后发新版本（v2、v3…）。

## 找到收件人

``` bash
./scripts/get_maintainer.pl 0001-mydrv-fix.patch
# Alice Maintainer <alice@kernel.org> (maintainer:MYDRV DRIVER)
# Bob Reviewer <bob@example.com> (reviewer:MYDRV DRIVER)
# linux-kernel@vger.kernel.org (open list)
./scripts/get_maintainer.pl --nogit --nogit-fallback --no-rolestats outgoing/*.patch     # 精简
./scripts/get_maintainer.pl -f drivers/misc/mydrv.c            # 按文件查询
```

`MAINTAINERS` 文件按子系统列出：维护者（M:）、列表（L:）、树（T:）、状态（S:）。**永远发给
`get_maintainer.pl` 给出的完整人员和列表**，并抄送 `linux-kernel@vger.kernel.org`。

## 配置 git send-email

``` bash
sudo apt install git-email                    # Debian/Ubuntu 需要单独安装
git config --global sendemail.smtpServer smtp.example.com
git config --global sendemail.smtpServerPort 587
git config --global sendemail.smtpEncryption tls
git config --global sendemail.smtpUser you@example.com
# 密码用凭据助手或应用专用密码，不要写进配置文件
git config --global sendemail.from "Your Name <you@example.com>"
git config --global sendemail.confirm always        # 发送前总是确认
```

Gmail/Outlook 常需**应用专用密码**或 OAuth；公司邮箱要避免页脚免责声明与 HTML 自动转换（会破坏补丁）。`git
send-email` 直接用 SMTP，不会改写补丁格式，所以优于邮件客户端复制粘贴。

对于不便使用 SMTP 的人：

  - **`b4 send`**：通过 `b4` 的 **web endpoint** 发送，无需配置自己的 SMTP（需注册）；
  - **`git imap-send`**：把补丁放入 IMAP 草稿箱，再用客户端发出。

## 发送补丁

``` bash
# 先发到自己试一遍，确认格式
git send-email --to you@example.com outgoing/*.patch

# 正式发送
git send-email \
    --to "alice@kernel.org" --to "linux-mydrv@vger.kernel.org" \
    --cc "bob@example.com" --cc "linux-kernel@vger.kernel.org" \
    outgoing/*.patch

# 使用 get_maintainer 自动生成收件人
git send-email --cc-cmd './scripts/get_maintainer.pl --norolestats' --to linux-mydrv@vger.kernel.org outgoing/*.patch

# 系列补丁：封面信与线程
git send-email --thread --cover-letter origin/master..HEAD
# 作为回复发送新版本（保持线程）：
git send-email --in-reply-to='<message-id-of-v1-cover@example.com>' outgoing/v2-*.patch
```

| 规则      | 说明                                                                       |
| ------- | ------------------------------------------------------------------------ |
| **纯文本** | 绝不发 HTML 邮件；列表会拒收。检查邮件客户端设置                                              |
| 主题格式    | `[PATCH]`、`[PATCH v2 3/7]`、`[RFC PATCH]`（征求意见）、`[PATCH net-next]`（指定目标树） |
| 封面信     | 系列补丁（≥ 2 个）用 `0/N` 封面信说明整体目的与变更                                          |
| 线程      | 补丁 1…N 作为封面信的回复，使收件人能整体查看                                                |
| 先自己发一遍  | 发给自己验证缩进、换行、编码无损；再用 `git am` 应用测试                                        |
| 大小限制    | 单封邮件 \> 100 KB 会被列表拒绝或过滤，拆分补丁                                            |

## 回复评审意见

邮件评审使用**行内回复（inline reply，底部回复）**，不要顶部回复（top-posting）：

``` text
> + if (!dev)
> +     return -EINVAL;

Should this be -ENODEV? The caller treats -EINVAL as a bad argument.

> + mutex_lock(&dev->lock);

Right, I'll switch to guard(mutex) in v2.
```

要点：

  - 只引用**相关片段**，在其**下方**回复；删除无关的引用；
  - 对每个意见逐条回应：同意（"Will fix"）或说明不改的原因；
  - 语气**礼貌、聚焦技术**；评审者也是志愿者；不要在列表上争论风格偏好；
  - 邮件客户端：`mutt`、`neomutt`、`aerc`、`Thunderbird`（纯文本模式）、`Gmail`（需切换纯文本模式并关闭自动换行，很麻烦）。

## 使用 lore 与 b4

**lore.kernel.org** 存档所有列表邮件，可搜索与通过 Message-ID 引用（`Link:
https://lore.kernel.org/r/<message-id>`）。

``` bash
sudo apt install b4                           # 或 pip install b4
b4 am 20240101123456.12345-1-alice@example.com       # 下载某补丁系列，生成可 git am 的 mbox，并自动收集 Reviewed-by 等标签
git am ./20240101_alice_fix_foo.mbx
b4 mbox <message-id>                          # 下载整个讨论串
b4 shazam <message-id>                        # 下载并直接应用
b4 prep -n my-feature ; b4 prep --edit-cover  # 管理自己的系列：封面信、版本迭代
b4 prep --auto-to-cc ; b4 send --dry-run ; b4 send     # 自动生成收件人并发送
b4 prep --compare-to v1                        # 与上一版比较（range-diff）
```

`b4 prep` + `b4 send` 管理**版本迭代**、自动收集标签、通过 web
发送，是现代内核贡献者常用的流程。搜索：`https://lore.kernel.org/all/?q=mydrv`，或订阅列表的特定主题（`lei
q`）。

## 邮件礼仪

| 建议                   | 说明                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------- |
| **行内回复，不要 top-post** | 与上面一致                                                                                   |
| 一封邮件一个主题             | 不要混杂不相关的问题                                                                              |
| 不要重复轰炸               | 补丁 1–2 周无回应再礼貌 ping（`[PATCH v2 RESEND]` 仅在没改动时用）                                        |
| **不发附件**             | 补丁必须是内嵌文本                                                                               |
| 签名                   | 不加冗长的公司免责声明（列表上会很烦）                                                                     |
| 披露 AI 辅助             | 遵循内核最新的 AI 辅助贡献指引，对提交内容负全责（DCO）                                                         |
| 行为准则                 | 遵守 Code of Conduct（`Documentation/process/code-of-conduct.rst`）                         |
| 安全问题                 | **不要**公开发到列表：发给 `security@kernel.org`，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md) |

## 常见问题

1.  **邮件被列表拒收**：HTML 格式、大小、列表订阅政策；改纯文本；查看退信原因。
2.  **补丁被邮件客户端改坏（tab 变空格）**：用 `git send-email`；先发给自己用 `git am` 验证。
3.  **收件人太多不知道发谁**：`get_maintainer.pl` 为准；不确定时发
    `linux-kernel@vger.kernel.org`。
4.  **回复很久都没人理**：维护者忙，或补丁没有被注意；礼貌地 ping，提供测试结果与背景。
5.  **如何测试自己发的补丁能应用**：`b4 am` 下载自己的系列到干净树 `git am` 验证。
6.  **想看某个补丁的最终状态**：`git log` 搜标题；`lore` 上看 "applied" 回复；子系统树的 `-next`
    分支，见 [git 与补丁](0467_Driver_Dev_Patch.md)。

## 相关文章

  - [git 与补丁](0467_Driver_Dev_Patch.md)
  - [代码风格 checkpatch](0466_Driver_Dev_CodeStyle.md)
  - [kselftest](0469_Driver_Dev_kselftest.md)
  - [oops 与 panic 分析](0462_Driver_Debug_Oops.md)
