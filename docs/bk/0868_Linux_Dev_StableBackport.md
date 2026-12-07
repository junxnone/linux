-----

| Title     | Linux Dev StableBackport                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:44Z`                               |
| Updated @ | `2026-12-07T03:44:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/868) |

-----

# 稳定版回移流程

Linux 内核的**稳定树（stable）**持续接收**已在主线修复的 bug
与安全问题**，使\*\*长期支持版本（LTS）\*\*和发行版内核获得修复。\*\*回移（backport）\*\*指把主线的修复补丁移植到旧版本分支。规则与背景见
[内核发布节奏与稳定版回移](0701_Linux_Kernel_ReleaseCycle.md)。

## 总体流程

``` mermaid
flowchart TD
    A["主线 修复补丁 带 Fixes 与 Cc stable 标签"] --> B["合入 Linus 的主线树"]
    B --> C["stable 团队 收集 带 stable 标记 或 被自动选中的补丁 stable-queue"]
    C --> D["对各 stable 分支 6.12.y 6.6.y 5.15.y 尝试 cherry-pick"]
    D --> E{"能干净应用"}
    E -->|是| F["发 -rc 评审 邮件 测试 者 回复 Tested-by"]
    E -->|否 冲突| G["发邮件通知 作者 提供 手工回移 补丁 stable 6.6 版"]
    F --> H["发布 6.6.y 点版本"]
    G --> F
```

图中：**主线先修**（upstream first），再由稳定版团队**批量选择、应用、发
-rc、发布**；冲突时需要补丁作者**手工适配旧版本**。

## 作者：如何让补丁进 stable

``` text
commit message：
    subsystem: fix use-after-free in foo_remove

    描述问题、影响、修复方式。

    Fixes: 1234567890ab ("foo: add async teardown")
    Cc: stable@vger.kernel.org      # 或 Cc: <stable@vger.kernel.org> # v5.10+（指定最早版本）
    Reported-by: ...
    Signed-off-by: ...
```

| 标签                                            | 说明                                                |
| --------------------------------------------- | ------------------------------------------------- |
| `Fixes: <sha> ("subject")`                    | **指明引入 bug 的提交**；稳定团队据此知道**从哪个版本起**需要修复（也被自动工具使用） |
| `Cc: stable@vger.kernel.org`                  | 显式请求回移                                            |
| `# v5.10+`/`# 6.1.x: 4a2b3c5d`                | 指定适用版本，或依赖其他前置补丁的 SHA                             |
| `Cc: stable@vger.kernel.org # needs 4a2b3c5d` | 依赖先决补丁                                            |
| **不要**只发给 stable                              | 必须先进入主线（"upstream first"）                         |

**稳定版规则（Documentation/process/stable-kernel-rules）**：已在主线合入；解决**真实问题**（崩溃、数据损坏、安全、死锁、构建失败、硬件功能）；**小**（通常
≤ 100 行改动）、**明显正确**、经过测试；**不包含新特性/大重构/微优化**。

## 手工回移（冲突时）

``` bash
git clone https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git ; cd linux
git checkout -b backport linux-6.6.y
git cherry-pick -x <mainline-sha>               # -x 在提交信息里加 "(cherry picked from commit ...)"
# 冲突：解决后 git cherry-pick --continue；必要时先 pick 依赖补丁
git log --oneline -1 ; git commit --amend       # 提交信息首行加 "[ Upstream commit <sha> ]"，如需调整说明解释差异
make olddefconfig && make -j$(nproc)            # 编译并实际测试
scripts/checkpatch.pl -g HEAD
git format-patch -1 -o out/ --subject-prefix='PATCH 6.6.y'
git send-email --to stable@vger.kernel.org --cc linux-foo@vger.kernel.org out/0001-*.patch
```

提交信息格式：

``` text
[ Upstream commit 4a2b3c5d6e7f ]       ← 完整 SHA

原提交说明...

[ 6.6 backport: 适配 foo_alloc() 在旧版本的签名 ]    ← 说明与主线的差异
Signed-off-by: 回移者 <you@example.com>
```

## 查找某修复在哪些版本

``` bash
git tag --contains <sha> | head                              # 包含该提交的 tag（从 vX.Y 到 vX.Y.Z）
git describe --contains <sha>
git log --oneline --grep='Fixes: <short-sha>' origin/master  # 谁修了这个 bug
git log -1 --format=%B <sha> | grep -E 'Fixes|Cc: stable'
```

发行版（Ubuntu/RHEL）常**择取**更多补丁，并有**自己的回移团队**；LTS 内核生命周期见 kernel.org
Releases。

## 使用者视角

| 需求          | 做法                                                                                           |
| ----------- | -------------------------------------------------------------------------------------------- |
| 获取安全修复      | 使用 LTS/发行版内核，跟随点版本（6.6.y）更新，见 [内核升级](0073_Tools_OS_KernelUpgrade.md)                         |
| 某 CVE 是否已修复 | 查 CVE 对应主线提交 → `git tag --contains` / 发行版 changelog，见 [CVE 与补丁管理](0913_Security_CVEPatch.md) |
| 不能重启        | [livepatch 热补丁](0699_Linux_Kernel_Livepatch.md)                                              |
| 自维护旧内核分支    | 订阅 `stable-commits` 列表，定期合并 `linux-6.6.y`                                                    |

## 注意

  - **回移不是越多越好**：每个回移都有回归风险；稳定团队大量使用 AI/规则（`AUTOSEL`）筛选，维护者可回复 `NAK` 阻止。
  - 旧版本 API 不同（见 [内核 API
    稳定性与兼容](0802_Driver_Dev_APIStability.md)），要真正**在旧树上编译测试**。
  - CVE 分配现在由内核 CNA 针对已修复提交批量分配，不依赖是否标 `Cc: stable`。
  - 邮件细节见 [MAINTAINERS 与 b4](0865_Linux_Dev_MaintainersB4.md)；CI 验证见
    [KernelCI 与 0-day](0867_Linux_Dev_KernelCI.md)。

## Reference

  - [内核文档
    stable-kernel-rules](https://docs.kernel.org/process/stable-kernel-rules.html)
  - [Stable
    树](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git)
