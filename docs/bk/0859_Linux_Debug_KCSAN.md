-----

| Title     | Linux Debug KCSAN                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:54Z`                               |
| Updated @ | `2026-12-07T03:42:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/859) |

-----

# KCSAN 数据竞争检测

**KCSAN（Kernel Concurrency Sanitizer，5.8+）** 动态检测内核中的**数据竞争（data
race）**：两个并发访问同一内存位置，**至少一个是写**，且**没有同步（锁、原子、`READ_ONCE/WRITE_ONCE`）**。数据竞争会引发**撕裂读写、编译器优化引发的意外行为**，见
[内核内存模型 LKMM](0764_Linux_Kernel_LKMM.md)。

## 工作原理（观察点）

``` mermaid
flowchart TD
    A["编译器插桩 每个普通内存访问前 调用 __tsan_read write"] --> B["KCSAN 随机选择一部分 访问 设置 软观察点 记录 地址 大小 读写"]
    B --> C["短暂延迟 udelay 等待 其他 CPU 访问同一位置"]
    C --> D{"期间 观察点 被其他 CPU 的 冲突访问 触发"}
    D -->|是 且 未同步| E["报告 data race 两个访问的 调用栈"]
    D -->|否| F["延迟结束 检查值是否被改变 值变化 也报告"]
```

图中：KCSAN
是**基于采样的**——不是每个访问都监控，只对随机采样的访问设置**观察点并延迟**一小段时间，等待并发访问"撞上"；因此**开销可控**，但需要**长时间运行/大量测试**才能发现竞争。

## 启用与报告

``` bash
# CONFIG_KCSAN=y（需要 GCC 11+/Clang 11+ 的 -fsanitize=thread 支持），调试内核专用
cat /sys/kernel/debug/kcsan                        # 统计与控制
echo on|off > /sys/kernel/debug/kcsan
echo 'blacklist=...' ... 
# 启动参数：kcsan.early_enable=1 kcsan.skip_watch=4000 kcsan.udelay_task=80 kcsan.udelay_interrupt=20 kcsan.report_once_per_...
dmesg | grep -A30 'BUG: KCSAN'
```

报告示例：

``` text
BUG: KCSAN: data-race in foo_update / foo_read

write to 0xffff9d4c8a2b3010 of 4 bytes by task 123 on cpu 1:
 foo_update+0x32/0x60  drivers/foo.c:88
read to 0xffff9d4c8a2b3010 of 4 bytes by task 456 on cpu 3:
 foo_read+0x1a/0x40    drivers/foo.c:52
value changed: 0x00000001 -> 0x00000002
```

给出**读/写双方的调用栈与源码行**及值变化，直接定位竞争变量。

## 修复策略

| 情形            | 修复                                                                                |
| ------------- | --------------------------------------------------------------------------------- |
| 确实需要同步        | 加锁（spinlock/mutex），见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)                    |
| 只是统计/提示值，容忍竞争 | 用 `READ_ONCE()`/`WRITE_ONCE()`（标注并发访问意图，避免撕裂/重复读），或 `data_race(x)` 宏**显式声明故意的竞争** |
| 标志位、计数        | `atomic_t`/`atomic_long_t`、`refcount_t`、`bitops`                                  |
| 发布-消费         | `smp_store_release()`/`smp_load_acquire()`                                        |
| 读多写少          | [RCU](0408_Linux_Kernel_Sync_RCU.md)、[seqlock](0762_Linux_Kernel_Seqlock.md)      |
| 并发位域          | 位域整体共享一个存储单元，不同位域同时写会竞争：拆分为独立变量                                                   |

``` c
// 之前：竞争
if (dev->flags & FLAG_BUSY) ...;                   // 读
dev->flags |= FLAG_BUSY;                           // 读改写
// 之后
if (READ_ONCE(dev->flags) & FLAG_BUSY) ...;
set_bit(FLAG_BUSY_BIT, &dev->flags);               // 原子位操作
// 故意的竞争（debug 统计）
stats->count = data_race(stats->count + 1);
```

## 为什么 plain access 也危险

编译器可以对**无标注**的共享变量：**合并访问、重复读取、拆成多次写（撕裂）、把写提前/延后、删除"看起来无用"的读**。因此"在 x86
上测试没问题"不代表安全，见 [内核内存模型 LKMM](0764_Linux_Kernel_LKMM.md)。

## 与其他工具对比

| 工具                           | 检测                 | 特点                                                           |
| ---------------------------- | ------------------ | ------------------------------------------------------------ |
| **KCSAN**                    | 数据竞争               | 基于采样，低开销，**不要求行为已发生错误**                                      |
| **lockdep**（`PROVE_LOCKING`） | **锁顺序/死锁**，不检测数据竞争 | 见 [死锁与 lockdep](0410_Linux_Kernel_Sync_Lockdep.md)           |
| **KASAN**                    | 越界、UAF             | 见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)              |
| **KMSAN**                    | 未初始化内存使用           | Clang                                                        |
| ThreadSanitizer（TSan，用户态）    | 用户态数据竞争            | 同思路，见 [Valgrind 与 sanitizer 入门](0552_Tools_Dev_Sanitizer.md) |
| syzkaller                    | 模糊测试，常结合 KCSAN     | 见 [syzkaller 模糊测试](0861_Linux_Debug_Syzkaller.md)            |

## 使用建议

1.  在**测试/CI 内核**中开启，配合压力测试（`stress-ng`、kselftest、syzkaller）。
2.  先修**可能导致真实 bug** 的（指针/复杂状态、指针发布），再处理"良性"统计竞争（加
    `data_race`/`READ_ONCE`）。
3.  避免滥用 `data_race()` 掩盖真实问题——它只标注"我知道这里竞争且无害"。
4.  重编译需要较新编译器；开启后**内核更慢**（约 2–3 倍），内存增加。
5.  KCSAN 存在**误报**（已通过其他机制同步但工具不知，如特殊内存屏障）；用 `ASSERT_EXCLUSIVE_WRITER()`
    等宏注释并发假设。

## Reference

  - [内核文档 KCSAN](https://docs.kernel.org/dev-tools/kcsan.html)
  - [LKMM
    tools/memory-model](https://github.com/torvalds/linux/tree/master/tools/memory-model)
