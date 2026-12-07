-----

| Title     | Linux Kernel ReleaseCycle                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:36:59Z`                               |
| Updated @ | `2026-12-07T03:53:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/701) |

-----

# 内核发布节奏与稳定版回移

Linux 内核由 Linus Torvalds 主线（mainline）发布，约 **9–10
周**一个版本；之后由稳定版维护者长期回移（backport）修复。理解发布节奏能让你选对内核版本、预期补丁周期。

## 一个版本周期

``` mermaid
flowchart LR
    A["合并窗口 2 周 合入大量新特性"] --> B["rc1 之后 只接受修复 每周发 rc"]
    B --> C["rc2 rc3 ... rc7 约 7 到 8 周"]
    C --> D["正式发布 6.x"]
    D --> E["稳定版 6.x.y 持续 修复 回移"]
    D --> A2["下一个合并窗口"]
```

图中：合并窗口结束发 `rc1`，之后每周一个 rc，修 bug 不加特性，约 7–8 个 rc 后发布；发布当天下一个合并窗口开启。

## 分支类型

| 类型                | 说明                        | 维护期                            |
| ----------------- | ------------------------- | ------------------------------ |
| mainline          | Linus 的主线，`6.x-rcN` / 6.x | 到下个版本发布                        |
| stable            | 6.x.y，bug/安全修复回移          | 约 3 个月后 EOL（至下两个版本发布）          |
| **longterm（LTS）** | 每年最后一个版本，如 6.6、6.12       | 2–6 年（见 kernel.org Releases 页） |
| linux-next        | 下一窗口待合入的集成树               |                                |
| 发行版内核             | 在 stable/LTS 上打自家补丁       | 随发行版（Ubuntu HWE、RHEL 10 年）     |

``` bash
uname -r                                        # 6.5.0-21-generic
curl -s https://www.kernel.org/finger_banner
```

版本号：`主.次.补丁`，如 `6.6.30`：`6.6` 来自主线，`.30` 是第 30 个 stable 更新。

## 稳定版回移规则

补丁要进 stable 必须：

1.  **已在主线合入**（upstream first）。
2.  是**修复**：真实 bug、安全问题、回归，**不收新特性**，改动小（\< 100 行量级）。
3.  在补丁 changelog 中标记：

<!-- end list -->

``` text
Cc: stable@vger.kernel.org     # 通知稳定版维护者
Fixes: 1234567890ab ("subsystem: introduced bug")    # 指明引入问题的提交
```

稳定版团队（Greg Kroah-Hartman、Sasha Levin）把标记的补丁加入 `stable-queue`，发 `-rc`
供测试，通常每周更新。回移流程见 [稳定版回移流程](0868_Linux_Dev_StableBackport.md)。

## 选择内核版本

| 场景       | 建议                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------- |
| 服务器 / 生产 | **LTS** 或发行版内核，及时跟进 stable 小版本                                                                    |
| 新硬件支持    | 较新主线 / 发行版 HWE 内核                                                                                 |
| 嵌入式长期产品  | LTS（Yocto、Buildroot 常用）或 CIP 超长期（SLTS 10 年）                                                       |
| 做内核开发    | 跟随 mainline/linux-next                                                                            |
| 安全合规     | 保证补丁及时更新，见 [内核升级](0073_Tools_OS_KernelUpgrade.md)、[livepatch 热补丁](0699_Linux_Kernel_Livepatch.md) |

## 补丁跟踪

``` bash
git clone https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
git log --oneline v6.6.29..v6.6.30 | head
git tag -l 'v6.6.*' | tail -3
git describe --contains <commit>           # 补丁最早进入哪个版本
```

CVE 与版本对应见 [CVE 与补丁管理](0913_Security_CVEPatch.md)；内核社区流程见 [邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。

## Reference

  - [kernel.org Releases](https://www.kernel.org/category/releases.html)
  - [内核文档
    stable-kernel-rules](https://docs.kernel.org/process/stable-kernel-rules.html)
