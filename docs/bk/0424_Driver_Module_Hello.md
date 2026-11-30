-----

| Title     | Driver Module Hello                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:08Z`                               |
| Updated @ | `2026-11-30T03:10:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/424) |

-----

# 最小内核模块

**内核模块（kernel
module）**是可以在**运行时加载进内核、无需重启**的代码单元，驱动、文件系统、网络协议大多以模块形式存在。写一个**最小的
"Hello" 模块**，是学习内核开发的第一步：搞清楚模块的结构、编译方式、加载/卸载与日志查看。驱动类型见 [字符设备 块设备
网络设备](0422_Driver_Types.md)。

## 最小模块代码

`hello.c`：

``` c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/kernel.h>

static int __init hello_init(void)
{
    pr_info("hello: module loaded\n");
    return 0;                         // 返回 0 表示成功；负的 errno 表示失败，模块不会被加载
}

static void __exit hello_exit(void)
{
    pr_info("hello: module unloaded\n");
}

module_init(hello_init);              // 加载时调用
module_exit(hello_exit);              // 卸载时调用

MODULE_LICENSE("GPL");                // 许可证：非 GPL 会"污染（taint）"内核，且不能用 GPL-only 符号
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("A minimal kernel module");
MODULE_VERSION("0.1");
```

要点：

| 元素                                    | 含义                                                                                              |
| ------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `module_init(fn)` / `module_exit(fn)` | 注册入口/出口函数；也可写 `module_init`/`__init` 标记，初始化后该段内存被释放                                             |
| `__init` / `__exit`                   | 标记仅在初始化/退出时用的函数/数据，加载后释放（内置到内核时 `__exit` 代码被丢弃）                                                 |
| `pr_info()`、`pr_err()`、`pr_debug()`   | 内核日志（`printk` 的封装，级别见 [printk 与 dmesg](0459_Driver_Debug_printk.md)），**不能用 `printf`**（内核没有 C 库） |
| `MODULE_LICENSE("GPL")`               | **必须声明**，否则内核标记为 tainted 并警告，且无法使用 `EXPORT_SYMBOL_GPL` 的符号，见 [GPL](0193_Linux_License_GPL.md)   |
| 返回值                                   | `init` 失败返回负值（如 `-ENOMEM`）则加载失败，**必须撤销已完成的资源申请**                                                |

## 编译：Kbuild

内核模块要用**内核构建系统（Kbuild）**编译，针对**目标内核**的头文件与配置。`Makefile`：

``` make
obj-m += hello.o                                  # 编译 hello.c 为模块 hello.ko

KDIR ?= /lib/modules/$(shell uname -r)/build      # 指向对应内核的构建目录（需安装 linux-headers）
PWD  := $(shell pwd)

all:
    $(MAKE) -C $(KDIR) M=$(PWD) modules
clean:
    $(MAKE) -C $(KDIR) M=$(PWD) clean
```

``` bash
sudo apt install build-essential linux-headers-$(uname -r)     # 安装头文件，见 编译与安装内核
make                                                            # 生成 hello.ko（及 hello.mod.c、Module.symvers 等）
ls -l hello.ko
modinfo ./hello.ko                                              # 查看元数据：license author description vermagic depends
```

  - `-C $(KDIR)`：切换到内核构建目录，用内核的 Makefile 编译；`M=$(PWD)`：告诉它模块源码在当前目录。
  - `modinfo` 的 `vermagic` 记录编译所用的内核版本与配置，**与运行内核不匹配则拒绝加载**（`disagrees
    about version of symbol` / `Invalid module format`）。
  - 多文件模块：`obj-m += mymod.o` 与 `mymod-y := a.o b.o`。

## 加载、查看、卸载

``` bash
sudo insmod hello.ko                      # 加载
lsmod | grep hello                        # 已加载模块与引用计数，见 insmod rmmod modprobe
sudo dmesg | tail -3                      # [ 1234.5] hello: module loaded，见 dmesg 文章
journalctl -k | tail                      # 见 journalctl 文章
ls /sys/module/hello/                     # 模块在 sysfs 中的目录
cat /proc/modules | grep hello
sudo rmmod hello                          # 卸载
sudo dmesg | tail -2                      # hello: module unloaded
```

模块生命周期：

``` mermaid
flowchart LR
    A["insmod hello.ko"] --> B["内核：检查 vermagic 符号 版本 签名 加载代码与数据到内核内存 解析符号"]
    B --> C["调用 hello_init"]
    C -->|"返回 0"| D["模块运行：被其他代码使用 引用计数大于 0 则无法卸载"]
    C -->|"返回负值"| X["加载失败 释放"]
    D --> E["rmmod hello"]
    E --> F["调用 hello_exit 释放资源 然后卸载内存"]
```

图中：加载时内核把 `.ko`（ELF 重定位目标文件）装入内核内存，做符号重定位，检查版本魔数、签名与依赖，然后调用
`init`；卸载前检查**引用计数**（有人使用则 `rmmod` 失败，见 [insmod rmmod
modprobe](0425_Driver_Module_Tools.md)），再调用 `exit`。

## 带参数与读取 `current` 的示例

``` c
#include <linux/sched.h>           // current
static int count = 1;
module_param(count, int, 0644);    // 模块参数，见 模块参数 文章
MODULE_PARM_DESC(count, "how many times to say hello");

static int __init hello_init(void)
{
    int i;
    for (i = 0; i < count; i++)
        pr_info("hello #%d from process %s [pid %d]\n", i, current->comm, current->pid);
    return 0;
}
```

