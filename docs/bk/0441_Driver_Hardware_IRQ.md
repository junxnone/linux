-----

| Title     | Driver Hardware IRQ                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:50Z`                               |
| Updated @ | `2026-11-30T03:16:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/441) |

-----

# 中断处理

设备完成一件事（收到网络包、DMA 传输结束、按键按下）时，通过**中断**通知 CPU，而不是让 CPU
轮询。驱动要做的就是**注册一个中断处理函数**，并遵守其严格的限制：**快、不睡眠**。中断子系统内部（IRQ
域、软中断、tasklet、工作队列）见 [中断机制](0377_Linux_Kernel_IRQ.md)，工作队列见
[工作队列](0378_Linux_Kernel_Workqueue.md)。

## 注册中断

``` c
#include <linux/interrupt.h>

static irqreturn_t my_isr(int irq, void *dev_id)
{
    struct my_dev *dev = dev_id;
    u32 st = readl(dev->base + REG_STATUS);       // 读状态
    if (!(st & IRQ_MASK))
        return IRQ_NONE;                          // 不是我的中断（共享中断线时必须返回）
    writel(st, dev->base + REG_ACK);              // 确认/清除中断源，否则会反复触发
    schedule_work(&dev->work);                    // 耗时工作交给下半部
    return IRQ_HANDLED;
}

ret = devm_request_irq(&pdev->dev, irq, my_isr, IRQF_SHARED, "mydev", dev);   // 托管版：卸载自动 free_irq
// 非托管：request_irq(irq, my_isr, flags, "mydev", dev); ... free_irq(irq, dev);
```

| 参数/标志                                  | 含义                                                             |
| -------------------------------------- | -------------------------------------------------------------- |
| `irq`                                  | 中断号（`platform_get_irq`、`pci_irq_vector`、设备树 `interrupts` 解析得到） |
| `dev_id`                               | 传给处理函数的私有指针；**共享中断**时用它区分（`free_irq` 也要用）                      |
| `IRQF_SHARED`                          | 多个设备共享同一中断线，处理函数必须判断是否属于自己                                     |
| `IRQF_TRIGGER_RISING/FALLING/HIGH/LOW` | 边沿/电平触发（通常由设备树/ACPI 指定，无需重复）                                   |
| `IRQF_ONESHOT`                         | 线程化中断常用：硬中断处理完前保持线路屏蔽                                          |
| 返回值                                    | `IRQ_NONE`（不是我）、`IRQ_HANDLED`（处理了）、`IRQ_WAKE_THREAD`（交给线程函数）   |

表中 `IRQ_NONE` 的返回很重要：内核据此检测"没人认领"的中断风暴，并最终禁用该中断（`irq N: nobody cared`）。

## 上半部与下半部

``` mermaid
flowchart TD
    A["硬件拉起中断线"] --> B["CPU 跳到中断入口 关本地中断"]
    B --> C["上半部 hardirq：my_isr 读状态 清中断 越快越好"]
    C --> D{"还有耗时工作?"}
    D -->|"否"| E["返回"]
    D -->|"是"| F["下半部延后执行"]
    F --> G["softirq tasklet 软中断上下文 不能睡眠"]
    F --> H["workqueue 进程上下文 可睡眠 可拿互斥锁"]
    F --> I["threaded IRQ 内核线程中运行 handler 的线程部分"]
```

图中：

  - **上半部**运行在中断上下文：不能睡眠（不能
    `mutex_lock`、`kmalloc(GFP_KERNEL)`、`copy_*_user`），应当只读写寄存器、清中断源、登记后续工作，持有的锁要用
    `spin_lock_irqsave`，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。
  - **下半部**把耗时处理延后：软中断/tasklet（仍在原子上下文）适合网络包处理，见
    [NAPI](0403_Linux_Kernel_Network_NAPI.md)；**工作队列**在进程上下文，能睡眠，见
    [工作队列](0378_Linux_Kernel_Workqueue.md)；**线程化中断**最现代，直接在内核线程里运行处理函数。

## 线程化中断（推荐）

