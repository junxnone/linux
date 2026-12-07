-----

| Title     | Linux Debug kmemleak                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:47Z`                               |
| Updated @ | `2026-12-07T03:43:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/858) |

-----

# kmemleak

**kmemleak** 是内核的**内存泄漏检测器**：跟踪所有 `kmalloc/vmalloc/kmem_cache_alloc`
分配，周期性扫描内存（类似**垃圾收集器的标记**），**找不到任何指针指向的已分配块**即报告为**疑似泄漏**。适合发现**驱动泄漏**。用户态泄漏见
[valgrind](0319_Tools_valgrind.md)。

## 启用与使用

``` bash
# 内核配置：CONFIG_DEBUG_KMEMLEAK=y（会增加开销，仅调试内核）；启动参数 kmemleak=on
sudo mount -t debugfs none /sys/kernel/debug 2>/dev/null
echo scan | sudo tee /sys/kernel/debug/kmemleak               # 触发一次扫描
sudo cat /sys/kernel/debug/kmemleak                           # 列出疑似泄漏
echo clear | sudo tee /sys/kernel/debug/kmemleak              # 清除当前报告（把已报告的标记为已知）
echo scan=30 | sudo tee /sys/kernel/debug/kmemleak            # 每 30 秒自动扫描（0 关闭）
echo off | sudo tee /sys/kernel/debug/kmemleak                # 停用（不可再启用）
```

报告示例：

``` text
unreferenced object 0xffff9d4c8a2b3000 (size 128):
  comm "insmod", pid 2345, jiffies 4294937296 (age 213.512s)
  hex dump (first 32 bytes):
    00 00 00 00 00 00 00 00 ...
  backtrace:
    [<0000000012345678>] kmem_cache_alloc_trace+0x19b/0x2b0
    [<00000000abcdef01>] mydrv_probe+0x42/0x180 [mydrv]
    [<...>] platform_probe+0x3f/0x90
```

**backtrace 指明分配位置**（函数+偏移），用 `addr2line`/`gdb` 或 [内核 oops
速读](0690_Linux_Debug_OopsRead.md) 的方法转源码行。

## 原理

``` mermaid
flowchart TD
    A["分配器 kmalloc 钩子 记录 地址 大小 调用栈 到 对象树"] --> B["扫描 把 内核数据 与 栈 各 CPU 当作根集合"]
    B --> C["按字大小 扫描 内存 寻找 指向 已跟踪对象的 指针 标记可达"]
    C --> D["未被标记的对象 仍然存在 超过 min_age 的 报告为 unreferenced 疑似泄漏"]
```

图中：这是**保守式可达性分析**：只要某处内存里**有一个看起来像指针的值**指向对象，就认为可达。因此有**误报**（对象只被硬件/通过偏移/XOR
引用）和**漏报**（泄漏的对象仍被其他泄漏对象引用，或内存里恰好有同值的整数）。

## 使用技巧

| 场景          | 做法                                                                                                  |
| ----------- | --------------------------------------------------------------------------------------------------- |
| 驱动加载/卸载泄漏测试 | `insmod → 使用 → rmmod`，再 `echo scan > kmemleak`，等待 5–10 秒（有最小年龄 `min_object_age`，默认约 5 秒后才报告）后 `cat` |
| 多次扫描确认      | **连续扫描两次以上仍报告才可信**（对象可能暂时在寄存器/栈里）                                                                   |
| 误报标注        | 对不被指针引用的合法块用 `kmemleak_not_leak(ptr)`、`kmemleak_ignore(ptr)`、`kmemleak_no_scan(ptr)`                |
| 启动阶段        | `kmemleak=on`，早期分配先缓存在 `early_log`；`CONFIG_DEBUG_KMEMLEAK_MEM_POOL_SIZE`                            |
| 与 slab 调试配合 | `slub_debug=U`（用户跟踪）、KASAN（越界/UAF），见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)                  |
| 测试自动化       | kselftest、`syzkaller` 运行后检查 kmemleak，见 [syzkaller 模糊测试](0861_Linux_Debug_Syzkaller.md)              |

``` bash
# 典型泄漏测试脚本
sudo insmod leaky.ko ; sudo rmmod leaky ; sleep 6
echo scan | sudo tee /sys/kernel/debug/kmemleak ; sleep 6 ; echo scan | sudo tee /sys/kernel/debug/kmemleak
sudo cat /sys/kernel/debug/kmemleak | grep -A12 'unreferenced' | head -40
```

## 常见泄漏模式（驱动）

| 模式           | 说明                                                                                            |
| ------------ | --------------------------------------------------------------------------------------------- |
| 错误路径漏释放      | `probe` 里多个 `goto err`，忘了释放某一项 → 用 [devres 托管资源](0814_Linux_Driver_devres.md)                 |
| `remove` 未释放 | 动态分配的缓冲、`workqueue`、`kthread`，见 [kthread 内核线程](0805_Linux_Driver_Kthread.md)                  |
| 引用计数泄漏       | `kobject_get/put`、`dev_hold`、`get_device`、`of_node_get` 未对应 put（kmemleak 抓不到，用 `refcount` 调试） |
| 缓存/链表无限增长    | 不是"unreferenced"，而是"仍被引用但无用"：kmemleak **无法发现**，用 `slabtop`、`/proc/slabinfo` 观察                |
| 用户触发的分配      | 每次 ioctl 分配未释放                                                                                |

## 对比

| 工具                                         | 能发现                                                              |
| ------------------------------------------ | ---------------------------------------------------------------- |
| **kmemleak**                               | 无引用的泄漏（"丢了指针"）                                                   |
| `slabtop`、`/proc/slabinfo`、`/proc/meminfo` | 内存持续增长（含"有引用的泄漏"），见 [slabtop](0317_Tools_OS_slabtop.md)          |
| KASAN                                      | 越界、UAF，**不**查泄漏（见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)） |
| `page_owner`                               | 页分配者与堆栈，找页级泄漏（`page_owner=on`，`/sys/kernel/debug/page_owner`）    |
| `memleak`（BCC）                             | eBPF 在线跟踪，见 [内存泄漏案例](0693_Linux_Perf_CaseMemLeak.md)             |
| `CONFIG_DEBUG_OBJECTS`                     | 对象生命周期                                                           |

## 开销与限制

  - 内存与 CPU 开销显著（每分配一个元数据结构，扫描耗时），**不要在生产内核启用**。
  - 扫描期间可能占用 CPU 与锁，`echo scan` 同步；
  - 只管理内核堆（slab、vmalloc、per-CPU），不管页分配器直接分配的页（`alloc_pages` 需
    `kmemleak_alloc`）。
  - 与 `kmalloc` 大块可能漏记（大块直接来自页分配器，`kmemleak_alloc_phys`）。

## Reference

  - [内核文档 kmemleak](https://docs.kernel.org/dev-tools/kmemleak.html)
