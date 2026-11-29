-----

| Title     | Linux Kernel UserKernelMode                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:49:47Z`                               |
| Updated @ | `2026-11-29T17:49:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/363) |

-----

# 用户态与内核态

CPU 提供了**不同的特权级别**。Linux 利用它把系统分成两个世界：**内核态**（kernel
mode，特权最高，能执行所有指令、访问所有内存和硬件）与**用户态**（user
mode，受限，不能直接操作硬件或访问内核内存）。应用程序运行在用户态；需要内核服务时，通过**系统调用**等机制"陷入"内核。这个划分是操作系统**保护与稳定**的基础。

## 特权级

以 x86 为例，CPU 有 4 个特权环（ring 0–3），Linux 只用两个：

``` mermaid
flowchart TD
    A["Ring 3 用户态：应用程序 库 不能执行特权指令 只能访问自己的地址空间"] -->|"系统调用 中断 异常"| B["Ring 0 内核态：内核 驱动 可访问全部内存与硬件"]
    B -->|"返回用户态 sysret iret"| A
```

图中：

  - **用户态**代码受 CPU 硬件保护：不能执行
    `in/out`、修改页表、关中断这类特权指令，也不能访问内核的内存，违规会触发异常（如段错误）。
  - **内核态**代码拥有完全权限，负责管理进程、内存、设备、文件系统、网络。
  - 两个态之间的切换只能通过**受控的入口**（系统调用、中断、异常），应用程序不能随意"跳进"内核代码。
  - 其他架构对应：ARM64 的 EL0（用户）/EL1（内核），RISC-V 的 U-mode / S-mode。

| 对比    | 用户态              | 内核态                                                         |
| ----- | ---------------- | ----------------------------------------------------------- |
| 特权指令  | 不允许              | 允许                                                          |
| 可访问地址 | 本进程的用户地址空间       | 全部（含用户空间与内核空间）                                              |
| 出错后果  | 只有该进程崩溃（SIGSEGV） | 整个系统可能 panic，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md) |
| 典型代码  | 应用、库（glibc）      | 内核核心、驱动、模块，见 [最小内核模块](0424_Driver_Module_Hello.md)          |

## 虚拟地址空间的划分

内核与用户进程共用同一张页表，但通过**页表权限**隔离：

``` text
64 位 x86-64（4 级页表，48 位地址）：
0x0000_0000_0000_0000 ─ 0x0000_7FFF_FFFF_FFFF   用户空间（128 TiB）
          （中间是不可用的"空洞"，非规范地址）
0xFFFF_8000_0000_0000 ─ 0xFFFF_FFFF_FFFF_FFFF   内核空间（128 TiB）
```

  - 每个进程有自己的用户空间映射，**所有进程共享同一份内核空间映射**（内核代码、数据）。
  - 在用户态访问内核地址会因页表权限（U/S 位）不允许而触发缺页异常，被内核转为 SIGSEGV。
  - 为缓解 Meltdown 等漏洞，现代内核启用
    **KPTI**（页表隔离）：在用户态时只映射极少量内核页，进入内核时才切换到完整页表，增加了切换开销，见
    [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)、[进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)。

## 从用户态进入内核态的三种方式

| 方式                | 触发                     | 例子                                                                            |
| ----------------- | ---------------------- | ----------------------------------------------------------------------------- |
| **系统调用**          | 应用**主动**请求内核服务         | `read`、`write`、`open`、`fork`，见 [系统调用路径](0364_Linux_Kernel_Syscall.md)         |
| **异常（exception）** | 执行指令**出错或需要内核介入**，同步产生 | 缺页（page fault）、除零、非法指令、断点（调试），见 [缺页异常](0382_Linux_Kernel_Memory_PageFault.md) |
| **中断（interrupt）** | **外部硬件/定时器**异步打断       | 键盘、网卡收到包、时钟节拍，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)                           |

三者最终都：保存用户态现场（寄存器）→ 切换到内核栈 → 执行内核处理程序 → 返回用户态继续执行（或调度到别的进程）。

## 模式切换的代价

``` bash
perf stat -e raw_syscalls:sys_enter -a -- sleep 1          # 统计每秒系统调用次数，见 perf stat 文章
strace -c ./myprog                                          # 各系统调用的次数与耗时，见 strace 文章
vmstat 1                                                    # sy 列：内核态 CPU 占比，见 vmstat 文章
```

