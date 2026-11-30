-----

| Title     | Driver Debug KASAN                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:32Z`                               |
| Updated @ | `2026-11-30T03:38:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/465) |

-----

# KASAN 与 lockdep

内核里最难查的两类
bug：**内存错误**（越界、释放后使用、未初始化）与**并发错误**（死锁、数据竞争）。它们常常**平时不触发**，一旦触发就是随机崩溃。内核提供了一组**调试检测器**，在开发/测试内核上开启，把潜在问题**提前、精确地**暴露出来：**KASAN**
检测内存错误，**lockdep** 检测锁使用错误，还有 **KCSAN**、**UBSAN**、**kmemleak** 等。崩溃分析见
[oops 与 panic 分析](0462_Driver_Debug_Oops.md)，锁基础见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[死锁](0352_Linux_Debug_Deadlock.md)。

## 工具一览

| 工具                                        | 检测内容                                                            | 配置项                     | 开销                |
| ----------------------------------------- | --------------------------------------------------------------- | ----------------------- | ----------------- |
| **KASAN**                                 | 越界访问（堆/栈/全局）、释放后使用                                              | `CONFIG_KASAN`          | 内存 ×2~~3，速度 ×2~~3 |
| **KFENCE**                                | 采样式堆错误检测，**低开销可用于生产**                                           | `CONFIG_KFENCE`         | 极低                |
| **lockdep**                               | 锁顺序死锁、递归、中断上下文误用，见 [lockdep](0410_Linux_Kernel_Sync_Lockdep.md) | `CONFIG_PROVE_LOCKING`  | 速度 ×1.5\~3        |
| **KCSAN**                                 | 数据竞争（缺少同步的并发访问）                                                 | `CONFIG_KCSAN`          | 较大                |
| **UBSAN**                                 | 未定义行为：整数溢出、数组越界、对齐                                              | `CONFIG_UBSAN`          | 小                 |
| **kmemleak**                              | 内存泄漏（未释放且无引用的对象）                                                | `CONFIG_DEBUG_KMEMLEAK` | 中                 |
| `CONFIG_DEBUG_ATOMIC_SLEEP`               | 在原子上下文调用会睡眠的函数                                                  | 同名                      | 小                 |
| `CONFIG_SLUB_DEBUG` / `slub_debug=FZPU`   | slab 红区、毒化、释放后写                                                 | 启动参数                    | 中                 |
| `CONFIG_DEBUG_PAGEALLOC` / `init_on_free` | 页级释放后使用                                                         | 同名                      | 中                 |
| `CONFIG_KMSAN`                            | 未初始化内存使用（clang）                                                 | `CONFIG_KMSAN`          | 很大                |

表中"开销"是典型倍数，因此这些选项用在**开发与 CI 测试内核**，不用于生产（KFENCE、UBSAN 部分选项例外）。

## KASAN：内存错误检测

KASAN（Kernel Address Sanitizer）用\*\*影子内存（shadow memory）\*\*记录每 8
字节内存的可访问状态；编译器给每次内存访问插入检查：

``` mermaid
flowchart LR
    A["访问地址 addr"] --> B["影子地址 = addr 右移 3 位 加偏移"]
    B --> C{"影子字节 表示 可访问?"}
    C -->|"是"| D["正常访问"]
    C -->|"否 越界 或 已释放 红区 或 释放标记"| E["打印 KASAN 报告 并 可 panic"]
```

图中：每 8 字节内存对应 1 字节影子状态（0 表示全部可访问，部分值表示只有前 N
字节可访问，负值表示红区/已释放）；编译器在每次读写前检查影子字节，分配/释放时更新它，所以能精确发现**越界**与**释放后使用**。

典型报告：

