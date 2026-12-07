-----

| Title     | Linux Boot StartKernel                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:26Z`                               |
| Updated @ | `2026-12-07T03:40:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/705) |

-----

# start\_kernel 与早期启动

引导加载程序把内核镜像放进内存后，CPU 进入内核入口，经过**汇编早期启动**，最终调用 C 语言的
**`start_kernel()`**，完成内核各子系统的初始化，创建第一个进程。理解它是读内核源码的起点。启动全局见 [从加电到
login 全流程](0704_Linux_Boot_Process.md)。

## 阶段（x86-64）

``` mermaid
flowchart TD
    A["bootloader 加载 bzImage 到内存 跳到 setup 代码"] --> B["实模式 setup 保护模式 切换 解压 vmlinux"]
    B --> C["arch/x86/kernel/head_64.S 建立早期页表 进入 64 位"]
    C --> D["x86_64_start_kernel 早期 C 代码"]
    D --> E["start_kernel init/main.c"]
    E --> F["rest_init 创建 kernel_init PID 1 与 kthreadd PID 2"]
    F --> G["kernel_init 驱动初始化 挂载根 执行 /sbin/init"]
```

图中：从压缩镜像解压、建立页表、进入 C 代码，再到 `start_kernel`；末尾 `rest_init` 创建**PID
1（init）与 PID 2（kthreadd）**，之后 0 号进程变成 idle。

## start\_kernel 主要工作（节选，init/main.c）

| 调用                                           | 作用                                                                       |
| -------------------------------------------- | ------------------------------------------------------------------------ |
| `setup_arch()`                               | 架构相关：内存图（e820/memblock）、CPU 特性、ACPI、早期设备树                                |
| `setup_command_line()`、`parse_early_param()` | 解析内核参数，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)                          |
| `mm_init()`                                  | 初始化内存管理：buddy、slab，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md) |
| `sched_init()`                               | 调度器初始化，见 [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)                   |
| `trap_init()`、`init_IRQ()`                   | 异常与中断，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)                              |
| `time_init()`、`timekeeping_init()`           | 时钟与计时，见 [时钟与定时器](0379_Linux_Kernel_Clock.md)                             |
| `console_init()`                             | 控制台，之后 `printk` 能输出                                                      |
| `vfs_caches_init()`                          | VFS 缓存，见 [VFS](0391_Linux_Kernel_VFS.md)                                 |
| `rest_init()`                                | 创建 init 与 kthreadd，当前线程转为 idle                                           |

## 之后：kernel\_init 与 initcall

`kernel_init` 依次：

1.  `do_basic_setup()` → 按 **initcall
    级别**（`early`、`core`、`postcore`、`arch`、`subsys`、`fs`、`device`、`late`）执行各子系统和驱动的初始化函数（`module_init()`
    对内置驱动就是 `device_initcall`）。
2.  挂载根文件系统：先 initramfs，再 `prepare_namespace()`，见
    [initramfs](0361_Linux_Boot_initramfs.md)。
3.  `run_init_process("/sbin/init")` 等；失败则 `Kernel panic - not syncing:
    No working init found`。

## 观察

``` bash
dmesg | head -80                                   # Linux version、Command line、BIOS-e820、Memory、...
dmesg | grep -E 'Command line|Memory:|Booting|initcall'
# 内核参数：initcall_debug 打印每个 initcall 耗时
#   GRUB 加入 initcall_debug printk.time=1，然后：
dmesg | grep 'initcall' | sed 's/.*initcall \(.*\) returned.*after \(.*\) usecs/\2 \1/' | sort -rn | head
# 早期调试：earlyprintk=serial,ttyS0,115200 console=ttyS0
cat /proc/cmdline
```

早期阶段 `printk` 尚无控制台，要用 [earlyprintk 与
netconsole](0863_Linux_Debug_Earlyprintk.md) 调试。

## 学习建议

  - 读 `init/main.c` 的 `start_kernel` 与 `arch/x86/kernel/setup.c` 的
    `setup_arch`。
  - 用 QEMU + gdb 单步：[QEMU 调试内核](0464_Driver_Debug_QEMU.md)，在
    `start_kernel` 下断点。
  - 工具见 [内核源码阅读工具 cscope 与 elixir](0703_Linux_Kernel_SourceTools.md)。

## Reference

  - [内核文档 Boot](https://docs.kernel.org/arch/x86/boot.html)
  - 《深入 Linux 内核架构》