``` c
ret = devm_request_threaded_irq(dev, irq,
        my_hardirq,        // 上半部：快速判断，可为 NULL（则默认只唤醒线程）
        my_thread_fn,      // 线程函数：进程上下文，可睡眠，可用互斥锁、I2C/SPI 访问
        IRQF_ONESHOT, "mydev", priv);

static irqreturn_t my_thread_fn(int irq, void *p)
{
    mutex_lock(&priv->lock);              // 允许睡眠
    i2c_read(...);                        // 慢速总线访问，见 I2C
    mutex_unlock(&priv->lock);
    return IRQ_HANDLED;
}
```

挂在 I2C/SPI 总线后面的设备（慢速总线读状态本身要睡眠）**必须**使用线程化中断，见
[I2C](0443_Driver_Hardware_I2C.md)、[SPI](0444_Driver_Hardware_SPI.md)。PREEMPT\_RT
内核默认把大部分中断线程化，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。

## MSI / MSI-X 与中断亲和性

| 概念                  | 说明                                                                                                 |
| ------------------- | -------------------------------------------------------------------------------------------------- |
| **MSI/MSI-X**（消息中断） | PCIe 设备通过**写内存**触发中断，每个设备可有多个向量（MSI-X 最多 2048），替代共享的 INTx 线，见 [PCIe](0446_Driver_Hardware_PCIe.md) |
| 多队列网卡               | 每个收发队列一个中断向量，绑定到不同 CPU，提升并行度                                                                       |
| **中断亲和性**           | 指定中断由哪些 CPU 处理：`/proc/irq/N/smp_affinity`（掩码）、`smp_affinity_list`                                  |
| `irqbalance`        | 用户态守护进程，自动均衡中断                                                                                     |

``` c
int n = pci_alloc_irq_vectors(pdev, 1, 8, PCI_IRQ_MSIX | PCI_IRQ_MSI | PCI_IRQ_INTX);
for (i = 0; i < n; i++)
    devm_request_irq(&pdev->dev, pci_irq_vector(pdev, i), my_isr, 0, "mydev", &q[i]);
```

## 观察与调优

``` bash
cat /proc/interrupts                         # 每个 CPU 每个中断的计数（看哪个 CPU 在处理、是否不均衡）
watch -n1 'cat /proc/interrupts | grep -E "eth0|nvme"'
cat /proc/softirqs                           # 软中断统计（NET_RX NET_TX TIMER RCU ...）
echo 3 | sudo tee /proc/irq/45/smp_affinity  # 绑定到 CPU0,1（十六进制掩码）
mpstat -P ALL 1                              # %irq %soft 列，见 mpstat 文章
sudo trace-cmd record -e irq -e irq_vectors sleep 5      # 见 ftrace 文章
```

`/proc/interrupts` 里 `Rescheduling interrupts`、`TLB shootdowns`
等是核间中断（IPI），`LOC` 是本地定时器中断，见
[时钟与定时器](0379_Linux_Kernel_Clock.md)。

## 常见问题

1.  **`irq N: nobody cared (try booting with the "irqpoll"
    option)`**：中断处理函数没有清中断源或总返回 `IRQ_NONE`；内核会禁用该中断。
2.  **共享中断线上驱动 A 影响 B**：处理函数没判断 `IRQ_NONE`。
3.  **在上半部睡眠**：`BUG: scheduling while atomic`；改用线程化中断或工作队列，见
    [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。
4.  **中断全落在 CPU0**：设置亲和性或启用 `irqbalance`；网卡多队列用 RSS，见
    [网络栈](0398_Linux_Kernel_Network_SKB.md)。
5.  **中断丢失**：边沿触发的清除顺序错（先清设备再确认 irqchip）；电平触发没有清除源导致风暴。
6.  **`devm_request_irq` 后设备在 `remove` 里还在发中断**：先关设备中断再返回；`devm` 会在
    remove 之后才 `free_irq`。

## 相关文章

  - [中断机制](0377_Linux_Kernel_IRQ.md)
  - [工作队列](0378_Linux_Kernel_Workqueue.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)
