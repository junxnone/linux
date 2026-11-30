-----

| Title     | Driver Module Param                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:19Z`                               |
| Updated @ | `2026-11-30T03:10:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/426) |

-----

# 模块参数

**模块参数（module
parameter）**让用户在**加载模块时**（甚至**运行时**）调整驱动的行为，而无需修改代码重编：调试级别、缓冲区大小、功能开关、超时时间。参数通过
`module_param` 宏声明，自动出现在 `modinfo`、`/sys/module/<模块>/parameters/`
中。模块基础见 [最小内核模块](0424_Driver_Module_Hello.md)，加载见 [insmod
rmmod modprobe](0425_Driver_Module_Tools.md)。

## 声明参数

``` c
#include <linux/module.h>
#include <linux/moduleparam.h>

static int  debug = 0;
static uint timeout_ms = 1000;
static bool enable_feature = true;
static char *name = "mydev";
static int  ports[4];
static int  nports;

module_param(debug, int, 0644);                              // 变量名 类型 权限
MODULE_PARM_DESC(debug, "debug level (0=off, 1=info, 2=verbose)");

module_param(timeout_ms, uint, 0444);                        // 只读
MODULE_PARM_DESC(timeout_ms, "operation timeout in milliseconds");

module_param(enable_feature, bool, 0644);
module_param(name, charp, 0444);                             // 字符串指针
module_param_array(ports, int, &nports, 0444);               // 数组（nports 返回实际个数）
```

`module_param(name, type, perm)`：

| 参数     | 含义                                                                                                                                |
| ------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `name` | C 变量名，同时也是参数名                                                                                                                     |
| `type` | 类型：`byte`、`short`、`ushort`、`int`、`uint`、`long`、`ulong`、`charp`（字符串）、`bool`、`invbool`                                              |
| `perm` | **sysfs 文件权限**：决定 `/sys/module/<m>/parameters/<name>` 的访问权限。`0`：不出现在 sysfs；`0444`：所有人只读；`0644`：root 可**运行时修改**；`S_IRUGO`（=0444）等宏 |

`MODULE_PARM_DESC(name, "描述")` 提供 `modinfo` 里的说明文字，务必写清含义与单位。

## 设置参数的三种方式

``` bash
# 1. 加载时命令行
sudo insmod ./mydrv.ko debug=2 timeout_ms=500 name=foo ports=80,443
sudo modprobe mydrv debug=2

# 2. 配置文件（每次 modprobe 自动应用）：/etc/modprobe.d/mydrv.conf
options mydrv debug=1 timeout_ms=2000

# 3. 驱动内置于内核时，用内核启动参数（模块名.参数名=值），见 内核启动参数
#    GRUB_CMDLINE_LINUX="mydrv.debug=2 mydrv.timeout_ms=500"
```

## 查看与运行时修改

``` bash
modinfo -p mydrv                                  # 列出参数及说明
# parm: debug:debug level (0=off, 1=info, 2=verbose) (int)
ls -l /sys/module/mydrv/parameters/               # 每个参数一个文件
cat /sys/module/mydrv/parameters/debug            # 读取当前值
echo 2 | sudo tee /sys/module/mydrv/parameters/debug      # 运行时修改（仅 perm 含写权限，如 0644）
grep -r . /sys/module/mydrv/parameters/           # 全部当前值，见 grep 文章
cat /proc/cmdline                                 # 启动参数（内置驱动）
```

内核修改某个 `0644`
参数时，直接写变量，**驱动并不知道它变了**。如果需要在变化时执行动作（如调整硬件、重新配置），要用**带回调的参数**。

## 带回调的参数：module\_param\_cb

``` c
static int set_debug(const char *val, const struct kernel_param *kp)
{
    int ret = param_set_int(val, kp);          // 解析并写入变量
    if (ret) return ret;
    update_hw_debug_level(debug);               // 参数变化时执行动作
    return 0;
}
static const struct kernel_param_ops debug_ops = {
    .set = set_debug,
    .get = param_get_int,
};
module_param_cb(debug, &debug_ops, &debug, 0644);
```

