-----

| Title     | Driver Debug printk                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:31:14Z`                               |
| Updated @ | `2026-11-30T03:31:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/459) |

-----

# printk 与 dmesg

**`printk`** 是内核里的 `printf`：把消息写入内核的**环形日志缓冲区（ring buffer）**，用户通过
`dmesg` 或 `journalctl -k` 读取。它是调试内核与驱动最基本、最常用的手段。命令行读取见
[dmesg](0277_Tools_OS_dmesg.md)，系统日志管理见
[journalctl](0257_Tools_OS_journalctl.md)。

## 日志级别

``` c
printk(KERN_ERR "mydev: failed to init: %d\n", ret);      // 旧写法：级别宏紧贴字符串
pr_err("failed to init: %d\n", ret);                       // 推荐：pr_* 系列
pr_info("probe ok, irq=%d\n", irq);
dev_err(&pdev->dev, "no clock\n");                         // 设备相关：自动带 "驱动名 设备名:" 前缀，推荐用于驱动
dev_warn(dev, ...); dev_info(dev, ...); dev_dbg(dev, ...);
pr_debug("value=%d\n", v);                                  // 默认编译为空，需要 DEBUG 或 dynamic debug，见 dynamic debug
pr_info_ratelimited("rx overrun\n");                        // 限速，防止日志被刷屏
pr_warn_once("deprecated path\n");                          // 只打印一次
```

| 级别 | 宏                           | 数值 | 含义             |
| -- | --------------------------- | -- | -------------- |
| 0  | `KERN_EMERG` / `pr_emerg`   | 紧急 | 系统不可用（panic 前） |
| 1  | `KERN_ALERT`                | 警报 | 必须立即处理         |
| 2  | `KERN_CRIT`                 | 严重 | 严重错误           |
| 3  | `KERN_ERR` / `pr_err`       | 错误 | 一般错误           |
| 4  | `KERN_WARNING` / `pr_warn`  | 警告 | 警告             |
| 5  | `KERN_NOTICE` / `pr_notice` | 通知 | 正常但重要          |
| 6  | `KERN_INFO` / `pr_info`     | 信息 | 信息             |
| 7  | `KERN_DEBUG` / `pr_debug`   | 调试 | 调试             |

表中数值越小越严重；**控制台显示阈值**由 `console_loglevel`
控制（低于该值的消息才在控制台打印，但**所有级别都进入缓冲区**）。

``` bash
cat /proc/sys/kernel/printk              # 4 4 1 7：console_loglevel default_message_loglevel minimum_console_loglevel default_console_loglevel
sudo dmesg -n 5                          # 控制台只显示 warn 及更严重
echo 7 | sudo tee /proc/sys/kernel/printk       # 控制台显示全部
# 内核参数：loglevel=7（启动期全开）  quiet（静默）  ignore_loglevel（忽略阈值全部打印）
```

## 使用 pr\_fmt 统一前缀

``` c
#define pr_fmt(fmt) KBUILD_MODNAME ": " fmt       // 必须在 #include 之前定义
#include <linux/module.h>
pr_info("loaded\n");                               // 输出 "mydrv: loaded"
```

## 环形缓冲区

``` mermaid
flowchart LR
    A["内核各处 printk"] --> B["log buffer 环形 固定大小 默认 128K 到几 MB"]
    B --> C["dmesg 读取 dev kmsg 或 syslog 系统调用"]
    B --> D["控制台 console 串口 屏幕 受 loglevel 限制"]
    B --> E["systemd-journald 持久化"]
    B --> F["kdump 与 panic 时保存"]
```

图中：

  - 缓冲区**固定大小**，写满后**覆盖最老的消息**；启动日志太多时开头会丢，用内核参数 `log_buf_len=4M` 扩大，见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)。
  - 用户态通过 `/dev/kmsg`（结构化、带序号与时间戳）或 `syslog(2)` 读取；`dmesg` 与 `journalctl
    -k` 都从这里取。
  - **控制台输出**（串口、屏幕）同步进行，慢速串口会拖慢 `printk` 调用者，在高频路径上要限速。

