-----

| Title     | Driver Dev Environment                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:07:39Z`                               |
| Updated @ | `2026-12-07T03:38:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/800) |

-----

# 驱动开发环境搭建

开发 Linux 驱动需要**内核头文件、编译工具链、一个可安全崩溃的测试环境**。推荐：**虚拟机/QEMU**
里开发，避免主机崩溃与数据损坏。驱动概览见 [Driver
概览](0005_Driver.md)。

## 1 准备工具

``` bash
sudo apt install build-essential linux-headers-$(uname -r) git bc flex bison libssl-dev libelf-dev dwarves
ls /lib/modules/$(uname -r)/build                 # 头文件与 Makefile 入口（指向 linux-headers）
sudo apt install qemu-system-x86 busybox-static   # 测试环境
sudo apt install sparse coccinelle cscope universal-ctags   # 辅助工具，见 [sparse 与 Coccinelle](0862_Linux_Debug_SparseCoccinelle.md)
```

## 2 最小模块与 Kbuild

``` c
// hello.c
#include <linux/module.h>
#include <linux/init.h>
static int __init hello_init(void) { pr_info("hello\n"); return 0; }
static void __exit hello_exit(void) { pr_info("bye\n"); }
module_init(hello_init); module_exit(hello_exit);
MODULE_LICENSE("GPL"); MODULE_AUTHOR("you"); MODULE_DESCRIPTION("demo");
```

``` make
# Makefile
obj-m += hello.o
KDIR ?= /lib/modules/$(shell uname -r)/build
all:   ; $(MAKE) -C $(KDIR) M=$(PWD) modules
clean: ; $(MAKE) -C $(KDIR) M=$(PWD) clean
```

``` bash
make && sudo insmod hello.ko && dmesg | tail -2 && sudo rmmod hello
modinfo hello.ko ; lsmod | grep hello
```

模块细节见 [最小内核模块](0424_Driver_Module_Hello.md)、[insmod rmmod
modprobe](0425_Driver_Module_Tools.md)。

## 3 安全的测试环境

``` mermaid
flowchart LR
    A["宿主机 编辑 编译 内核与模块"] --> B["QEMU 虚拟机 运行 自编译内核 或 发行版内核"]
    B --> C["9p virtfs 或 virtiofs 共享代码目录 / scp"]
    B --> D["串口控制台 -serial 看 oops"]
    B --> E["gdb 远程调试 -s -S"]
```

图中：编译在宿主，**在 QEMU 里加载**，崩溃只重启虚拟机；串口输出保留 oops，`gdb` 可单步内核，见 [QEMU
调试内核](0464_Driver_Debug_QEMU.md)。

``` bash
# 自编译内核 + 最小根文件系统快速环境
make defconfig && make kvm_guest.config && ./scripts/config -e DEBUG_INFO -e GDB_SCRIPTS -e KALLSYMS -e DEBUG_KERNEL && make -j$(nproc)
qemu-system-x86_64 -enable-kvm -m 2G -nographic -kernel arch/x86/boot/bzImage -initrd rootfs.cpio.gz \
  -append "console=ttyS0 nokaslr" -s -S
gdb vmlinux -ex 'target remote :1234'
```

## 4 推荐的内核调试选项

| 选项                                   | 作用                                                                                                        |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `DEBUG_KERNEL`、`DEBUG_INFO`          | 调试符号                                                                                                      |
| `KASAN`、`UBSAN`、`KCSAN`              | 内存/未定义行为/数据竞争检测，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)、[KCSAN 数据竞争检测](0859_Linux_Debug_KCSAN.md) |
| `PROVE_LOCKING`、`DEBUG_ATOMIC_SLEEP` | 锁依赖与睡眠检查                                                                                                  |
| `DEBUG_KMEMLEAK`                     | 泄漏，见 [kmemleak](0858_Linux_Debug_kmemleak.md)                                                             |
| `DYNAMIC_DEBUG`                      | `pr_debug` 动态开关，见 [dynamic debug](0460_Driver_Debug_DynamicDebug.md)                                      |
| `FTRACE`、`KPROBES`                   | 追踪                                                                                                        |
| `MAGIC_SYSRQ`                        | 救援，见 [Magic SysRq](0686_Linux_Debug_SysRq.md)                                                             |

## 5 开发流程与习惯

1.  先看同类驱动源码和 `Documentation/`，见
    [内核文档阅读方法](0702_Linux_Kernel_ReadDocs.md)。
2.  用 [内核源码阅读工具 cscope 与 elixir](0703_Linux_Kernel_SourceTools.md) 查符号。
3.  风格检查：`scripts/checkpatch.pl -f drv.c`，见 [代码风格
    checkpatch](0466_Driver_Dev_CodeStyle.md)。
4.  开启 `-Wall -Werror`、`make C=2`（sparse）。
5.  版本管理 + 补丁，见 [git 与补丁](0467_Driver_Dev_Patch.md)。
6.  真实硬件调试前在虚拟设备（QEMU 自定义设备、`virtio`、`dummy` 驱动）验证逻辑。

## 树内（in-tree）开发

``` bash
git clone --depth 1 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
# 在 drivers/misc 下新增 mydrv.c，并修改 Kconfig 与 Makefile：
#   Kconfig:  config MYDRV  tristate "My driver"  depends on ...
#   Makefile: obj-$(CONFIG_MYDRV) += mydrv.o
make menuconfig && make M=drivers/misc modules
```

## 常见问题

| 现象                                                | 处理                                                       |
| ------------------------------------------------- | -------------------------------------------------------- |
| `No rule to make target ... Module.symvers`       | 没装对应 `linux-headers`，或 `KDIR` 错                          |
| `version magic ... should be ...`                 | 模块用的内核版本与运行内核不一致                                         |
| `module verification failed` / `Key was rejected` | Secure Boot，需签名，见 [内核模块签名](0700_Linux_Kernel_ModSign.md) |
| 编译通过但 `insmod` 报 `Unknown symbol`                 | 缺依赖/未导出符号，见 [模块依赖与导出符号](0427_Driver_Module_Symbol.md)    |

## Reference

  - [内核文档 kbuild](https://docs.kernel.org/kbuild/modules.html)
  - 《Linux Device Drivers》第 1–2 章