回调运行在**写入 sysfs 文件**的进程上下文，注意**与驱动其他路径的并发**，必要时加锁，见
[自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。

## 参数校验与取值限制

  - `param_set_int` 等内置函数会校验格式（`-EINVAL`）；范围检查要自己在回调里做（超出返回 `-ERANGE`）。
  - 参数 `bool` 接受 `Y/y/1` 与 `N/n/0`；数组用逗号分隔。
  - 对关键参数，在 `module_init` 里**再次验证**加载时的值，并给出明确的 `pr_err`，失败返回 `-EINVAL`。

<!-- end list -->

``` c
static int __init mydrv_init(void)
{
    if (timeout_ms < 10 || timeout_ms > 60000) {
        pr_err("mydrv: timeout_ms %u out of range [10, 60000]\n", timeout_ms);
        return -EINVAL;
    }
    ...
}
```

## 参数 vs 其他配置接口

| 方式                          | 适用                | 特点                                                                         |
| --------------------------- | ----------------- | -------------------------------------------------------------------------- |
| **模块参数**                    | 加载时的**静态配置**、调试开关 | 简单，自动出现在 sysfs；每个驱动一份，全局（不是每设备）                                            |
| **sysfs 属性**（`DEVICE_ATTR`） | **每设备**、运行时可调的属性  | 更灵活，可有读写回调，见 [kobject 与 sysfs](0435_Driver_Model_kobject.md)               |
| **ioctl**                   | 程序化控制、复杂数据结构      | 见 [ioctl](0431_Driver_Char_ioctl.md)                                       |
| **debugfs**                 | 仅调试用的内部状态         | 不稳定、不属于 ABI                                                                |
| **设备树/ACPI 属性**             | 硬件描述与板级配置         | 见 [设备树](0439_Driver_Model_DeviceTree.md)、[ACPI](0440_Driver_Model_ACPI.md) |
| **netlink / configfs**      | 网络与动态对象配置         |                                                                            |

内核社区**不鼓励**为每个小配置增加模块参数（尤其是只在特定硬件上需要的"quirk"），更倾向于自动检测、设备树/ACPI 或
sysfs；参数是全局的，对同一驱动的多个设备不能分别设置。

## 与动态调试

`dyndbg` 是内核提供的通用机制，可对每个 `pr_debug`/`dev_dbg` 语句动态开关，无需自己加 `debug` 参数；参见
[dynamic debug](0460_Driver_Debug_DynamicDebug.md)：

``` bash
echo 'module mydrv +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

驱动里也常保留一个 `debug`（或 `dyndbg=`）参数，作为额外开关；启动参数形式 `mydrv.dyndbg=+p`。

## 在内核启动与内置驱动中

``` text
# 内核命令行（驱动内置时），见 内核启动参数 与 GRUB
mydrv.debug=2 mydrv.name=foo
# 模块名中的连字符与下划线等价：nvme-core.default_ps_max_latency_us=5500 与 nvme_core... 一样
```

内置驱动的参数在**启动早期**（`__setup`/`early_param` 之后）解析，写入同样的变量；运行期也能通过 sysfs
读写（若权限允许），见 [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)。

## 安全与权限注意

  - **`0644` 让 root 能在运行时修改**：确保代码对任意取值都**安全**（并发、越界、竞态）。
  - **避免敏感信息放参数**（会出现在 `/sys` 与进程命令行、`modinfo`）；不要在权限 `0444` 里暴露秘密。
  - **字符串参数**（`charp`）指向的内存由内核管理，驱动要**拷贝**才能长期使用。
  - 参数文件的读写由内核序列化，但驱动逻辑里的使用仍需考虑并发。

## 常见问题

1.  **`modinfo` 看不到参数**：没有 `module_param`/忘记 `MODULE_PARM_DESC`；或
    `perm=0` 隐藏于 sysfs（modinfo 仍列出）。
2.  **参数没生效**：驱动内置时要用 `模块名.参数名=` 启动参数；或 `/etc/modprobe.d/` 配置在
    [initramfs](0361_Linux_Boot_initramfs.md) 中没更新（`update-initramfs
    -u`）。
3.  **运行时修改后驱动没反应**：只改了变量，没有回调，见 `module_param_cb`。
4.  **`Invalid parameter`/`Unknown parameter`**：拼写、类型错误；加载日志 `dmesg`
    有提示，见 [dmesg](0277_Tools_OS_dmesg.md)。
5.  **想让参数按设备设置**：改用 sysfs 属性或设备树/ACPI 配置。
6.  **数组参数元素不足/过多**：超过声明长度会失败；`nports` 返回实际个数。

## 相关文章

  - [最小内核模块](0424_Driver_Module_Hello.md)
  - [insmod rmmod modprobe](0425_Driver_Module_Tools.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