``` text
==================================================================
BUG: KASAN: slab-use-after-free in my_read+0x7a/0x120 [mydrv]
Read of size 8 at addr ffff888123456780 by task cat/1234

CPU: 1 PID: 1234 Comm: cat Tainted: G  OE  6.8.0 #1
Call Trace:
 dump_stack_lvl+0x...
 print_report+0x...
 kasan_report+0x...
 my_read+0x7a/0x120 [mydrv]               ← 出错访问的位置
 vfs_read+0x...

Allocated by task 1230:
 kasan_save_stack ... __kasan_kmalloc ...
 my_probe+0x55/0x200 [mydrv]               ← 分配者

Freed by task 1231:
 kasan_save_free_info ... kfree+0x...
 my_remove+0x30/0x80 [mydrv]               ← 释放者

The buggy address belongs to the object at ffff888123456780 which belongs to the cache kmalloc-128 of size 128
...
==================================================================
```

报告三段式：**出错位置**、**谁分配了这个对象**、**谁释放了它**——对 use-after-free 一目了然：上例是
`remove` 释放了设备结构，`read` 仍在使用，需要引用计数或同步，见
[file\_operations](0429_Driver_Char_FileOperations.md) 的生命周期问题。

| 报告类型                           | 含义             |
| ------------------------------ | -------------- |
| `slab-out-of-bounds`           | 堆越界（读/写超出分配大小） |
| `slab-use-after-free`          | 释放后使用          |
| `stack-out-of-bounds`          | 栈数组越界          |
| `global-out-of-bounds`         | 全局变量越界         |
| `use-after-scope`              | 离开作用域后使用栈变量    |
| `double-free` / `invalid-free` | 重复释放/释放非法指针    |

### 开启与使用

``` bash
# 内核配置（见 内核配置）
./scripts/config -e KASAN -e KASAN_GENERIC -e KASAN_INLINE -e STACKTRACE -e SLUB_DEBUG
make olddefconfig && make -j$(nproc)
# 启动参数：kasan_multi_shot（报告后继续，而不是只报第一个）  panic_on_warn=1（遇错 panic，CI 常用）
dmesg -T | grep -A40 'BUG: KASAN'          # 见 dmesg 文章
```

变体：**Generic
KASAN**（全架构，开销大）、**SW\_TAGS**（ARM64，基于地址标签，开销小）、**HW\_TAGS**（ARM64
MTE，硬件加速，可用于生产测试）。结合 [QEMU 调试内核](0464_Driver_Debug_QEMU.md)
跑测试套件（kselftest，见
[kselftest](0469_Driver_Dev_kselftest.md)）是最常见的使用方式。

## lockdep：锁依赖验证

lockdep 在运行时**记录锁的获取顺序**构建依赖图，**即使死锁实际没发生，只要检测到有可能形成环就报警**：

``` mermaid
flowchart LR
    A["线程 1 先 lock A 再 lock B"] --> C["lockdep 记录 A 到 B 依赖"]
    B["线程 2 先 lock B 再 lock A"] --> D["lockdep 发现 B 到 A 与 A 到 B 成环"]
    C --> D
    D --> E["打印 possible circular locking dependency detected"]
```

图中：只要**在任何时刻**两条路径分别建立了 A→B 与 B→A
的顺序，就能报告潜在死锁，**不需要真的撞上**，因此测试几次就能发现平时极难复现的死锁。

典型报告：

``` text
======================================================
WARNING: possible circular locking dependency detected
6.8.0 #1 Tainted: G           OE
------------------------------------------------------
cat/1234 is trying to acquire lock:
ffff8881... (&dev->lock){+.+.}-{3:3}, at: my_read+0x...
but task is already holding lock:
ffff8881... (&dev->cfg_lock){+.+.}-{3:3}, at: my_ioctl+0x...
which lock already depends on the new lock.
the existing dependency chain (in reverse order) is:
-> #1 (&dev->cfg_lock){+.+.}: ...
-> #0 (&dev->lock){+.+.}: ...
 Possible unsafe locking scenario:
       CPU0                    CPU1
       ----                    ----
  lock(&dev->cfg_lock);
                               lock(&dev->lock);
                               lock(&dev->cfg_lock);
  lock(&dev->lock);
 *** DEADLOCK ***
```

