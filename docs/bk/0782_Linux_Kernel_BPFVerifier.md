-----

| Title     | Linux Kernel BPFVerifier                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:00:22Z`                               |
| Updated @ | `2026-12-06T04:00:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/782) |

-----

# eBPF verifier

**verifier（验证器）** 是 eBPF
的安全核心：程序加载时对字节码做**静态分析**，证明它**不会崩溃内核、不会死循环、不会越界访问内存、不会泄漏内核指针**，通过后才被
JIT 并运行。理解它的规则，才能写出"能通过验证"的 BPF 程序。eBPF 基础见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 验证内容

| 检查            | 含义                                                                       |
| ------------- | ------------------------------------------------------------------------ |
| **控制流图（CFG）** | 无不可达指令，无非法跳转，**有界**（无无界循环；5.3+ 允许有界循环，`bpf_loop` 辅助）                     |
| **指令数上限**     | 复杂度上限：特权加载 100 万条已验证指令（旧内核 4096 指令/32K 状态）                               |
| **寄存器类型跟踪**   | 每个寄存器的类型与取值范围（如 `PTR_TO_CTX`、`PTR_TO_MAP_VALUE`、`SCALAR`、`PTR_TO_STACK`） |
| **内存访问边界**    | 通过指针读写前必须证明在**合法范围**内（需先做边界检查 `if (ptr + n > end) return`）               |
| **未初始化读**     | 栈/寄存器读前必须已初始化                                                            |
| **空指针**       | `bpf_map_lookup_elem` 返回的 `PTR_TO_MAP_VALUE_OR_NULL` 必须先判空才能解引用          |
| **函数调用**      | 只能调用允许的 helper/kfunc，参数类型严格匹配                                            |
| **权限与指针泄漏**   | 非特权程序不得把内核指针存到 map 或返回给用户态                                               |
| **栈使用**       | 最大 512 字节                                                                |
| **引用/锁管理**    | 获取的引用（`bpf_sk_lookup`、spin lock）必须在所有路径释放                                |

## 验证过程

``` mermaid
flowchart TD
    A["字节码 加载 bpf 系统调用"] --> B["第一遍 DAG 检查 无环 无不可达指令 跳转合法"]
    B --> C["第二遍 路径探索 从入口 模拟执行 每条指令更新 寄存器状态 类型 与 值范围"]
    C --> D["遇分支 两条路径都探索 并 状态剪枝 已见过更宽松的状态则剪掉"]
    D --> E{"所有路径 安全"}
    E -->|是| F["JIT 编译 安装"]
    E -->|否| G["拒绝 并返回 verifier 日志"]
```

图中：验证器**符号化地模拟每条路径**，记录每个寄存器可能的取值区间；遇到分支就探索两个方向，用**状态剪枝**避免路径爆炸；任一路径不安全即拒绝。

## 典型报错与对策

``` text
R1 invalid mem access 'scalar'
```

| 错误                                                                                | 原因与修复                                                                          |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `invalid mem access 'map_value_or_null'`                                          | 没判空：`if (!val) return 0;`                                                      |
| `R2 min value is outside of the allowed memory range` / `unbounded memory access` | 数组下标/长度未被**证明有界**：先 `if (idx >= N) return`、用 `& mask`、或 `bpf_probe_read` 带固定上限 |
| `invalid access to packet, off=... size=...`                                      | 网络包数据指针需与 `data_end` 比较（见 [XDP 入门](0665_Linux_Perf_XDP.md) 示例）                 |
| `back-edge from insn X to Y` / `infinite loop detected`                           | 循环不能证明有界；用 `#pragma unroll`、`bpf_loop`、`bpf_for` 或限制次数                         |
| `program is too large` / `BPF program is too complex`                             | 超 1M 指令或状态；拆分（尾调用、子程序）、降低分支、减少内联展开                                             |
| `invalid indirect read from stack`                                                | 栈缓冲未完整初始化；`char buf[64] = {};`                                                 |
| `unreachable insn`                                                                | 编译器优化出的死代码；通常调整 `-O2` 或写法                                                      |
| `Unknown func` / `helper call is not allowed`                                     | 该程序类型不允许此 helper，见 bpf map 与 helper                                            |
| `Caller passes invalid args into func#N`                                          | 子函数参数类型不匹配                                                                     |

获取详细日志：

``` bash
sudo bpftool prog load prog.o /sys/fs/bpf/p 2>&1 | tail -40
# libbpf：LIBBPF_OPTS(bpf_object_open_opts, .kernel_log_level = 1)；或 libbpf_set_print 打印
sudo bpftool -d prog load prog.o /sys/fs/bpf/p                      # -d 显示 verifier 日志
sudo bpftool prog dump xlated id N ; sudo bpftool prog dump jited id N
```

## 写出可通过验证的程序

``` c
SEC("xdp")
int xdp_prog(struct xdp_md *ctx) {
    void *data = (void *)(long)ctx->data, *end = (void *)(long)ctx->data_end;
    struct ethhdr *eth = data;
    if ((void *)(eth + 1) > end) return XDP_PASS;          // 边界检查：让验证器知道后面可访问
    __u32 key = 0;
    __u64 *val = bpf_map_lookup_elem(&cnt, &key);
    if (!val) return XDP_PASS;                              // 判空
    __sync_fetch_and_add(val, 1);
    return XDP_PASS;
}
```

经验：**先检查再用**；位宽运算/`&` 约束范围；循环用常量上界或
`bpf_loop`；避免编译器把检查优化掉（`volatile`/`barrier_var`）。

## 安全意义与历史漏洞

verifier 的**逻辑错误**会让 BPF 获得任意内核读写（多个 CVE：范围追踪错误、`ALU32` 边界错误）。因此：

  - **`kernel.unprivileged_bpf_disabled=1`**（多数发行版默认 1/2）禁止非特权加载；
  - 需要 `CAP_BPF` + `CAP_PERFMON`（5.8+）；
  - JIT 加固 `net.core.bpf_jit_harden`；常数盲化；
  - [lockdown 模式](0776_Linux_Kernel_Lockdown.md) 可限制 BPF 读内核内存。

## 其他

  - **BTF** 让 verifier 理解内核类型，支持直接指针访问，见 [BTF 与
    CO-RE](0778_Linux_Kernel_BTFCORE.md)。
  - `bpf_loop`、`bpf_for_each_map_elem`、**kfunc**、**dynptr**（6.x）等扩展让复杂程序更易通过。
  - 调度器 sched\_ext 的 BPF 程序同样受验证，见 [sched\_ext
    可扩展调度](0722_Linux_Kernel_SchedExt.md)。

## Reference

  - [内核文档 verifier](https://docs.kernel.org/bpf/verifier.html)
  - [eBPF 文档](https://ebpf.io/what-is-ebpf/)