一次**模式切换**（用户态→内核态→用户态）的直接开销约几十到几百纳秒（不含内核做的实际工作），但切换会带来**间接成本**：刷新/污染
CPU 流水线、缓存、TLB（KPTI 下更明显）。所以：

  - **减少系统调用次数**是常见优化：批量读写（`readv/writev`、大缓冲）、`epoll` 代替大量
    `poll`、`io_uring` 批量提交，见
    [epoll](0401_Linux_Kernel_Network_epoll.md)、[io\_uring](0402_Linux_Kernel_Network_iouring.md)。
  - 有些"系统调用"完全不进入内核，如通过 [vDSO](0365_Linux_Kernel_vDSO.md) 读取时间。
  - `top`/`vmstat` 中的 `us`（用户态）与 `sy`（内核态）正对应两种态的 CPU 时间，见 [CPU
    使用率分解](0311_Linux_Perf_CPUUsage.md)。

## 与"进程上下文/中断上下文"的区别

在**内核态**里，代码运行的"上下文"也有区别，这对驱动开发尤其重要：

| 上下文       | 说明                 | 能否睡眠（阻塞）                                                    |
| --------- | ------------------ | ----------------------------------------------------------- |
| **进程上下文** | 代表某个进程执行（如系统调用处理中） | **可以**（`mutex_lock`、`kmalloc(GFP_KERNEL)`、`copy_from_user`） |
| **中断上下文** | 处理硬件中断/软中断         | **不可以**（没有关联的进程可以被调度走）                                      |

在中断上下文里调用可能睡眠的函数会导致内核 BUG，见 [硬中断与软中断](0377_Linux_Kernel_IRQ.md)、[tasklet
与
workqueue](0378_Linux_Kernel_Workqueue.md)、[中断处理](0441_Driver_Hardware_IRQ.md)。

## 用户态与内核态之间传递数据

内核**不能直接信任**用户态指针：用户地址可能无效、恶意或在换出状态。因此内核使用专门的接口在两个空间之间拷贝：

``` c
long copy_from_user(void *to, const void __user *from, unsigned long n);   // 用户 → 内核
long copy_to_user(void __user *to, const void *from, unsigned long n);     // 内核 → 用户
```

它们会检查地址范围、处理缺页，失败时返回未拷贝的字节数。驱动中的使用见 [copy\_to\_user 与
copy\_from\_user](0432_Driver_Char_CopyUser.md)；这也是系统调用/ioctl 安全的核心。

## 想让代码"绕过"内核的方式

追求极致性能时，有些方案让用户态直接处理硬件，减少模式切换：

| 技术               | 说明                                                                           |
| ---------------- | ---------------------------------------------------------------------------- |
| 用户态驱动（UIO/VFIO）  | 应用直接访问设备寄存器与 DMA，见 [用户态驱动](0423_Driver_Userspace.md)                         |
| DPDK、SPDK        | 用户态轮询网卡/NVMe，绕过内核网络/存储栈                                                      |
| `io_uring` + 共享环 | 通过共享内存环批量提交 I/O，降低系统调用                                                       |
| `mmap` 设备内存      | 直接读写，见 [mmap 驱动](0434_Driver_Char_mmap.md)                                   |
| eBPF             | 反向：把用户提供的**受限程序**安全地放进内核运行，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md) |

## 常见问题

1.  **`sy` 很高是什么意思**：进程大量时间在内核态，如频繁系统调用、网络/磁盘 I/O 处理、锁竞争；用 `strace
    -c`、[perf record 与 report](0338_Tools_Perf_perfrecord.md) 查找。
2.  **容器是不是另一种"态"**：不是，容器进程仍运行在用户态，只是被 namespace 与 cgroup 隔离，共享同一个内核，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)。
3.  **虚拟机里还有这两种态吗**：有，客户机内核仍在（虚拟的）ring 0；虚拟化硬件再引入 hypervisor 层（VMX
    root/non-root），见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)。
4.  **内核崩溃与应用崩溃的区别**：应用崩溃只终止进程；内核态错误可能造成整机 panic。
5.  **如何查看某进程的内核态时间**：`ps -o utime,stime`、`/proc/<pid>/stat`、`pidstat
    -u`（`%system`），见 [pidstat](0309_Tools_OS_pidstat.md)。

## 相关文章

  - [系统调用路径](0364_Linux_Kernel_Syscall.md)
  - [vDSO](0365_Linux_Kernel_vDSO.md)
  - [Kernel 概览](0013_Linux_Kernel.md)
  - [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)