报告中的 **"Possible unsafe locking scenario"** 把两个 CPU 的交错画出来；`{+.+.}`
是锁的使用状态（在哪些上下文被使用）。

lockdep 能发现：

| 类别                | 说明                               |
| ----------------- | -------------------------------- |
| **AB-BA 死锁**      | 两把锁获取顺序不一致                       |
| **递归加锁**          | 同一线程重复持有非递归锁                     |
| **IRQ 安全问题**      | 在进程上下文持有锁时未关中断，而中断处理程序也要同一把锁     |
| **睡眠在持自旋锁时**      | 与 `CONFIG_DEBUG_ATOMIC_SLEEP` 配合 |
| **未初始化的锁/释放时仍持有** | 编码错误                             |

``` bash
./scripts/config -e PROVE_LOCKING -e DEBUG_ATOMIC_SLEEP -e DEBUG_LOCK_ALLOC -e LOCK_STAT
cat /proc/lockdep_stats                    # 锁类别数量、依赖链数、是否因超限而关闭
cat /proc/lock_stat | head -30             # CONFIG_LOCK_STAT：锁竞争统计（持有时间、争用次数）
cat /proc/locks                            # 这是用户态文件锁(flock)，不是 lockdep，勿混淆，见 lsof
```

要点：lockdep **以"锁类"为单位**（同一代码位置初始化的锁共享类），对大量动态创建的锁用 `lockdep_set_class`
区分；一次报告后 lockdep 会**关闭自身**（只报一次），修复后重启再测。更多用户态死锁见
[deadlock](0352_Linux_Debug_Deadlock.md)，内核 RCU 见
[RCU](0408_Linux_Kernel_Sync_RCU.md)。

## 其他检测器速览

``` bash
# kmemleak：扫描泄漏
echo scan | sudo tee /sys/kernel/debug/kmemleak ; sudo cat /sys/kernel/debug/kmemleak     # 列出疑似泄漏的对象与分配栈
# slub_debug：启动参数针对某 cache
#   slub_debug=FZPU,kmalloc-128   （F 一致性检查 Z 红区 P 毒化 U 记录分配者）
# UBSAN：整数溢出、数组越界
dmesg | grep -i UBSAN
# KFENCE：生产可用采样检测
cat /sys/kernel/debug/kfence/stats ; echo 100 | sudo tee /sys/module/kfence/parameters/sample_interval
```

## 常见问题

1.  **KASAN 太慢/内存不足**：只在测试内核使用；ARM64 用 SW\_TAGS/HW\_TAGS；生产用 KFENCE，见
    [OOM](0390_Linux_Kernel_Memory_OOMKiller.md) 避免被 OOM。
2.  **lockdep 报警但代码"看起来没问题"**：它基于**可能性**；检查两个路径是否真能并发（如初始化阶段单线程可忽略，但仍建议用
    `lockdep_set_subclass` 或 `mutex_lock_nested` 明确）。
3.  **误报**：嵌套同类锁（如树的父子节点锁）用 `mutex_lock_nested(&lock,
    SINGLE_DEPTH_NESTING)`；不要简单"关掉 lockdep"。
4.  **lockdep 报 `MAX_LOCKDEP_ENTRIES too low`**：锁类/链太多，调大
    `CONFIG_LOCKDEP_*_BITS`。
5.  **性能测试要关吗**：是，测性能的内核必须关闭所有调试检测器（`CONFIG_DEBUG_*`），见
    [基准测试](0336_Tools_Benchmark_Notes.md)。
6.  **用户态也有类似工具**：ASAN/TSAN（gcc/clang `-fsanitize`）、Valgrind，见
    [valgrind](0319_Tools_valgrind.md)。

## 相关文章

  - [oops 与 panic 分析](0462_Driver_Debug_Oops.md)
  - [lockdep](0410_Linux_Kernel_Sync_Lockdep.md)
  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
  - [kselftest](0469_Driver_Dev_kselftest.md)
