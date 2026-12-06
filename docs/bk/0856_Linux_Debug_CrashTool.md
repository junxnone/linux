-----

| Title     | Linux Debug CrashTool                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:34:33Z`                               |
| Updated @ | `2026-12-06T04:34:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/856) |

-----

# crash 工具实战

**crash** 是分析 **vmcore（内核崩溃转储）** 或运行中内核的交互式调试工具，基于
gdb，提供**内核感知命令**（进程、内存、锁、网络、文件、日志）。配合
[kdump 与 crash](0351_Linux_Debug_kdump.md) 使用，用于定位 panic、死锁、OOM、卡死的根因。

## 启动

``` bash
sudo apt install crash linux-crashdump kdump-tools      # RHEL：crash kexec-tools kernel-debuginfo
# 需要与崩溃内核匹配的 vmlinux（带调试信息）
crash /usr/lib/debug/boot/vmlinux-$(uname -r) /var/crash/202501011200/dump.202501011200       # 分析转储
sudo crash                                                       # 分析运行中的内核（/proc/kcore，只读）
crash> help ; crash> help bt
```

## 基础命令

| 命令                                              | 作用                                     |
| ----------------------------------------------- | -------------------------------------- |
| `log`                                           | 崩溃时的内核日志（相当于 dmesg），**先看这里**           |
| `bt` / `bt -a` / `bt <pid>`                     | 崩溃任务/所有 CPU/指定进程的调用栈                   |
| `ps` / `ps -u` / \`ps                           | grep UN\`                              |
| `sys`                                           | 系统信息：内核版本、CPU 数、panic 原因、时间            |
| `mod`                                           | 已加载模块；`mod -s mymod ./mymod.ko` 加载模块符号 |
| `dis -l <func>`                                 | 反汇编（带源码行）                              |
| `rd <addr> <n>`                                 | 读内存；`rd -s` 按符号显示                      |
| `struct task_struct <addr>` / `struct -o` / `p` | 查看结构体与偏移、打印表达式                         |
| `files <pid>`、`vm <pid>`                        | 进程打开文件、虚拟内存映射                          |
| `kmem -i` / `kmem -s` / `kmem -f`               | 内存概况、slab、空闲页                          |
| `net`、`dev`、`irq`、`timer`、`runq`、`waitq`        | 网络设备、设备、中断、定时器、运行队列、等待队列               |
| `foreach bt` / `foreach UN bt`                  | 对所有（或指定状态）任务批量执行                       |
| `search`、`list`、`tree`                          | 搜索内存、遍历链表/红黑树                          |
| `extend`                                        | 加载扩展（trace、gcore）                      |

## 分析流程

``` mermaid
flowchart TD
    A["crash vmlinux vmcore"] --> B["sys 看 panic 原因 版本"]
    B --> C["log 看 oops BUG 信息 最后的日志"]
    C --> D["bt 崩溃任务调用栈 定位函数"]
    D --> E["dis -l 与 struct 还原 空指针 参数 变量值"]
    E --> F["bt -a ps UN foreach bt 看其他 CPU 与任务 是否死锁 卡住"]
    F --> G["结合源码 与 git log 找 缺陷 与 修复补丁"]
```

图中：从"**什么崩了**（panic 字符串）→ **谁崩了**（栈）→ **为什么**（变量与数据结构）→ **有无他因**（其他
CPU/任务）"逐层分析。

## 示例 1：空指针崩溃

``` text
crash> log | tail -30        # BUG: kernel NULL pointer dereference, address: 0000000000000018 ... RIP: mydrv_ioctl+0x4a
crash> bt                    # #3 [ffffb...] mydrv_ioctl at ffffffffc0a01234 [mydrv]
crash> mod -s mydrv ./mydrv.ko ; dis -l mydrv_ioctl+0x4a        # 带符号后看到源码行
crash> struct my_dev ffff9d4c8a2b3000     # 看到 priv 字段为 0
crash> rd -s ffffb3c4c1b8fe28 20          # 栈内容，找参数
```

## 示例 2：死锁/卡死（hung task）

``` text
crash> ps | grep UN                       # 多个 UN 任务
crash> foreach UN bt                      # 看每个任务阻塞在哪：mutex_lock / down_read / wait_for_completion
crash> bt -a                              # 所有 CPU：是否有 CPU 在自旋
crash> struct mutex.owner ffff9d4c...     # mutex 持有者 task
crash> set <owner pid> ; bt               # 切到持有者，看它在做什么
crash> waitq <wq_head>                    # 等待队列上有哪些任务
```

锁类型见 [mutex 与 rwsem 实现](0767_Linux_Kernel_MutexRwsem.md)、等待见 [completion
与 wait queue](0765_Linux_Kernel_Completion.md)，D 状态 [进程状态 D 与
Z](0560_Tools_Process_State.md)。

## 示例 3：OOM / 内存问题

``` text
crash> kmem -i            # 内存使用：TOTAL FREE USED CACHED SLAB
crash> kmem -s | sort -k4 -n | tail          # 哪个 slab 缓存最大（泄漏线索）
crash> ps -G | head ; ps -u -G               # 按线程组；进程 RSS 排序：ps -a 或 ps | sort -k8
crash> vm <pid>                              # 进程地址空间
```

OOM 与泄漏见 [OOM
分析](0320_Linux_Perf_OOM.md)、[内存泄漏案例](0693_Linux_Perf_CaseMemLeak.md)。

## 准备要点

| 项目               | 说明                                                                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **vmlinux 必须匹配** | 与崩溃内核**完全同版本**的带调试信息的 `vmlinux`（`linux-image-*-dbgsym`、`kernel-debuginfo`）；不匹配会报 `does not match`                                          |
| 模块符号             | 自编译/第三方模块需要对应 `.ko`（带 `-g`），用 `mod -s` 加载                                                                                                  |
| 转储过滤             | `makedumpfile -d 31` 排除页缓存等，减小 vmcore，但某些分析（用户页）会缺                                                                                         |
| 空间               | `crashkernel=` 预留内存、`/var/crash` 空间                                                                                                        |
| 在线分析             | `crash` 对 `/proc/kcore` 只读，可看正在运行的系统（不能看栈快照一致性）                                                                                            |
| 触发               | `echo c > /proc/sysrq-trigger`，见 [Magic SysRq](0686_Linux_Debug_SysRq.md)；`panic_on_oops`、[watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md) |
| 无 kdump          | 用 [pstore 与 ramoops](0687_Linux_Debug_pstore.md) 获取日志片段                                                                                    |

## 常用组合

``` bash
crash> bt -f ; bt -l ; bt -t                  # 含栈帧内容 / 源码行 / 扫描文本地址
crash> p jiffies ; p -x init_task.comm ; p *(struct net_device *)0xffff9d...
crash> list task_struct.tasks -s task_struct.pid -h init_task      # 遍历所有进程
crash> irq -s ; timer ; dev -p
crash> gdb thread apply all bt                # 直接使用 gdb 命令
```

更多调试手段见 [oops 与 panic
分析](0462_Driver_Debug_Oops.md)、[kgdb](0463_Driver_Debug_kgdb.md)、[内核
oops 速读](0690_Linux_Debug_OopsRead.md)。

## Reference

  - [crash 白皮书](https://crash-utility.github.io/crash_whitepaper.html)
  - [crash-utility](https://github.com/crash-utility/crash)
