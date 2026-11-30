-----

| Title     | Driver Debug kgdb                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:22Z`                               |
| Updated @ | `2026-11-30T03:38:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/463) |

-----

# kgdb

**kgdb** 是 Linux 内核内置的**源码级调试器后端**：让你在另一台机器（或同一台机器的虚拟机）上用 **gdb**
连上正在运行的内核，设置断点、单步、查看变量与调用栈、修改内存——就像调试普通程序，只不过被调试的是内核本身。适合调试**早期启动、死锁、驱动初始化**这类
`printk` 看不清的问题。用户态 gdb 基础见 [gdb](0243_Tools_gdb.md)、[gdb
调试](0350_Linux_Debug_gdb.md)；虚拟机里更方便的做法见 [QEMU
调试内核](0464_Driver_Debug_QEMU.md)。

## 架构

``` mermaid
flowchart LR
    A["开发机 gdb vmlinux"] -->|"gdb 远程协议 串口 或 网络 kgdboc kgdboe"| B["目标机内核 kgdb 存根"]
    B --> C["断点 单步 读写内存寄存器 栈回溯"]
    D["被中断时 所有 CPU 停在 kgdb 中"]
    B --> D
```

图中：

  - 目标机内核里内置 **kgdb 存根（stub）**，通过\*\*串口（`kgdboc`，kgdb over
    console）\*\*与开发机的 gdb 通信（也可用 kgdb over ethernet，但不稳定且已不推荐）。
  - 内核命中断点或收到中断请求时，**所有 CPU 停下**，gdb
    获得完全控制，可读写内存/寄存器；继续（`continue`）后恢复运行。
  - 开发机的 gdb 需要**带调试信息的 `vmlinux`**（与目标内核同一次构建），才能显示源码、变量。

## 内核配置

``` text
CONFIG_KGDB=y
CONFIG_KGDB_SERIAL_CONSOLE=y        # kgdboc
CONFIG_KGDB_KDB=y                   # 本地 kdb 调试器（无需第二台机器）
CONFIG_DEBUG_INFO=y                 # 或 CONFIG_DEBUG_INFO_DWARF5
CONFIG_FRAME_POINTER=y              # 更可靠的栈回溯（或 ORC）
CONFIG_MAGIC_SYSRQ=y                # 用 SysRq-g 进入调试器
CONFIG_GDB_SCRIPTS=y                # 提供 lx-ps lx-dmesg 等 gdb 辅助命令
# 调试时建议关闭：CONFIG_RANDOMIZE_BASE（KASLR）、CONFIG_STRICT_KERNEL_RWX 或使用 nokaslr 参数
```

配置方法见 [内核配置](0354_Linux_Kernel_Config.md) 与
[编译与安装内核](0355_Linux_Kernel_Build.md)，`CONFIG_DEBUG_INFO`
使 `vmlinux` 变得很大（数百 MB），属正常。

## 使用步骤（串口）

目标机内核命令行（见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)）：

``` text
console=tty0 console=ttyS0,115200 kgdboc=ttyS0,115200 nokaslr
# 想让内核启动时就等待调试器：kgdbwait
```

``` bash
# --- 目标机 ---
cat /sys/module/kgdboc/parameters/kgdboc          # 当前是否已绑定串口
echo ttyS0,115200 | sudo tee /sys/module/kgdboc/parameters/kgdboc    # 运行时指定
echo g | sudo tee /proc/sysrq-trigger             # 进入调试器：内核停住，等待 gdb 连接（目标机此时冻结）

# --- 开发机 ---
gdb vmlinux
(gdb) set serial baud 115200
(gdb) target remote /dev/ttyUSB0                  # 串口连接到目标机的 ttyS0
(gdb) bt                                          # 当前栈（panic 的位置）
(gdb) b my_read                                   # 在驱动函数设断点
(gdb) c                                           # 继续运行；断点命中后回到 gdb
(gdb) p *dev                                      # 打印结构体
(gdb) info registers
(gdb) lx-dmesg                                    # 内核日志（gdb 脚本，scripts/gdb/vmlinux-gdb.py）
(gdb) lx-ps                                       # 进程列表
(gdb) lx-lsmod                                    # 模块列表
```

**调试模块**时 gdb 需要知道模块的加载地址：

``` bash
# 目标机
sudo cat /sys/module/mydrv/sections/.text        # 得到 .text 地址，如 0xffffffffc0a00000
sudo cat /sys/module/mydrv/sections/.data /sys/module/mydrv/sections/.bss
# 开发机 gdb
(gdb) add-symbol-file mydrv.ko 0xffffffffc0a00000 -s .data 0x... -s .bss 0x...
(gdb) b my_probe
```

或使用 gdb 脚本 `lx-symbols`（自动加载所有模块符号）：`(gdb) lx-symbols /path/to/modules`。

