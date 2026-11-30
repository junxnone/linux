-----

| Title     | Driver Debug Oops                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:31:29Z`                               |
| Updated @ | `2026-11-30T03:31:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/462) |

-----

# oops 与 panic 分析

内核发生**非法操作**（空指针解引用、非法内存访问、除零、未定义指令、死锁检测）时，会打印一份**oops**（"哎呀"）报告——包含出错位置、寄存器、调用栈——然后根据配置**继续运行（杀死出错进程）或
panic（整机停机/重启）**。读懂 oops 是内核/驱动开发者的必备技能。用户态崩溃见 [core
dump](0349_Linux_Debug_CoreDump.md)，崩溃转储见
[kdump](0351_Linux_Debug_kdump.md)。

## 严重程度

``` mermaid
flowchart TD
    A["内核代码触发异常 空指针 非法地址 BUG_ON 软死锁"] --> B["die 或 oops_begin 打印 oops 报告"]
    B --> C{"在中断上下文 或 持有关键锁 或 panic_on_oops 设置?"}
    C -->|"是"| D["panic 整机停机 可触发 kdump 然后重启"]
    C -->|"否"| E["仅杀死出错进程 内核带 taint 继续运行 状态可能已损坏"]
    D --> F["可选 reboot 或 kexec 到 crash 内核 保存 vmcore"]
```

图中：

  - **oops**：内核检测到异常但尝试继续（只终止出错的进程），此时内核已被标记
    **tainted（污染）**，因为状态可能被破坏，之后的行为不可信，**应尽快重启**。
  - **panic**：无法继续时（在中断上下文、`init` 崩溃、`panic_on_oops=1`、`BUG_ON`
    严重错误）整机停机，常与 [kdump](0351_Linux_Debug_kdump.md)
    配合保存内存转储。
  - 控制行为：`sysctl kernel.panic_on_oops`、`kernel.panic`（panic 后多少秒重启，0
    为不重启）、`kernel.softlockup_panic`、`kernel.hung_task_panic`。

## 解读 oops

典型的 x86-64 空指针 oops：

``` text
BUG: kernel NULL pointer dereference, address: 0000000000000010
#PF: supervisor read access in kernel mode
#PF: error_code(0x0000) - not-present page
PGD 0 P4D 0
Oops: 0000 [#1] PREEMPT SMP NOPTI
CPU: 2 PID: 1234 Comm: cat Tainted: G           OE      6.8.0-45-generic #45-Ubuntu
Hardware name: Dell Inc. XPS 13/0ABCD, BIOS 1.2.3 01/01/2024
RIP: 0010:my_read+0x2a/0x90 [mydrv]
Code: 48 89 e5 41 54 53 48 8b 47 10 <48> 8b 58 10 ... (尖括号标记出错指令)
RSP: 0018:ffffb3d3c1a6bdd0 EFLAGS: 00010246
RAX: 0000000000000000 RBX: ffff8b1b4a1e2800 RCX: 0000000000000000
...
Call Trace:
 <TASK>
 vfs_read+0xa5/0x330
 ksys_read+0x6f/0xf0
 __x64_sys_read+0x19/0x30
 do_syscall_64+0x59/0x110
 entry_SYSCALL_64_after_hwframe+0x78/0x80
 </TASK>
Modules linked in: mydrv(OE) nvidia ...
CR2: 0000000000000010
```

