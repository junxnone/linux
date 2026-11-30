-----

| Title     | Driver Debug DynamicDebug                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:31:19Z`                               |
| Updated @ | `2026-11-30T03:31:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/460) |

-----

# dynamic debug

驱动里常写大量 `pr_debug()`/`dev_dbg()`
调试输出，但常规编译会**把它们去掉**（否则日志泛滥、影响性能）。**dynamic
debug（动态调试）**让这些调试语句在**运行时按需开关**——可以精确到**某个文件、函数、行号或模块**——无需重新编译内核或重新加载驱动。内核需要
`CONFIG_DYNAMIC_DEBUG=y`（发行版内核通常开启）。基本日志机制见 [printk 与
dmesg](0459_Driver_Debug_printk.md)。

## 原理

``` mermaid
flowchart TD
    A["源码 pr_debug dev_dbg 与 print_hex_dump_debug"] --> B["编译 每个调用点生成一个 struct _ddebug 描述符 含文件 函数 行号 标志位"]
    B --> C["默认标志 关闭 调用点只剩一个静态分支 近似零开销"]
    C --> D["运行时 写入 debugfs dynamic_debug control 匹配并修改标志"]
    D --> E["匹配的调用点打开 输出到 printk 缓冲区"]
```

图中：

  - 编译时每个 `pr_debug` 调用点登记一个**描述符**（文件、函数、行号、格式串、标志），放在专门的段里。
  - 默认标志位关闭，使用 **static key（静态分支）**，关闭时**几乎零开销**，所以可以放心留在发布版内核里。
  - 运行时向 **`/sys/kernel/debug/dynamic_debug/control`**（debugfs，需
    root）写入**查询 + 操作**，匹配的调用点被打开/关闭。

## 控制文件语法

``` bash
sudo mount -t debugfs none /sys/kernel/debug 2>/dev/null          # 通常已挂载
sudo cat /sys/kernel/debug/dynamic_debug/control | head          # 列出所有调用点
# init/main.c:1141 [main]do_one_initcall =_ "calling  %pS @ %i\n"       ← "=_" 表示未启用
# drivers/usb/core/hub.c:5128 [usbcore]hub_port_connect =p "..."         ← "=p" 表示已启用
```

命令格式：`<匹配条件...> <操作>`

``` bash
# 按文件
echo 'file drivers/usb/core/hub.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 按模块（驱动 .ko）
echo 'module mydrv +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 按函数
echo 'func hub_port_connect +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 按行号 / 范围
echo 'file hub.c line 5128 +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
echo 'file hub.c line 5100-5200 +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 按格式串内容
echo 'format "probe failed" +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 同时匹配多个条件（与）
echo 'module mydrv func my_probe +pflmt' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 全部关闭
echo '-p' | sudo tee /sys/kernel/debug/dynamic_debug/control         # 没有匹配条件 = 所有
echo 'module mydrv -p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

| 匹配关键字                 | 含义                                    |
| --------------------- | ------------------------------------- |
| `module name`         | 内核模块名（内置代码用 `module` 的名字，如 `usbcore`） |
| `file name`           | 源文件（可只写文件名或带路径）                       |
| `func name`           | 函数名                                   |
| `line N` / `line A-B` | 行号或范围                                 |
| `format "str"`        | 格式串中包含的文字                             |

| 操作          | 含义                          |
| ----------- | --------------------------- |
| `+p` / `-p` | 启用 / 禁用打印（**必须**有 `p` 才会输出） |
| `+f`        | 输出前缀加函数名                    |
| `+l`        | 输出前缀加行号                     |
| `+m`        | 前缀加模块名                      |
| `+t`        | 前缀加线程 ID（在进程上下文）            |
| `+s`        | 前缀加源文件名                     |
| `=pflmt`    | 设置为某组标志（覆盖）                 |

表中 `=` 覆盖全部标志，`+` / `-` 增减；例如 `+pflmt` 输出形如 `[1234] mydrv:my_probe:57:
...`，便于定位。**`+p` 打印出来的消息级别是 `KERN_DEBUG`（7）**，要在控制台显示需提高
`console_loglevel`，用 `dmesg` 则总能看到，见 [printk 与
dmesg](0459_Driver_Debug_printk.md)。

## 启动时与模块加载时启用

``` bash
# 内核命令行：启动早期的调试（内置驱动、probe 过程）
dyndbg="module usb_storage +p; file drivers/base/dd.c +p"
# 针对某模块的 modprobe 参数：加载时即启用（在 probe 之前）
sudo modprobe mydrv dyndbg=+p
echo 'options mydrv dyndbg=+pflmt' | sudo tee /etc/modprobe.d/mydrv.conf     # 持久化
# 模块自身的 parameters 也能控制
cat /sys/module/mydrv/parameters/
```

**驱动 probe 阶段的调试**是 dynamic debug 的最大价值：用户来不及在 probe 之前写
`control`，所以必须通过 **`modprobe ... dyndbg=+p`** 或 **内核命令行
`dyndbg=`** 或 **`module.dyndbg=+p`** 在加载时启用。内核命令行的写法见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)，模块参数见
[模块参数](0426_Driver_Module_Param.md)。

## 在代码中使用

``` c
#include <linux/device.h>
dev_dbg(dev, "reg 0x%x = 0x%x\n", reg, val);              // 推荐：带设备前缀
pr_debug("state change %d -> %d\n", old, new);
print_hex_dump_debug("rx: ", DUMP_PREFIX_OFFSET, 16, 1, buf, len, true);   // 二进制 hexdump，受 dyndbg 控制
```

注意：

  - 如果源文件顶部 `#define DEBUG`，则 `pr_debug` **总是编译为
    `printk(KERN_DEBUG)`**，不受 dynamic debug 控制（旧习惯，现在应避免）。
  - 内核配置里**没有** `CONFIG_DYNAMIC_DEBUG` 时，`pr_debug` 被完全去除（除非定义了
    `DEBUG`）；`CONFIG_DYNAMIC_DEBUG_CORE` 在模块里同样适用。
  - `dev_dbg` 在启用时输出形如 `mydrv 0000:03:00.0: reg 0x10 = 0x1`。