## kdb：无需第二台机器的本地调试器

``` bash
echo g | sudo tee /proc/sysrq-trigger     # 若 CONFIG_KGDB_KDB：直接进入 kdb 提示符 [0]kdb>（在控制台/串口里）
```

| kdb 命令                    | 作用                     |
| ------------------------- | ---------------------- |
| `bt`                      | 当前栈回溯                  |
| `ps`                      | 进程列表；`btp <pid>` 某进程的栈 |
| `lsmod`                   | 模块                     |
| `dmesg`                   | 查看内核日志                 |
| `md <地址>` / `mm <地址> <值>` | 显示/修改内存                |
| `rd`                      | 寄存器                    |
| `bp <函数>`                 | 设断点；`go` 继续            |
| `kgdb`                    | 切换到 gdb 远程模式           |

kdb 没有源码级信息（没有行号/变量名），适合**紧急查看系统状态**（日志、进程、栈），例如死锁时看谁在等什么，见
[死锁](0352_Linux_Debug_Deadlock.md)。

## 实用场景与技巧

| 场景               | 做法                                                                           |
| ---------------- | ---------------------------------------------------------------------------- |
| 驱动 probe 早期崩溃    | 内核参数 `kgdbwait` 在启动时暂停，加载模块前设断点                                              |
| 找死锁/卡死           | SysRq-g 进入调试器，`info threads` 查看各 CPU 栈                                       |
| 想在 oops 时自动进入调试器 | `kgdb` 在 oops 时自动接管（`panic` 前进入 kgdb）                                        |
| 观察变量变化           | `watch var`（硬件观察点）在内核中谨慎使用                                                   |
| 查看某进程的内核栈        | `lx-ps`、`thread apply all bt`，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md) |
| 内联与优化            | 用 `-O2` 编译的内核变量常被优化掉（`<optimized out>`）；调试驱动时可 `-O0` 编译该模块                   |

## 局限

  - **单步与优化**：内核以 `-O2` 编译，单步行为跳跃，局部变量常不可见，**调试体验远不如用户态**；
  - **时间被冻结**：断点期间所有 CPU 停止，会引发**网络超时、watchdog、硬件定时器**效应，不适合与时间严重相关的
    bug；
  - **串口速度**：115200 波特很慢（`bt` 一次几秒），虚拟机里使用 virtio-serial 或管道更快；
  - **SMP**：断点命中时其他 CPU 被 IPI 停下，如果某 CPU 关中断且卡死，可能无法停住；
  - **安全**：kgdb 给予**完全的内核读写能力**，**生产环境不要启用**；Secure Boot/lockdown 下被禁止，见
    [内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## 与其他手段比较

| 手段                         | 优点                                                       | 缺点                                                                                                           |
| -------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `printk` / dynamic debug   | 简单、可在生产使用                                                | 无交互，需预设输出，见 [printk 与 dmesg](0459_Driver_Debug_printk.md)、[dynamic debug](0460_Driver_Debug_DynamicDebug.md) |
| ftrace / kprobe / bpftrace | 非侵入，低开销，见 [kprobe 与 ftrace](0461_Driver_Debug_kprobe.md) | 只看，不能停下来                                                                                                     |
| **kgdb**                   | 交互、断点、改变量                                                | 需两台机器、冻结时间、仅调试环境                                                                                             |
| **QEMU + gdb stub**        | 无需实机，可回放、快照，见 [QEMU 调试内核](0464_Driver_Debug_QEMU.md)     | 无真实硬件                                                                                                        |
| kdump + crash              | 事后分析完整状态，见 [kdump](0351_Linux_Debug_kdump.md)            | 事后，不能交互                                                                                                      |

## 常见问题

1.  **gdb 连接后 `bt` 乱码/地址对不上**：vmlinux 与目标内核不是同一构建；KASLR 未关（`nokaslr`）。
2.  **`Remote 'g' packet reply is too long`**：gdb 架构设置不一致，`set
    architecture i386:x86-64`。
3.  **输入 `g` 后目标机无反应**：控制台不是串口（`kgdboc` 与 `console` 要同一个设备）；SysRq
    被禁用，`sysctl kernel.sysrq=1`。
4.  **想在 USB 串口上用**：USB 串口驱动本身在内核里，早期不可用；用真正的 UART。
5.  **笔记本没有串口**：使用虚拟机（`qemu -serial` 或 gdb stub），见 [QEMU
    调试内核](0464_Driver_Debug_QEMU.md)。
6.  **调试时 SSH 断开**：目标机冻结，网络超时是正常的。

## 相关文章

  - [QEMU 调试内核](0464_Driver_Debug_QEMU.md)
  - [oops 与 panic 分析](0462_Driver_Debug_Oops.md)
  - [gdb](0243_Tools_gdb.md)
  - [内核配置](0354_Linux_Kernel_Config.md)
