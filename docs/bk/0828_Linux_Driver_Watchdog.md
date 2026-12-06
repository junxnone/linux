-----

| Title     | Linux Driver Watchdog                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:10Z`                               |
| Updated @ | `2026-12-06T04:26:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/828) |

-----

# watchdog

**watchdog
驱动**为**硬件看门狗定时器**提供统一接口：系统定期"喂狗"，一旦**软件卡死不再喂**，硬件在超时后**复位整机**。嵌入式、无人值守服务器、车载必备。故障检测整体机制见
[watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md)。

## 用户态

``` bash
ls /dev/watchdog* ; cat /sys/class/watchdog/watchdog0/{identity,timeout,min_timeout,max_timeout,timeleft,status,bootstatus,nowayout}
sudo wdctl                                     # util-linux 查看
# 简单喂狗
exec 3> /dev/watchdog ; while true; do echo 1 >&3; sleep 5; done        # 关闭 fd 会"魔术关闭"（写 V 字符）或触发复位
# systemd 管理： /etc/systemd/system.conf  RuntimeWatchdogSec=30  ShutdownWatchdogSec=10min
# 服务级：unit 中 WatchdogSec=20，服务需 sd_notify(WATCHDOG=1)
sudo apt install watchdog                       # 用户态 watchdog 守护：检查负载、内存、ping、文件、进程
```

打开 `/dev/watchdog` 即**启动**看门狗；**之后必须持续写入**。**"魔术关闭"**：写入字符 `V` 再关闭 fd
才停止（除非 `nowayout`）。

## 内核驱动

``` c
static int my_start(struct watchdog_device *w) { /* 写寄存器使能并装载计数 */ return 0; }
static int my_stop(struct watchdog_device *w)  { return 0; }
static int my_ping(struct watchdog_device *w)  { /* 写喂狗寄存器 */ return 0; }
static int my_set_timeout(struct watchdog_device *w, unsigned int t) { w->timeout = t; /* 写入硬件 */ return 0; }
static const struct watchdog_ops my_wdt_ops = { .owner = THIS_MODULE, .start = my_start, .stop = my_stop, .ping = my_ping, .set_timeout = my_set_timeout };
static const struct watchdog_info my_wdt_info = { .options = WDIOF_SETTIMEOUT | WDIOF_KEEPALIVEPING | WDIOF_MAGICCLOSE, .identity = "my wdt" };
wdd->info = &my_wdt_info; wdd->ops = &my_wdt_ops; wdd->min_timeout = 1; wdd->max_timeout = 60; wdd->timeout = 30;
watchdog_set_nowayout(wdd, nowayout); watchdog_init_timeout(wdd, 0, dev);    // 读 DT timeout-sec
devm_watchdog_register_device(dev, wdd);
```

核心特性：**`WDOG_HW_RUNNING`**（启动前 bootloader
已开启看门狗，内核**接管自动喂狗**直到用户态打开）、`max_hw_heartbeat_ms`（硬件超时很短时内核
hrtimer 帮忙拉长）、`pretimeout` 预超时通知（panic/kdump，见 [kdump 与
crash](0351_Linux_Debug_kdump.md)）。

## 流程

``` mermaid
flowchart TD
    A["用户态 打开 /dev/watchdog 看门狗启动 倒计时"] --> B["守护进程 周期 ioctl WDIOC_KEEPALIVE 或 write 喂狗"]
    B --> A
    C["系统卡死 内核 panic 守护进程不再运行"] --> D["倒计时到 0"]
    D --> E["硬件 触发 复位 整机重启"]
    F["pretimeout 可选 先通知 记录现场"] -.-> D
```

图中：看门狗是**最后一道防线**——不依赖软件逻辑，由独立硬件定时器保证；超时时间必须大于最长正常"不喂狗"间隔。

## 设备树

``` dts
wdt: watchdog@10001000 { compatible = "vendor,wdt"; reg = <...>; interrupts = <...>; clocks = <&clk CLK_WDT>; timeout-sec = <30>; };
```

## 注意

| 点          | 说明                                                                               |
| ---------- | -------------------------------------------------------------------------------- |
| `nowayout` | 编译/参数 `nowayout=1`：一旦启动**无法停止**，强制保护                                             |
| 超时设置       | 喂狗周期 ≤ 超时的一半；考虑 IO 卡顿、`suspend`（睡眠时喂狗，看 `WDIOF_ALARMONLY`）                       |
| 复位原因       | `bootstatus`、`WDIOF_CARDRESET`：区分看门狗复位与正常启动，应记录日志                                |
| 多级         | SoC 看门狗 + PMIC/外部看门狗（`gpio-wdt`、`TPS3813`）                                       |
| 虚拟化        | `i6300esb`、`itco_wdt` 虚拟设备；libvirt `<watchdog model='i6300esb' action='reset'/>` |
| 调试         | 开发时关闭或 `nowayout=0`；`strace` 看喂狗；`dmesg \| grep -i wdt`                          |
| 电源管理       | 参见 [runtime PM 内核实现](0798_Linux_Kernel_RuntimePM.md)，睡眠前后看门狗状态                   |

## Reference

  - [内核文档 watchdog](https://docs.kernel.org/watchdog/watchdog-api.html)