## 实战：追踪 USB 设备枚举

``` bash
sudo dmesg -C                                            # 清空日志
echo 'module usbcore +pflmt' | sudo tee /sys/kernel/debug/dynamic_debug/control
echo 'file drivers/usb/core/hub.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 插入 USB 设备
sudo dmesg -T | tail -50                                  # 见详细的枚举过程
echo 'module usbcore -p' | sudo tee /sys/kernel/debug/dynamic_debug/control    # 关闭
```

另一个例子是诊断 [总线 设备 驱动](0436_Driver_Model_Bus.md) 的绑定过程：

``` bash
echo 'file drivers/base/dd.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
# 可以看到 "bus: 'pci': driver_probe_device: matched device ... with driver ..."
```

## 与其他调试手段对比

| 手段                          | 动态开关       | 开销    | 说明                                                                                                           |
| --------------------------- | ---------- | ----- | ------------------------------------------------------------------------------------------------------------ |
| `printk` / `pr_info`        | 否（总是输出）    | 中     | 简单，但需要重新编译，容易刷屏                                                                                              |
| **dynamic debug**           | **是（运行时）** | 关闭时近零 | 精确到文件/函数/行，生产系统可用                                                                                            |
| `trace_printk` / tracepoint | 是          | 低     | 写入 ftrace 缓冲区，速度快，见 [ftrace](0345_Tools_Trace_ftrace.md)、[tracepoint](0418_Linux_Kernel_Trace_Tracepoint.md) |
| `kprobe` / `bpftrace`       | 是          | 低     | 无需改代码即可动态插桩，见 [kprobe 与 ftrace](0461_Driver_Debug_kprobe.md)                                                 |
| `module parameter debug=1`  | 是          | 取决于实现 | 驱动自带，常与 dev\_dbg 并用                                                                                          |

## 常见问题

1.  **写入后无输出**：忘了 `p` 标志；日志级别（用 `dmesg` 看）；该调用点根本没编译进来（确认 `control` 里能
    grep 到）。
2.  **`/sys/kernel/debug/dynamic_debug/control` 不存在**：未挂载 debugfs 或未启用
    `CONFIG_DYNAMIC_DEBUG`；用 `zcat /proc/config.gz | grep DYNAMIC_DEBUG`
    检查，见 [内核配置](0354_Linux_Kernel_Config.md)。
3.  **模块还没加载就写规则**：对未加载的模块规则会被忽略（新内核会在模块加载时应用 `dyndbg=` 模块参数）；用 modprobe
    参数方式。
4.  **安全引导（Secure Boot / lockdown）下 debugfs 被限制**：内核 lockdown 模式限制
    debugfs 写；临时关闭或使用 dev 内核，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。
5.  **输出过多**：缩小匹配范围，使用 `ratelimit`。
6.  **脚本中一次写多条**：每行一条，`echo -e 'a\nb' | tee ...`，或 `cat file > control`。

## 相关文章

  - [printk 与 dmesg](0459_Driver_Debug_printk.md)
  - [kprobe 与 ftrace](0461_Driver_Debug_kprobe.md)
  - [模块参数](0426_Driver_Module_Param.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
