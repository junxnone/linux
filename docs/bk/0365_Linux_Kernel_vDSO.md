-----

| Title     | Linux Kernel vDSO                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:49:57Z`                               |
| Updated @ | `2026-11-29T17:49:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/365) |

-----

# vDSO

**vDSO**（virtual Dynamic Shared
Object，虚拟动态共享对象）是内核映射到**每个进程地址空间**中的一个小型共享库，里面放了少数几个**可以在用户态直接执行**的"系统调用"实现。典型的有
`clock_gettime`、`gettimeofday`、`time`、`getcpu`。它让这些**高频读取内核数据**的调用**不必陷入内核**，速度提升一个数量级。

## 为什么需要

获取当前时间是极其常见的操作（日志时间戳、超时计算、性能测量），每秒可能调用数百万次。若每次都走完整的系统调用路径，见
[系统调用路径](0364_Linux_Kernel_Syscall.md)，约 100 ns
的模式切换开销会积少成多；而时间的值内核本来就在维护，只是需要"读出来"。vDSO
的思路：**把内核维护的时间数据放到用户态可只读访问的内存页（vvar），再提供一段用户态代码读取它**。

``` mermaid
flowchart LR
    subgraph 传统系统调用
      A1["应用 clock_gettime"] --> B1["syscall 陷入内核 约 100 ns"] --> C1["内核读取时钟 返回"]
    end
    subgraph vDSO
      A2["应用 clock_gettime"] --> B2["调用 vDSO 中的用户态函数 约 20 ns"] --> C2["读取内核映射的 vvar 页 里的时间数据与 TSC 计算"]
    end
```

图中：

  - 传统路径要陷入内核；vDSO 路径**全程在用户态**，只读取内核导出的共享数据（`vvar` 页）并结合读取 CPU
    时间戳计数器（TSC）算出当前时间。
  - 速度差距通常在 5–10 倍以上；对每秒调用百万次的程序，是显著的节省。
  - 关键结论：vDSO 是"**内核通过共享内存与用户态协作**"的典型例子，应用代码**无需修改**，glibc 自动选择 vDSO
    版本。

## 内核如何提供

  - 启动时内核编译好一个很小的 ELF 共享对象（`arch/x86/entry/vdso/`），并在**每个进程**创建时把它（以及
    `vvar` 数据页）映射到地址空间（受 ASLR 影响，地址随机）。
  - 内核通过 **auxiliary vector** 把 vDSO 的地址告诉动态链接器（`AT_SYSINFO_EHDR`），glibc
    在启动时解析其中的符号，把 `clock_gettime` 等函数绑定过去。
  - 内核在**时钟节拍/更新时间时**更新 `vvar` 页中的时间数据（用序列锁保证读取一致性）。

## 查看进程中的 vDSO

``` bash
ldd /bin/ls | head -3
# linux-vdso.so.1 (0x00007ffcf3dfe000)          ← 不对应磁盘上的文件，是内核提供的虚拟库
cat /proc/self/maps | grep -E 'vdso|vvar'
# 7ffcf3dd9000-7ffcf3ddd000 r--p 00000000 00:00 0   [vvar]
# 7ffcf3ddd000-7ffcf3ddf000 r-xp 00000000 00:00 0   [vdso]
LD_SHOW_AUXV=1 /bin/true | grep SYSINFO_EHDR        # 辅助向量中的 vDSO 基址
```

可以把 vDSO 导出为文件并查看里面的符号：

``` bash
# 从自身进程地址导出 vdso
dd if=/proc/self/mem bs=1 skip=$((0x7ffcf3ddd000)) count=$((0x2000)) of=vdso.so 2>/dev/null
objdump -T vdso.so | head          # 导出符号：__vdso_clock_gettime、__vdso_gettimeofday、__vdso_time、__vdso_getcpu
```

（地址取自上面的 `/proc/self/maps`，需要权限；仅用于学习观察。）`/proc/<pid>/maps` 格式见
[进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)，ELF
与动态库基础见 [ldd](0124_Tools_ldd.md)。

## x86-64 上的 vDSO 导出的函数

| 函数                     | 作用                                           |
| ---------------------- | -------------------------------------------- |
| `__vdso_clock_gettime` | 读取各种时钟（`CLOCK_REALTIME`、`CLOCK_MONOTONIC` 等） |
| `__vdso_gettimeofday`  | 旧式时间获取                                       |
| `__vdso_time`          | 秒级时间                                         |
| `__vdso_getcpu`        | 当前所在 CPU 与 NUMA 节点                           |
| `__vdso_clock_getres`  | 时钟精度                                         |

