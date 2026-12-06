-----

| Title     | Linux Kernel BPFMaps                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:00:29Z`                               |
| Updated @ | `2026-12-06T04:00:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/783) |

-----

# bpf map 与 helper

eBPF 程序**没有全局可写内存**（栈只有 512 字节），它们通过 **map** 保存状态、与用户态和其他程序交换数据，通过
**helper 函数/kfunc** 调用内核提供的受控能力。这两者是 eBPF 编程的核心。验证规则见 [eBPF
verifier](0782_Linux_Kernel_BPFVerifier.md)。

## map 类型

| 类型                                                           | 说明                                                              | 典型用途                                                              |
| ------------------------------------------------------------ | --------------------------------------------------------------- | ----------------------------------------------------------------- |
| `BPF_MAP_TYPE_HASH`                                          | 哈希表，任意 key                                                      | 连接跟踪、按 PID 统计                                                     |
| `ARRAY`                                                      | 固定长度数组，key 为索引（零初始化）                                            | 配置、计数                                                             |
| `PERCPU_HASH` / `PERCPU_ARRAY`                               | **每 CPU 一份**值，更新无竞争，见 [per-CPU 变量](0763_Linux_Kernel_PerCPU.md) | 高频计数                                                              |
| `LRU_HASH`                                                   | 满了自动淘汰最久未用                                                      | 缓存、流表                                                             |
| `LPM_TRIE`                                                   | 最长前缀匹配                                                          | 路由、IP 黑名单                                                         |
| `RINGBUF`（5.8+）                                              | 多生产者单消费者的**共享环形缓冲**                                             | 向用户态高效传事件（替代 perf buffer），见 [无锁队列](0766_Linux_Kernel_LockFree.md) |
| `PERF_EVENT_ARRAY`                                           | 把事件写入 perf ring buffer（每 CPU）                                   | 旧事件传输                                                             |
| `STACK_TRACE`                                                | 保存调用栈（`bpf_get_stackid`）                                        | 火焰图                                                               |
| `PROG_ARRAY`                                                 | 存放程序 fd，**尾调用**                                                 | 拆分程序                                                              |
| `DEVMAP`/`CPUMAP`/`XSKMAP`                                   | XDP 重定向目标                                                       | 见 [XDP 入门](0665_Linux_Perf_XDP.md)                                |
| `SOCKMAP`/`SOCKHASH`                                         | 保存 socket，用于 sk\_msg/sk\_skb 重定向                                | 代理加速                                                              |
| `CGROUP_STORAGE`、`TASK_STORAGE`、`SK_STORAGE`、`INODE_STORAGE` | 附着于对象的**本地存储**                                                  | 每任务/连接状态，生命周期随对象                                                  |
| `BLOOM_FILTER`、`ARENA`（6.9+）、`QUEUE`/`STACK`                 | 其他结构                                                            |                                                                   |

``` c
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 10240);
    __type(key, __u32);       // pid
    __type(value, __u64);     // 计数
} counts SEC(".maps");

SEC("tracepoint/syscalls/sys_enter_openat")
int on_open(void *ctx) {
    __u32 pid = bpf_get_current_pid_tgid() >> 32;
    __u64 *v = bpf_map_lookup_elem(&counts, &pid);
    if (v) __sync_fetch_and_add(v, 1);
    else { __u64 one = 1; bpf_map_update_elem(&counts, &pid, &one, BPF_ANY); }
    return 0;
}
```

## 用户态访问 map

``` bash
sudo bpftool map list
sudo bpftool map dump id 12
sudo bpftool map lookup id 12 key 0x34 0x12 0 0
sudo bpftool map update id 12 key hex ... value hex ...
sudo bpftool map pin id 12 /sys/fs/bpf/counts       # 钉住到 bpffs，持久共享
sudo ls /sys/fs/bpf
```

用户态库（libbpf）：`bpf_map_lookup_elem(fd, &k,
&v)`、`bpf_map_update_elem`、`bpf_map_get_next_key` 遍历。map 通过 **fd**
引用，跨程序共享可靠 pinning 或 map-in-map（`ARRAY_OF_MAPS`、`HASH_OF_MAPS`）。

