-----

| Title     | Linux Practice KernelInterviewQA                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:01Z`                               |
| Updated @ | `2026-12-07T03:35:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/944) |

-----

# 内核面试题

面向 Linux 内核/驱动/系统开发岗位的常见问题与回答要点，基础题见 [Linux
面试题](0943_Linux_Practice_InterviewQA.md)。

## 进程与调度

| 问题              | 要点                                               |
| --------------- | ------------------------------------------------ |
| `fork` 的写时复制    | 页表复制，页标记只读，写时触发缺页再拷贝                             |
| CFS / EEVDF 的思想 | 按虚拟运行时间公平分配，红黑树选最小 vruntime；新内核使用 EEVDF          |
| 进程状态            | R、S、D、T、Z；D 状态不可中断，常见于等待 IO                      |
| 实时调度            | `SCHED_FIFO`/`SCHED_RR`，优先级 1\~99；PREEMPT\_RT 补丁 |
| 上下文切换开销         | 寄存器、页表（TLB）、缓存失效                                 |

## 内存

  - 虚拟内存：页表多级映射、TLB、缺页异常（主缺页/次缺页）。
  - slab/slub 分配器用于小对象；伙伴系统管理页。
  - 内存回收：kswapd、直接回收、swap、OOM killer；`vm.swappiness`。
  - `mmap` 与 `read` 的区别：mmap 避免一次拷贝，按缺页加载。

## 中断与同步

| 机制        | 场景                                            |
| --------- | --------------------------------------------- |
| 自旋锁       | 短临界区、中断上下文，不能睡眠                               |
| 互斥锁 mutex | 可睡眠上下文                                        |
| RCU       | 读多写少，读者无锁                                     |
| 原子操作/内存屏障 | 无锁计数、顺序保证                                     |
| 上半部/下半部   | 中断处理拆分：softirq、tasklet、workqueue、threaded IRQ |

## 驱动与模块

  - 字符设备注册：`alloc_chrdev_region` + `cdev_add`；`file_operations`。
  - 设备树 `compatible` 与驱动 `of_match_table` 匹配。
  - 用户态与内核态数据拷贝：`copy_to_user`/`copy_from_user`。
  - 模块加载：`insmod`/`modprobe`，`module_init`，依赖 `depmod`。

## 调试

`printk`/`dmesg`、`ftrace`、`perf`、`kdump + crash`、`eBPF/bpftrace`、`gdb +
QEMU`、`addr2line` 定位 Oops。

## Reference

  - 《Linux 内核设计与实现》、《深入理解 Linux 内核》