| 字段                                   | 含义与用法                                                                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- |
| 首行 `BUG:`                            | 错误类型：`NULL pointer dereference`（空指针）、`unable to handle page fault for address`（非法地址）、`kernel stack overflow`、`soft lockup`… |
| `address: 0000000000000010`          | 访问的错误地址；**小值（如 0x10）说明是对 NULL 结构体指针取成员**（偏移 0x10 的字段）                                                                       |
| `Oops: 0000 [#1]`                    | 错误码；`[#1]` 表示本次启动第 1 次 oops（连续多次后更不可信）                                                                                      |
| `PID / Comm`                         | 触发时的进程                                                                                                                      |
| **`Tainted: G OE`**                  | **污染标志**：`P` 专有模块加载、`O` 外部（out-of-tree）模块、`E` 未签名模块、`W` 之前发生过 WARN、`D` 之前 oops 过、`G` 全部是 GPL；见下表                            |
| **`RIP: my_read+0x2a/0x90 [mydrv]`** | **出错指令位置：函数名 + 偏移 / 函数大小 \[模块\]**，最关键的一行                                                                                    |
| `Code:`                              | 出错处的机器码，`<..>` 标出出错指令，可反汇编验证                                                                                                |
| 寄存器                                  | 出错时的值；`RAX=0` 常是被解引用的空指针                                                                                                    |
| **`Call Trace`**                     | 调用栈（最内层在上），看是谁调用了出错函数                                                                                                       |
| `Modules linked in`                  | 当时加载的模块，判断是否有第三方模块                                                                                                          |

污染标志（部分）：

| 字符      | 含义                  |
| ------- | ------------------- |
| `P`/`G` | 加载了专有模块 / 全部为 GPL   |
| `O`     | 加载了外部（非内核树）模块       |
| `E`     | 加载了未签名模块            |
| `D`     | 内核之前发生过 oops 或 BUG  |
| `W`     | 之前发生过 WARN          |
| `L`     | 发生过软死锁              |
| `K`     | 内核已打在线补丁（livepatch） |

``` bash
cat /proc/sys/kernel/tainted          # 位掩码，0 = 干净
```

## 把偏移还原到源码行

关键：**`my_read+0x2a`** 是函数内偏移，要对应到源文件行号：

``` bash
# 方法一：已有带调试信息的 ko / vmlinux（CONFIG_DEBUG_INFO）
gdb mydrv.ko -batch -ex 'list *(my_read+0x2a)'      # 输出 "0x... is in my_read (my_drv.c:57)."
addr2line -e mydrv.ko -a 0x2a -f -i                  # 需要 -g 编译；偏移相对于函数起点需先加函数地址
./scripts/faddr2line mydrv.ko my_read+0x2a/0x90      # 内核源码 scripts 目录：直接给出源码行，最方便
# 方法二：内核树中的脚本，处理整段 oops 文本
./scripts/decode_stacktrace.sh vmlinux /path/to/kernel/src < oops.txt
# 方法三：反汇编对照 Code: 行
objdump -dS mydrv.ko | less                          # 混合源码与汇编，找 +0x2a 处
```

用 `gdb` 调试用户态可见 [gdb](0243_Tools_gdb.md)、[gdb
调试](0350_Linux_Debug_gdb.md)；内核崩溃后用 `crash` 工具分析 vmcore 可看到完整状态，见
[kdump](0351_Linux_Debug_kdump.md)。

## 常见 oops/panic 类型与对策