不是所有时钟都能走 vDSO：`CLOCK_REALTIME`、`CLOCK_MONOTONIC`、`CLOCK_BOOTTIME` 等基于
TSC 的可以；一些特殊时钟（如进程 CPU 时间 `CLOCK_PROCESS_CPUTIME_ID`）仍需系统调用。

## 验证：strace 看不到它

``` bash
cat > t.c <<'EOF'
#include <time.h>
int main(void) { struct timespec ts; for (int i = 0; i < 1000000; i++) clock_gettime(CLOCK_MONOTONIC, &ts); return 0; }
EOF
gcc -O2 t.c -o t                      # 见 gcc 文章
strace -c ./t                         # 几乎没有 clock_gettime 系统调用，说明走了 vDSO
time ./t                              # 100 万次调用约几十毫秒
```

`strace` 只能看到真正进入内核的调用，所以使用 vDSO 的 `clock_gettime` **不会出现在 strace
输出里**——这是"程序里明明调用了获取时间，strace 却看不到"的常见困惑，见
[strace](0343_Tools_Trace_strace.md)。

对比强制走系统调用：

``` c
syscall(SYS_clock_gettime, CLOCK_MONOTONIC, &ts);     // 绕过 vDSO，每次都陷入内核（可对比耗时）
```

## 失效/回退的情况

vDSO 并非总是能用，条件不满足时 vDSO 内部会**自动回退到真正的系统调用**：

| 情况         | 说明                                                                                         |
| ---------- | ------------------------------------------------------------------------------------------ |
| 时钟源不是 TSC  | 如 `hpet`、`acpi_pm`（某些虚拟化环境、旧硬件、TSC 不稳定），vDSO 无法在用户态读取，回退系统调用，调用变慢很多                        |
| 虚拟化        | 某些虚拟机（Xen、早期云主机）的时钟源为 `xen`/`kvm-clock`（kvm-clock 支持 vDSO，Xen 旧配置不支持），影响 `gettimeofday` 性能 |
| seccomp/沙箱 | vDSO 本身不受 seccomp 影响（它不发起系统调用），但回退时的系统调用会被过滤，见 [seccomp](0366_Linux_Kernel_seccomp.md)     |
| 内核启动参数     | `vdso=0`（部分架构）禁用                                                                           |

``` bash
cat /sys/devices/system/clocksource/clocksource0/current_clocksource      # 当前时钟源，应为 tsc 或 kvm-clock
cat /sys/devices/system/clocksource/clocksource0/available_clocksource
dmesg | grep -iE 'clocksource|tsc' | head                                  # 见 dmesg 文章
```

时钟源为 `hpet`/`acpi_pm` 时，`clock_gettime` 可能慢十倍以上，排查"时间获取慢"先看这里；高精度计时与时钟见
[时钟与定时器](0379_Linux_Kernel_Clock.md)、[hrtimer](0380_Linux_Kernel_hrtimer.md)。

## 其他 vDSO 相关

  - **vsyscall**：更早的机制（固定地址 `0xffffffffff600000`），因固定地址有安全风险（给攻击者现成
    gadget），现多仿真（emulate）或禁用，`vsyscall=none` 内核参数；老二进制可能依赖。
  - **ARM64、RISC-V、PowerPC** 等架构也有各自的 vDSO。
  - vDSO 还提供**信号返回蹄**（`__kernel_rt_sigreturn`，ARM64 等）等架构特定辅助函数。
  - 一个相关思路是 **io\_uring**、**共享内存**等"内核与用户态共享数据结构"来减少切换，见
    [io\_uring](0402_Linux_Kernel_Network_iouring.md)。

## 常见问题

1.  **`strace` 里看不到 `clock_gettime`/`gettimeofday`**：走了 vDSO，没有陷入内核。
2.  **时间获取很慢**：时钟源不是
    TSC（`current_clocksource`），在云主机/虚拟机上常见，联系云厂商或调整时钟源，见
    [时区与 timedatectl](0279_Tools_OS_timedatectl.md)（时间基础）。
3.  **静态链接的程序也有 vDSO 吗**：现代 glibc 静态程序也能使用（通过 auxv 找到 vDSO），musl
    同样支持；`ldd` 对静态程序无意义。
4.  **`ldd` 显示 `linux-vdso.so.1` 但找不到文件**：它是虚拟的，不对应磁盘文件。
5.  **容器里有 vDSO 吗**：有，来自宿主机内核；与镜像无关。
6.  **安全方面**：vDSO 地址受 ASLR 随机化，`vdso` 页是只读可执行。

## 相关文章

  - [系统调用路径](0364_Linux_Kernel_Syscall.md)
  - [用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)
  - [时钟与定时器](0379_Linux_Kernel_Clock.md)
  - [strace](0343_Tools_Trace_strace.md)