`sudo insmod hello.ko count=3`。`current` 指向"当前正在运行的任务"（执行 `insmod`
的进程），见 [task\_struct](0367_Linux_Kernel_TaskStruct.md)。

## 内核编程与用户态的区别

| 方面     | 内核模块                                                                          | 用户态程序    |
| ------ | ----------------------------------------------------------------------------- | -------- |
| C 库    | **没有 libc**，只能用内核提供的 API（`kmalloc`、`pr_info`、`strcpy` 的内核版本…）                 | 有        |
| 内存     | 物理内存，**不会自动回收**；泄漏会一直占用，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md) | 进程退出自动回收 |
| 出错     | **oops/panic**，可能整机崩溃，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md)          | 段错误只杀进程  |
| 浮点     | **默认不能用**浮点/SIMD（内核不保存 FPU 状态）                                                | 可用       |
| 栈      | **很小**（x86-64 内核栈 16 KiB），避免大局部数组/深递归                                         | 8 MiB    |
| 并发     | 多核、可抢占、中断，必须考虑锁与原子性，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)               | 线程自己管理   |
| 睡眠     | 原子上下文**不能睡眠**，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                    | 无此限制     |
| 稳定 API | **内核内部 API 不稳定**，随版本变化（只有用户态 ABI 稳定）                                          | 稳定       |
| 许可     | GPL 衍生                                                                        | 任意       |

## 常见错误与调试

| 问题                                                                       | 处理                                                                                                           |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `insmod: ERROR: could not insert module hello.ko: Invalid module format` | 内核版本/配置不匹配，`dmesg` 看详情；用对应 headers 重新编译                                                                      |
| `Operation not permitted`（Secure Boot）                                   | 模块未签名；需签名/注册 MOK，或关闭 Secure Boot，见 [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)、[DKMS](0428_Driver_Module_DKMS.md) |
| `Unknown symbol in module`                                               | 依赖的符号未导出/依赖模块未加载，见 [模块依赖与导出符号](0427_Driver_Module_Symbol.md)                                                 |
| `rmmod: Module is in use`                                                | 引用计数大于 0，`lsmod` 看 "Used by"                                                                                 |
| 看不到 `pr_debug` 输出                                                        | 需要动态调试开启，见 [dynamic debug](0460_Driver_Debug_DynamicDebug.md)                                                |
| 加载后系统卡死/崩溃                                                               | 在虚拟机里开发调试（见 [QEMU 调试内核](0464_Driver_Debug_QEMU.md)），启用 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)         |
| 内核 taint                                                                 | `cat /proc/sys/kernel/tainted`（非 0 表示被污染：`P` 专有模块、`O` 外部模块、`E` 未签名模块…），影响上游 bug 报告                           |

**开发建议**：在**虚拟机或测试机**上做，先备份、开启串口/netconsole 记录日志；用 `git` 管理，见
[git](0244_Tools_git.md)；遵循内核代码风格，见 [代码风格
checkpatch](0466_Driver_Dev_CodeStyle.md)。

## 下一步：做点有用的事

最小模块只是骨架。要成为驱动，通常还需要：

1.  向内核**注册接口**：字符设备（[cdev
    与设备号](0430_Driver_Char_cdev.md)、[file\_operations](0429_Driver_Char_FileOperations.md)）、平台/PCI/USB
    驱动（[platform 驱动](0437_Driver_Model_Platform.md)）、网络设备、块设备。
2.  申请硬件资源：中断（[中断处理](0441_Driver_Hardware_IRQ.md)）、DMA（[DMA](0442_Driver_Hardware_DMA.md)）、寄存器映射（`ioremap`）。
3.  与用户态交互：[ioctl](0431_Driver_Char_ioctl.md)、[copy\_to\_user 与
    copy\_from\_user](0432_Driver_Char_CopyUser.md)、sysfs（[kobject 与
    sysfs](0435_Driver_Model_kobject.md)）、[mmap
    驱动](0434_Driver_Char_mmap.md)。
4.  参数与依赖：[模块参数](0426_Driver_Module_Param.md)、[模块依赖与导出符号](0427_Driver_Module_Symbol.md)。
5.  打包分发：[DKMS](0428_Driver_Module_DKMS.md)。

## 常见问题

1.  **能用 `printf`/`malloc` 吗**：不能，用 `pr_*`/`kmalloc`/`kzalloc`。
2.  **模块里能调用任意内核函数吗**：只能用**已导出**（`EXPORT_SYMBOL`）的符号，见
    [模块依赖与导出符号](0427_Driver_Module_Symbol.md)。
3.  **需要 root 吗**：加载/卸载需要 `CAP_SYS_MODULE`。
4.  **编译时找不到 `/lib/modules/.../build`**：没装对应版本的 headers，或运行内核与已装 headers
    版本不同。
5.  **想让模块开机自动加载**：见 [insmod rmmod
    modprobe](0425_Driver_Module_Tools.md)（`/etc/modules-load.d/`）。
6.  **想内置到内核而非模块**：Kconfig/Makefile 里 `obj-y`，见 [内核配置
    menuconfig](0354_Linux_Kernel_Config.md)。

## 相关文章

  - [insmod rmmod modprobe](0425_Driver_Module_Tools.md)
  - [模块参数](0426_Driver_Module_Param.md)
  - [字符设备 块设备 网络设备](0422_Driver_Types.md)
  - [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
