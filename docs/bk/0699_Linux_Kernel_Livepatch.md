-----

| Title     | Linux Kernel Livepatch                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:36:45Z`                               |
| Updated @ | `2026-12-06T03:36:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/699) |

-----

# livepatch 热补丁

**内核热补丁（livepatch）**
在**不重启**的情况下修复内核漏洞：把有缺陷的函数替换为新版本。服务器不能随便停机时（数据库、核心网关）常用。商业与社区产品有
Canonical Livepatch、kpatch（RHEL）、KernelCare。

## 原理

``` mermaid
flowchart LR
    A["原函数 foo"] --> B["ftrace 在函数入口预留 nop 钩子"]
    B --> C["加载 livepatch 模块 内含新 foo_new"]
    C --> D["ftrace 重定向 调用到 foo_new"]
    D --> E["一致性模型 逐任务切换 所有任务安全后完成"]
```

图中：livepatch 借助 **ftrace
的函数入口钩子**，把对旧函数的调用重定向到新函数；**一致性模型**确保每个任务只在不处于被补丁函数调用栈中时才切换，避免新旧混用。

## 使用

``` bash
# 内核需 CONFIG_LIVEPATCH=y
ls /sys/kernel/livepatch/                       # 已加载的补丁
cat /sys/kernel/livepatch/<patch>/enabled /sys/kernel/livepatch/<patch>/transition
sudo insmod livepatch-fix.ko                    # 加载补丁模块
echo 0 | sudo tee /sys/kernel/livepatch/<patch>/enabled     # 禁用并回滚
# Ubuntu
sudo pro attach <token> && sudo pro enable livepatch ; canonical-livepatch status
# RHEL
sudo kpatch list ; sudo dnf install kpatch-patch-<kernel-version>
```

## 补丁模块示例（简化）

``` c
#include <linux/livepatch.h>
static int livepatch_cmdline_proc_show(struct seq_file *m, void *v) {
    seq_printf(m, "%s\n", "this has been live patched");
    return 0;
}
static struct klp_func funcs[] = {{ .old_name = "cmdline_proc_show", .new_func = livepatch_cmdline_proc_show }, {}};
static struct klp_object objs[] = {{ /* vmlinux */ .funcs = funcs }, {}};
static struct klp_patch patch = { .mod = THIS_MODULE, .objs = objs };
static int __init lp_init(void) { return klp_enable_patch(&patch); }
module_init(lp_init); MODULE_LICENSE("GPL"); MODULE_INFO(livepatch, "Y");
```

## 限制

| 限制        | 说明                                          |
| --------- | ------------------------------------------- |
| 只能替换函数    | 不能改数据结构布局（需 shadow 变量等手段）                   |
| 不是所有补丁都适合 | 涉及初始化、内联函数、结构体修改的补丁难做                       |
| 过渡时间      | 睡眠任务（如长期 `sleep` 的内核线程）可能阻碍完成，需 `signal` 唤醒 |
| 累积补丁      | 需定期重启，补丁栈不可无限叠加                             |
| 调试        | 栈回溯可能含补丁函数，工具需要识别                           |

## 与重启更新的取舍

| 项目 | 重启升级 | livepatch         |
| -- | ---- | ----------------- |
| 停机 | 需要   | 无                 |
| 范围 | 完整更新 | 仅关键安全修复           |
| 运维 | 简单   | 需要订阅/验证，并**定期重启** |

热补丁属于临时措施，仍应在维护窗口更新内核，见 [内核升级](0073_Tools_OS_KernelUpgrade.md)。

## Reference

  - [内核文档 livepatch](https://docs.kernel.org/livepatch/livepatch.html)
