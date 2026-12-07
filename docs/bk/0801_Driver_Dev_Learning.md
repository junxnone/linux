-----

| Title     | Driver Dev Learning                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:07:46Z`                               |
| Updated @ | `2026-12-07T03:38:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/801) |

-----

# Linux 驱动学习路线

驱动开发的难点不在 API，而在**对硬件、内核子系统和并发的理解**。建议从**用户可见接口**入手，逐步深入子系统。

## 阶段

``` mermaid
flowchart TD
    A["1 前置 C 语言 指针 内存 Linux 基础 汇编基础"] --> B["2 内核模块 编译 加载 打印"]
    B --> C["3 字符设备 file_operations ioctl 阻塞与并发"]
    C --> D["4 设备模型 总线 设备 驱动 platform 设备树"]
    D --> E["5 硬件接口 中断 DMA GPIO I2C SPI"]
    E --> F["6 子系统 V4L2 DRM ALSA 网络 块设备 input"]
    F --> G["7 调试优化与上游 ftrace KASAN 补丁提交"]
```

图中：由易到难、由通用到专用；**每一阶段都配一个小实验**，把概念变成可运行的代码。

## 各阶段要点与产出

| 阶段     | 学什么                                                                                                              | 实验                                                |
| ------ | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- |
| 1 前置   | C（结构体、函数指针、宏、`container_of`）、内存模型、Linux 基础                                                                       | 读 `list.h`，用 C 重写                                 |
| 2 模块   | `module_init`、`printk`、模块参数、符号导出，见 [最小内核模块](0424_Driver_Module_Hello.md)                                         | hello 模块带参数                                       |
| 3 字符设备 | `cdev`、`file_operations`、`copy_to_user`、`ioctl`、阻塞/poll，见 [file\_operations](0429_Driver_Char_FileOperations.md) | 虚拟 FIFO 设备                                        |
| 4 设备模型 | `kobject/sysfs`、总线-设备-驱动匹配、platform、设备树，见 [总线 设备 驱动](0436_Driver_Model_Bus.md)                                   | platform 驱动 + DT 节点                               |
| 5 硬件接口 | 中断（上下半部）、DMA、GPIO、I2C/SPI、MMIO，见 [中断处理](0441_Driver_Hardware_IRQ.md)                                             | 在 QEMU/开发板驱动一个传感器                                 |
| 6 子系统  | 按兴趣：V4L2、DRM、ALSA、网络、块、USB                                                                                       | 实现一个最小子系统驱动                                       |
| 7 调试   | ftrace、kprobe、KASAN、lockdep、crash，见 [内核调试](0459_Driver_Debug_printk.md)                                          | 注入 bug 并定位                                        |
| 上游     | 代码风格、邮件列表、`git send-email`，见 [邮件列表与 send-email](0468_Driver_Dev_Mailing.md)                                      | 提交第一个补丁，见 [第一个内核补丁](0869_Linux_Dev_FirstPatch.md) |

## 必备基础

  - **并发**：自旋锁、互斥锁、RCU、内存屏障，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)、[内核内存模型
    LKMM](0764_Linux_Kernel_LKMM.md)。
  - **内存**：`kmalloc`/`vmalloc`/DMA、页表基础，见 [vmalloc 与
    kmalloc](0736_Linux_Kernel_Kmalloc.md)。
  - **进程与调度**：睡眠/唤醒、等待队列、工作队列，见 [completion 与 wait
    queue](0765_Linux_Kernel_Completion.md)。
  - **硬件**：读数据手册、时序图、寄存器位定义；逻辑分析仪/示波器。

## 推荐资料

| 类别 | 资源                                                                                             |
| -- | ---------------------------------------------------------------------------------------------- |
| 书  | 《Linux Device Drivers》（LDD3，经典但版本旧）、《Linux 内核设计与实现》、《Essential Linux Device Drivers》           |
| 官方 | `Documentation/driver-api`、`Documentation/process`，见 [内核文档阅读方法](0702_Linux_Kernel_ReadDocs.md) |
| 课程 | Bootlin 的 "Linux kernel and driver development" 公开幻灯片（含实验）                                     |
| 代码 | `drivers/char/`、`drivers/misc/`、`drivers/leds/`、`drivers/gpio/` 里的小驱动                          |
| 社区 | LKML/子系统邮件列表、Kernel Newbies                                                                    |

## 学习方法

1.  **读最小的同类驱动**（`drivers/misc` 或 `drivers/leds/leds-gpio.c`），逐行理解
    probe/remove。
2.  每个新概念写 **\<100 行的实验模块**。
3.  **用 QEMU 的虚拟设备**（`-device edu`、`virtio`）练习寄存器、中断、DMA。
4.  学会用 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)、[dynamic
    debug](0460_Driver_Debug_DynamicDebug.md) 观察内核。
5.  买一块开发板（树莓派、BeagleBone），驱动真实 GPIO/I2C 器件，见 [Raspberry Pi
    内核](0876_Linux_Embedded_RaspiKernel.md)。
6.  阅读补丁与评审意见，学习内核社区规范。

## 工具箱

[驱动开发环境搭建](0800_Driver_Dev_Environment.md)、[QEMU
调试内核](0464_Driver_Debug_QEMU.md)、`sparse`/`checkpatch`、[kgdb](0463_Driver_Debug_kgdb.md)、[crash
工具实战](0856_Linux_Debug_CrashTool.md)。

## Reference

  - [Bootlin training materials](https://bootlin.com/training/kernel/)
  - [Kernel Newbies](https://kernelnewbies.org/)
