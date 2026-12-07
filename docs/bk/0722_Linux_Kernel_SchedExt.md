-----

| Title     | Linux Kernel SchedExt                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:44:23Z`                               |
| Updated @ | `2026-12-07T03:54:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/722) |

-----

# sched\_ext 可扩展调度

**sched\_ext（SCX，Linux 6.12+）** 允许用 **eBPF
程序实现调度策略**，可在运行时加载/替换，不需要重新编译内核；出错时自动回退到默认调度器（EEVDF）。便于**实验新算法、针对特定负载定制调度**（游戏、低延迟、数据中心）。

## 架构

``` mermaid
flowchart LR
    A["用户态 加载 BPF 调度器 scx_rusty scx_lavd"] --> B["sched_ext 框架 sched_class 位于 CFS 之下 之上"]
    B --> C["BPF 回调 select_cpu enqueue dispatch running stopping"]
    C --> D["分发队列 DSQ 本地 全局 自定义"]
    D --> E["CPU 取任务运行"]
    B -.异常 卡死 超时.-> F["自动 退回 默认调度器"]
```

图中：sched\_ext 是一个新的**调度类**；BPF 程序实现回调，决定任务选哪个
CPU、入哪个队列、何时分发；**watchdog** 发现任务长时间得不到调度就卸载 BPF
调度器，保证系统安全。

## 使用

``` bash
uname -r                                       # 需要 6.12+ 且 CONFIG_SCHED_CLASS_EXT=y
cat /sys/kernel/sched_ext/state                # disabled / enabled
git clone https://github.com/sched-ext/scx && cd scx && cargo build --release
sudo ./target/release/scx_rusty                # 加载一个调度器（Ctrl-C 卸载）
sudo scx_lavd --autopower
cat /sys/kernel/sched_ext/root/ops             # 当前调度器名称
# 部分发行版提供：scx-scheds 包与 scx.service
```

## 现有调度器示例

| 调度器                       | 特点                         |
| ------------------------- | -------------------------- |
| `scx_simple`              | 最小示例（全局 FIFO / 加权 vtime）   |
| `scx_rusty`               | 多域负载均衡，用户态 Rust 配合         |
| `scx_lavd`                | 低延迟，针对交互与游戏（Steam Deck 方向） |
| `scx_layered`             | 按任务特征分层，数据中心混合部署（Meta）     |
| `scx_bpfland`、`scx_flash` | 交互优先                       |

## 编写调度器（BPF 回调骨架）

``` c
#include <scx/common.bpf.h>
s32 BPF_STRUCT_OPS(my_select_cpu, struct task_struct *p, s32 prev_cpu, u64 wake_flags) {
    bool idle;
    s32 cpu = scx_bpf_select_cpu_dfl(p, prev_cpu, wake_flags, &idle);
    if (idle) scx_bpf_dsq_insert(p, SCX_DSQ_LOCAL, SCX_SLICE_DFL, 0);   // 直接派到本地队列
    return cpu;
}
void BPF_STRUCT_OPS(my_enqueue, struct task_struct *p, u64 enq_flags) {
    scx_bpf_dsq_insert(p, SHARED_DSQ, SCX_SLICE_DFL, enq_flags);
}
void BPF_STRUCT_OPS(my_dispatch, s32 cpu, struct task_struct *prev) {
    scx_bpf_dsq_move_to_local(SHARED_DSQ);
}
SCX_OPS_DEFINE(my_ops, .select_cpu = (void *)my_select_cpu, .enqueue = (void *)my_enqueue, .dispatch = (void *)my_dispatch, .name = "my");
```

## 价值与限制

  - **价值**：迭代快（改 BPF 重载即可）、可按应用优化（A/B 测试）、安全回退、不用内核补丁。
  - **限制**：需较新内核；BPF verifier 限制复杂度（见 [eBPF
    verifier](0782_Linux_Kernel_BPFVerifier.md)）；性能不一定超过默认调度器；与
    cgroup、RT、deadline 类交互有边界。
  - 调试：`bpftool prog`、`/sys/kernel/debug/sched/ext/`、`scx_stats`。

## 相关

默认调度器见 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)，实时类见 [实时调度 FIFO RR
DEADLINE](0373_Linux_Kernel_Sched_RealTime.md)；eBPF 概念见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## Reference

  - [内核文档 sched-ext](https://docs.kernel.org/scheduler/sched-ext.html)
  - [sched-ext/scx](https://github.com/sched-ext/scx)