## 读取日志

``` bash
sudo dmesg                              # 全部（可能需要 root：kernel.dmesg_restrict=1）
dmesg -T                                # 时间转为人类可读（注意：休眠后可能偏差）
dmesg -w                                # 持续跟踪（类似 tail -f）
dmesg --level=err,warn                  # 过滤级别
dmesg -H                                # 彩色分页
dmesg -x                                # 显示 facility 与 level 前缀
sudo dmesg -c                           # 读取并清空缓冲区
journalctl -k -b -p warning             # 本次启动内核日志，仅 warning 以上
journalctl -k -b -1                     # 上次启动的内核日志（需要持久化 journal）
```

`dmesg` 输出的 `[ 12.345678]` 是**启动后秒数**（`CLOCK_MONOTONIC`，不含休眠时间），`-T`
换算为墙上时间但不精确。

## 调试驱动的实用技巧

| 技巧                                   | 说明                                                                        |
| ------------------------------------ | ------------------------------------------------------------------------- |
| `dev_*` 代替 `pr_*`                    | 自带设备标识，一眼看出是哪个设备出错                                                        |
| `pr_debug`/`dev_dbg` + dynamic debug | 不重新编译即可开关，见 [dynamic debug](0460_Driver_Debug_DynamicDebug.md)            |
| `%pS`、`%pB`                          | 打印函数名+偏移：`pr_info("called from %pS\n", __builtin_return_address(0));`     |
| `dump_stack()`                       | 打印当前调用栈到日志（"谁调用了我"）                                                       |
| `WARN_ON(cond)` / `WARN_ONCE`        | 条件成立时打印警告与栈回溯，**继续运行**，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md)     |
| `BUG_ON(cond)`                       | 条件成立触发 oops（慎用，新代码尽量用 `WARN_ON`）                                          |
| `print_hex_dump()`                   | 打印二进制缓冲区 hexdump                                                          |
| `trace_printk()`                     | 写入 ftrace 缓冲区而非 printk，**开销小**，不阻塞，见 [ftrace](0345_Tools_Trace_ftrace.md) |
| `%pK`/`%p`                           | 指针默认被哈希化（`kptr_restrict`），调试用 `%px` 打印真实地址（慎用，安全风险）                       |

``` bash
# 内核参数 printk.time=1 打开时间戳；printk.devkmsg=on 允许用户态写 /dev/kmsg
echo "test message from userspace" | sudo tee /dev/kmsg           # 用户态向内核日志写消息
sudo bash -c 'echo "marker: step 1" > /dev/kmsg'                  # 在日志中打标记
```

## 常见问题

1.  **`pr_debug` 没输出**：默认不编译，需 `#define DEBUG`、`CONFIG_DYNAMIC_DEBUG` 并
    `echo 'file xxx.c +p' > /sys/kernel/debug/dynamic_debug/control`，见
    [dynamic debug](0460_Driver_Debug_DynamicDebug.md)。
2.  \*\*日志被刷屏/`printk` messages
    suppressed`**：`printk\_ratelimit`或`ratelimited` 
    机制； `journald`的`RateLimitBurst\`。
3.  **`dmesg: read kernel buffer failed: Operation not
    permitted`**：`sudo sysctl kernel.dmesg_restrict=0`，或用 root。
4.  **崩溃前的最后日志丢失**：串口控制台（`console=ttyS0,115200`）、`netconsole`、`pstore`/`ramoops`、`kdump`，见
    [kdump](0351_Linux_Debug_kdump.md)。
5.  **在中断/原子上下文里 printk**：可以，但**不要频繁**，会拖慢系统；使用 `trace_printk`。
6.  **日志中的 taint 标记**：`Tainted: P O`，见 [oops 与 panic
    分析](0462_Driver_Debug_Oops.md)。

## 相关文章

  - [dmesg](0277_Tools_OS_dmesg.md)
  - [dynamic debug](0460_Driver_Debug_DynamicDebug.md)
  - [oops 与 panic 分析](0462_Driver_Debug_Oops.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