| 现象                                                            | 常见原因                                                 | 对策                                                                           |
| ------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| `NULL pointer dereference`                                    | 未检查返回值、`probe` 失败后仍使用、竞态（remove 与 read 并发）           | 检查指针；加锁/引用计数；`KASAN` 发现，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)      |
| `unable to handle page fault`                                 | 野指针、释放后使用（use-after-free）、栈溢出                        | KASAN；检查生命周期                                                                 |
| `BUG: scheduling while atomic`                                | 在原子上下文里调用了会睡眠的函数（`mutex_lock`、`kmalloc(GFP_KERNEL)`） | 改用 `GFP_ATOMIC`/自旋锁；见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)             |
| `BUG: soft lockup - CPU#N stuck for 22s!`                     | 某 CPU 长时间不调度（死循环、持锁不放）                               | 看栈；lockdep；见 [死锁](0352_Linux_Debug_Deadlock.md)                              |
| `INFO: task xxx blocked for more than 120 seconds`（hung task） | 进程长时间 D 状态，等 I/O 或锁                                  | 看栈；`echo w > /proc/sysrq-trigger`                                            |
| `kernel BUG at file.c:123!`                                   | `BUG_ON` 触发                                          | 看源码该断言的含义                                                                    |
| `Kernel panic - not syncing: VFS: Unable to mount root fs`    | 启动问题：根设备驱动/initramfs 缺失                              | 见 [initramfs](0361_Linux_Boot_initramfs.md)、[GRUB](0360_Linux_Boot_GRUB.md)  |
| `Out of memory: Kill process`                                 | OOM killer，不是 oops                                   | 见 [OOM](0390_Linux_Kernel_Memory_OOMKiller.md)、[oom](0320_Linux_Perf_OOM.md) |
| `general protection fault`                                    | 访问非规范地址、段错误                                          | 常因内存损坏；KASAN                                                                 |
| `kernel stack overflow`                                       | 栈上大数组或深层递归                                           | 减小栈变量，用 kmalloc                                                              |

## 获取与保存 oops

``` bash
dmesg -T | tail -100                       # 见 dmesg 文章
journalctl -k -b -1 | tail -200            # 上次启动（崩溃前）
# 机器崩溃了日志没保存？
# 1) 串口控制台： console=ttyS0,115200 ，另一台机器抓取
# 2) netconsole： 通过 UDP 把 printk 发到另一台机器
# 3) pstore/ramoops：panic 时把日志存入持久内存/EFI 变量，重启后在 /sys/fs/pstore/
ls /sys/fs/pstore/ ; sudo cat /sys/fs/pstore/dmesg-*
# 4) kdump：保存完整内存转储 vmcore，用 crash 分析
sudo sysctl kernel.sysrq=1 ; echo c | sudo tee /proc/sysrq-trigger     # 手动触发 panic 测试（会宕机！）
```

**Magic SysRq** 在系统卡死时的"急救键"：`Alt+SysRq+R E I S U B`（REISUB）安全重启；`echo l
> /proc/sysrq-trigger` 打印所有 CPU 栈；`echo t` 所有任务栈；`echo w` 阻塞任务。

## 向社区报告 bug

1.  完整的 oops 文本（包含 `Tainted`、硬件名、内核版本）；
2.  能复现的步骤、是否**第三方/未签名模块**（报告前先在**未污染**内核上复现）；
3.  用 `decode_stacktrace.sh` 解码；
4.  发到相应子系统邮件列表（`./scripts/get_maintainer.pl`），见 [邮件列表与
    send-email](0468_Driver_Dev_Mailing.md)。

## 常见问题

1.  **oops 后系统还能用，要不要重启**：要，内核状态可能已损坏，之后现象不可信。
2.  **看不到 oops（黑屏）**：图形模式下控制台被覆盖；用串口、`netconsole`、`pstore` 或切到文本控制台。
3.  **同一 oops 偶尔发生**：并发竞态；启用 KASAN/KCSAN/lockdep，见 [KASAN 与
    lockdep](0465_Driver_Debug_KASAN.md)。
4.  **只有 `Call Trace` 里的 `?` 前缀的帧**：`?` 表示栈中残留的可能不可靠的返回地址，主要看没有 `?` 的帧。
5.  **模块栈为 `[mydrv]` 找不到符号**：需要 `mydrv.ko` 的调试信息与同一份构建；用 `faddr2line`。
6.  **`panic` 后自动重启**：`kernel.panic=10`（10 秒后重启），生产环境推荐配合 kdump，见
    [kdump](0351_Linux_Debug_kdump.md)。

## 相关文章

  - [kdump](0351_Linux_Debug_kdump.md)
  - [core dump](0349_Linux_Debug_CoreDump.md)
  - [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)
  - [kgdb](0463_Driver_Debug_kgdb.md)
