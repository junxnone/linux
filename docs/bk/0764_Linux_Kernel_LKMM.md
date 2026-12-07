-----

| Title     | Linux Kernel LKMM                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:54Z`                               |
| Updated @ | `2026-12-07T03:52:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/764) |

-----

# 内核内存模型 LKMM

多核下，编译器与 CPU 都会**重排**内存访问以提升性能。**LKMM（Linux Kernel Memory Model）**
规定了内核代码**在什么条件下能保证访问顺序与可见性**，并用形式化工具（`herd7`）验证。理解它才能写对**无锁代码、RCU、内存屏障**。底层硬件问题见
[原子操作与内存屏障](https://junxnone.github.io/xwiki/#/0409_Hardware_CPU_Atomics)。

## 为什么会重排

``` mermaid
flowchart LR
    A["源码顺序 x=1 然后 y=1"] --> B["编译器优化 可能交换 或 合并 或 删除"]
    B --> C["CPU 乱序执行 与 store buffer 其他核先看到 y=1"]
    C --> D["另一核 看到 y==1 却 读到 x==0"]
```

图中：**两层**重排——编译器（用 `READ_ONCE/WRITE_ONCE`、`barrier()` 限制）与 CPU 的 store
buffer/乱序（用内存屏障限制）。单线程语义不变，**多线程观察到的顺序可能不同**。

## 基本原语

| 原语                                   | 作用                                                     |
| ------------------------------------ | ------------------------------------------------------ |
| `READ_ONCE(x)` / `WRITE_ONCE(x, v)`  | 保证**一次访问**，防止编译器撕裂/合并/重复读取；**不提供 CPU 层顺序**             |
| `smp_mb()`                           | 全屏障：之前的读写都先于之后的读写                                      |
| `smp_rmb()` / `smp_wmb()`            | 读屏障 / 写屏障                                              |
| `smp_store_release(&p, v)`           | **释放**写：之前的访问不会被重排到它之后                                 |
| `smp_load_acquire(&p)`               | **获取**读：之后的访问不会重排到它之前                                  |
| `smp_mb__before/after_atomic()`      | 弥补不带顺序的原子操作                                            |
| `barrier()`                          | 仅编译器屏障                                                 |
| `atomic_*`、`cmpxchg`                 | 原子 RMW，有 `_relaxed/_acquire/_release` 变体；有返回值的默认**全序** |
| `rcu_dereference/rcu_assign_pointer` | RCU 的依赖/发布语义，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)    |

## 经典模式：消息传递（MP）

``` c
// 生产者
data = 42;                                  // 普通写
smp_store_release(&flag, 1);                // 发布：保证 data 写入先对其他 CPU 可见
// 消费者
if (smp_load_acquire(&flag))                // 获取：看到 flag==1
    BUG_ON(data != 42);                      // 一定成立
```

没有 release/acquire（只用普通访问）时，消费者可能看到 `flag==1` 而 `data` 仍是旧值（弱序架构如
ARM/POWER 上真实发生；x86 的 TSO 恰好不重排 store-store，会"碰巧正确"，**不要依赖**）。

## 各架构强弱

| 架构                     | 内存序         | 说明                                |
| ---------------------- | ----------- | --------------------------------- |
| x86-64                 | **TSO**（较强） | 只允许 store→load 重排（store buffer）   |
| ARM64 / POWER / RISC-V | **弱序**      | 多种重排，必须显式屏障                       |
| Alpha                  | 最弱（含依赖重排）   | LKMM 的"最弱"基准，催生 `READ_ONCE` 的依赖屏障 |

LKMM 的目标：**为所有架构提供统一、可移植的保证**；在 x86 上测试通过不代表正确。

## 数据竞争

LKMM 把**未被
`READ_ONCE/WRITE_ONCE`/锁/原子保护的并发访问**视为**数据竞争**（未定义行为级别的问题：撕裂、重复读、优化破坏）。

``` bash
# 内核有 KCSAN 动态检测数据竞争，见 [KCSAN 数据竞争检测](0859_Linux_Debug_KCSAN.md)
# 注释故意允许的竞争：data_race(x)
```

## 形式化验证（litmus test）

`tools/memory-model/` 下用 **herd7 + cat 模型**验证小例子：

``` text
C MP+poonceonces
{}
P0(int *x, int *y) { WRITE_ONCE(*x, 1); WRITE_ONCE(*y, 1); }
P1(int *x, int *y) { int r0, r1; r0 = READ_ONCE(*y); r1 = READ_ONCE(*x); }
exists (1:r0=1 /\ 1:r1=0)
```

``` bash
cd tools/memory-model && herd7 -conf linux-kernel.cfg litmus-tests/MP+poonceonces.litmus
# Sometimes ← 存在 r0=1 且 r1=0 的执行，说明需要 release/acquire
```

## 实践规则

1.  **优先用锁/RCU/原子 API**，不要手写屏障。
2.  共享变量访问至少用 `READ_ONCE/WRITE_ONCE`。
3.  发布-消费用 `smp_store_release/smp_load_acquire`。
4.  自旋锁/互斥锁的 acquire/release 已提供顺序，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。
5.  每个屏障都配注释说明**与哪个屏障配对**。
6.  用 KCSAN、lockdep、litmus 验证，见 [死锁与
    lockdep](0410_Linux_Kernel_Sync_Lockdep.md)。

## Reference

  - [内核文档
    memory-barriers.txt](https://docs.kernel.org/core-api/wrappers/memory-barriers.html)
  - [tools/memory-model](https://github.com/torvalds/linux/tree/master/tools/memory-model)