## 内存与并发

| 点       | 说明                                                                                                                    |
| ------- | --------------------------------------------------------------------------------------------------------------------- |
| 预分配     | 默认预分配所有元素（`BPF_F_NO_PREALLOC` 可延迟），内存 = `max_entries × (key+value)`，计入 memcg，见 [memcg 实现](0740_Linux_Kernel_Memcg.md) |
| 并发更新    | 同一元素用原子操作 `__sync_fetch_and_add` 或 `bpf_spin_lock`；**per-CPU map 无需锁**                                                |
| 哈希碰撞与并发 | 桶锁；高并发写热点 key 会竞争                                                                                                     |
| RCU     | 查找返回的指针由 RCU 保护，程序结束前有效                                                                                               |

## helper 函数

``` mermaid
flowchart LR
    A["eBPF 程序"] -->|call helper id| B["内核 helper 实现 受控 受 verifier 参数检查"]
    B --> C["读 map 取时间 取 PID 读用户 内核内存 发包 输出事件"]
```

图中：BPF 程序不能直接调用任意内核函数，只能调用 **helper**（稳定 UAPI）或 **kfunc**（BTF
标注的内核函数，**不稳定**）；verifier 按函数原型检查参数类型。

| 类别    | 常用 helper                                                                                                |
| ----- | -------------------------------------------------------------------------------------------------------- |
| map   | `bpf_map_lookup_elem`、`update_elem`、`delete_elem`、`bpf_map_push/pop_elem`                                |
| 上下文信息 | `bpf_get_current_pid_tgid`、`_comm`、`_uid_gid`、`_task_btf`、`bpf_ktime_get_ns`、`bpf_get_smp_processor_id`  |
| 读内存   | `bpf_probe_read_kernel/_user(_str)`、`bpf_copy_from_user`                                                 |
| 输出    | `bpf_printk`（`trace_pipe`，仅调试）、`bpf_perf_event_output`、`bpf_ringbuf_reserve/submit`                      |
| 栈     | `bpf_get_stackid`、`bpf_get_stack`                                                                        |
| 网络    | `bpf_skb_load_bytes`、`bpf_redirect(_map)`、`bpf_xdp_adjust_head/tail`、`bpf_csum_diff`、`bpf_sk_lookup_tcp` |
| 同步/定时 | `bpf_spin_lock`、`bpf_timer`、`bpf_loop`                                                                   |
| 尾调用   | `bpf_tail_call`                                                                                          |

**可用 helper 取决于程序类型**：`kprobe`/`tracepoint` 能 `probe_read`，`XDP` 能
`adjust_head`，`cgroup_skb` 不能。

``` bash
sudo bpftool feature probe kernel | grep -E 'helper|map_type'     # 当前内核支持什么
man bpf-helpers                                                    # 完整列表
```

## kfunc 与 BTF

kfunc 是内核导出、用 BTF 描述的函数（如
`bpf_task_acquire`、`scx_bpf_dsq_insert`、`bpf_rcu_read_lock`），**无 ABI
稳定保证**，更灵活，需要 BTF，见 [BTF 与
CO-RE](0778_Linux_Kernel_BTFCORE.md)；sched\_ext、HID-BPF、TCP 拥塞控制
`struct_ops` 都依赖它。

## 使用建议

  - 统计型：用 **per-CPU map**，用户态合并，避免锁竞争。
  - 向用户态传事件：**RINGBUF** 优于 `perf buffer`（有序、跨 CPU 共享、无需每 CPU 一个缓冲）。
  - 为 key 设计小而稳定的结构；避免 `max_entries` 过大。
  - 调试输出别在生产用 `bpf_printk`。
  - 监控 map 占用，防止满后更新失败（`-E2BIG`）；LRU 用于不可控的 key 空间。

## Reference

  - [内核文档 BPF maps](https://docs.kernel.org/bpf/maps.html)
  - `man bpf`、`man bpf-helpers`
