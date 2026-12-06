-----

| Title     | Linux Driver KernelTimer                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:28Z`                               |
| Updated @ | `2026-12-06T04:08:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/807) |

-----

# 内核定时器

驱动常需要"**N 毫秒后做某事**"或**周期任务**。内核有三类定时机制：**传统定时器（timer\_list，jiffies
精度）**、**高精度定时器（hrtimer，纳秒）**、**延迟工作（delayed\_work）**。选择取决于精度和上下文。时钟基础见
[时钟与定时器](0379_Linux_Kernel_Clock.md)、[hrtimer](0380_Linux_Kernel_hrtimer.md)。

## 对比

| 类型                           | 精度                                               | 回调上下文                    | 适用              |
| ---------------------------- | ------------------------------------------------ | ------------------------ | --------------- |
| **`timer_list`**             | jiffies（`1/HZ`，通常 1–10ms，**低精度**，timer wheel 级联） | **软中断**（不可睡眠）            | 超时、看门狗、重试，大量定时器 |
| **`hrtimer`**                | **纳秒**（红黑树，由 clockevent 硬件到期）                    | 硬中断或软中断                  | 精确周期、音视频、控制     |
| **`delayed_work`**           | jiffies                                          | **进程上下文**（workqueue，可睡眠） | 需要睡眠/较重处理的延迟任务  |
| `msleep/usleep_range/ndelay` | —                                                | 睡眠或忙等（当前上下文）             | 简单延时，见下         |

## timer\_list

``` c
#include <linux/timer.h>
static struct timer_list my_timer;
static void my_timer_fn(struct timer_list *t) {           // 新 API：参数是 timer_list 指针
    struct my_dev *d = from_timer(d, t, timer);            // container_of 的包装
    /* 软中断上下文：不可睡眠，不能用 mutex/GFP_KERNEL */
    mod_timer(&d->timer, jiffies + msecs_to_jiffies(500)); // 周期：重新设置
}
timer_setup(&d->timer, my_timer_fn, 0);
mod_timer(&d->timer, jiffies + msecs_to_jiffies(500));     // 启动/修改（500ms 后）
del_timer_sync(&d->timer);                                 // 删除并等待回调结束（remove 时必须，6.x 更名 timer_delete_sync）
```

要点：回调**可能在不同 CPU 并发**；`del_timer_sync` 不能在回调里或持有回调要的锁时调用（会死锁）；精度受
`CONFIG_HZ`（250Hz = 4ms）影响；`timer_list` 已为\*\*到期延后（slack）\*\*合并唤醒省电。

## hrtimer

``` c
#include <linux/hrtimer.h>
static struct hrtimer ht;
static enum hrtimer_restart ht_fn(struct hrtimer *t) {
    /* 默认硬中断上下文（HRTIMER_MODE_*_HARD）或软中断；不可睡眠，尽量快 */
    hrtimer_forward_now(t, ms_to_ktime(1));               // 周期：向前推 1ms
    return HRTIMER_RESTART;                                // 或 HRTIMER_NORESTART
}
hrtimer_init(&ht, CLOCK_MONOTONIC, HRTIMER_MODE_REL);
ht.function = ht_fn;
hrtimer_start(&ht, ms_to_ktime(1), HRTIMER_MODE_REL);
hrtimer_cancel(&ht);                                       // 等待回调结束
```

新接口：`hrtimer_setup()`（6.13+）、`hrtimer_start_range_ns(..., slack)` 允许合并。

## delayed\_work

``` c
static struct delayed_work dwork;
static void dwork_fn(struct work_struct *w) {             // 进程上下文：可睡眠，可用 mutex
    struct my_dev *d = container_of(to_delayed_work(w), struct my_dev, dwork);
    mutex_lock(&d->lock); /* ... */ mutex_unlock(&d->lock);
    schedule_delayed_work(&d->dwork, HZ);                  // 周期
}
INIT_DELAYED_WORK(&dwork, dwork_fn);
schedule_delayed_work(&dwork, msecs_to_jiffies(100));
cancel_delayed_work_sync(&dwork);                          // remove 时
```

见 [tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md)。

## 延时函数

| 函数                            | 说明                                               |
| ----------------------------- | ------------------------------------------------ |
| `ndelay/udelay/mdelay`        | **忙等**，可在原子上下文，短延时（`udelay` ≤ 几十 µs；`mdelay` 避免） |
| `usleep_range(min, max)`      | **睡眠** 微秒级，推荐（给调度器合并窗口），进程上下文，≥10µs              |
| `msleep/msleep_interruptible` | 睡眠毫秒（粗）                                          |
| `fsleep(us)`                  | 按长度自动选择最合适的睡眠函数                                  |
| `schedule_timeout()`          | 低级，需自己设置状态                                       |

## 选择流程

``` mermaid
flowchart TD
    A["需要延时或周期"] --> B{"回调中要睡眠 或 调用可睡眠 API"}
    B -->|是| C["delayed_work 或 kthread"]
    B -->|否| D{"需要亚毫秒或精确周期"}
    D -->|是| E["hrtimer"]
    D -->|否| F["timer_list 超时 重试类"]
    A --> G{"只是简单延时 当前上下文"}
    G -->|可睡眠| H["usleep_range msleep"]
    G -->|原子上下文 短| I["udelay ndelay"]
```

图中：按"能否睡眠、精度要求"选择；在原子上下文不要用 `msleep`。

## 常见问题

| 问题               | 说明                                                                        |
| ---------------- | ------------------------------------------------------------------------- |
| 模块卸载后定时器仍触发 → 崩溃 | `remove` 里必须 `del_timer_sync`/`hrtimer_cancel`/`cancel_delayed_work_sync` |
| 在回调里睡眠           | `BUG: scheduling while atomic`                                            |
| 精度不够             | `HZ` 低；改用 hrtimer                                                         |
| 定时器风暴/功耗         | 合并（slack）、避免过短周期，见 [NO\_HZ 无滴答](0726_Linux_Kernel_NOHZ.md)                |
| 自删除与重启竞态         | 使用 `*_sync` 变体；在 `remove` 先标记停止标志                                         |

``` bash
sudo cat /proc/timer_list | head -50
sudo cat /proc/timer_stats 2>/dev/null     # 旧；用 ftrace：timer:timer_start/expire_entry
sudo trace-cmd record -e timer -e hrtimer sleep 3
```

## Reference

  - [内核文档 timers](https://docs.kernel.org/timers/index.html)
  - [hrtimers](https://docs.kernel.org/timers/hrtimers.html)
