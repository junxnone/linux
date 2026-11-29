-----

| Title     | Linux Debug kdump                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:35:36Z`                               |
| Updated @ | `2026-11-29T17:35:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/351) |

-----

# kdump 与 crash

用户态程序崩溃可以用 [core dump](0349_Linux_Debug_CoreDump.md)
分析；但当**内核本身崩溃**（kernel
panic、oops、死机）时，整个系统停摆，普通手段无法留下信息。**kdump**
是 Linux 的**内核崩溃转储**机制：预先保留一块内存，加载一个**第二内核（capture kernel）**；主内核崩溃时，通过
`kexec` 直接切换到第二内核，由它把崩溃时的**物理内存**保存成文件（vmcore）。事后用 **crash**
工具分析，找出内核崩溃的根因。

## 工作原理

``` mermaid
flowchart TD
    A["系统启动：预留内存 crashkernel=… 并加载 capture 内核 与 initrd"] --> B["正常运行"]
    B --> C["内核 panic 或 NMI watchdog 触发 或 sysrq-c"]
    C --> D["kexec 直接引导 capture 内核 不经过固件 不清除原内存"]
    D --> E["capture 内核启动 把崩溃前的内存拷贝为 vmcore 存到磁盘或网络"]
    E --> F["重启回正常系统"]
    F --> G["crash 工具分析 vmcore"]
```

图中：

  - 预留内存：启动参数 `crashkernel=` 在内存里划出一块区域，**专门给 capture
    内核**，不被主内核使用，因此主内核崩溃时这块内存是干净的。
  - `kexec` 在不经过 BIOS 重启的情况下直接加载并跳转到 capture
    内核，**保持崩溃时的内存内容不被破坏**（普通重启会清除/覆盖）。
  - capture 内核通常很小，只负责保存 `/proc/vmcore`（崩溃时的物理内存映像），然后重启。
  - 关键结论：kdump 是**事先配置**的，系统崩溃前没配置好就无法获得转储，生产服务器应提前启用。

## 安装与配置（Ubuntu/Debian）

``` bash
sudo apt install linux-crashdump kexec-tools makedumpfile crash       # 安装时询问是否启用 kdump
kdump-config show                                                      # 状态：是否 ready
cat /proc/cmdline | grep -o 'crashkernel=[^ ]*'                        # 预留内存参数
sudo kdump-config load                                                  # 载入 capture 内核
```

RedHat 系：

``` bash
sudo dnf install kexec-tools crash
sudo kdumpctl status
sudo vim /etc/kdump.conf                    # 保存位置：path /var/crash，core_collector makedumpfile -l --message-level 7 -d 31
sudo systemctl enable --now kdump           # 见 systemctl 文章
```

### 预留内存（crashkernel）

在内核启动参数中设置，见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)、[GRUB](0360_Linux_Boot_GRUB.md)：

``` text
crashkernel=512M                            # 固定预留 512M
crashkernel=256M-2G:128M,2G-:256M            # 按总内存分档：256M–2G 内存预留 128M，2G 以上预留 256M
crashkernel=auto                             # RedHat 系自动估算
```

``` bash
sudo vim /etc/default/grub                   # GRUB_CMDLINE_LINUX_DEFAULT="... crashkernel=512M"
sudo update-grub && sudo reboot              # 修改后重启生效
dmesg | grep -i crashkernel                  # 确认预留成功，见 dmesg 文章
```

预留不足会导致 capture 内核启动失败（内存不够）；预留过多浪费内存。RAM 越大、设备越多（驱动多），需要预留越多。

### 保存位置与过滤

`makedumpfile` 可以**过滤并压缩** vmcore（排除零页、页缓存、用户态内存等），把几十 GB 的内存缩成几百 MB：

| `-d` 位          | 排除的内容            |
| --------------- | ---------------- |
| 1               | 全零页              |
| 2               | 缓存页（无私有数据）       |
| 4               | 带私有数据的缓存页        |
| 8               | 用户进程的数据页         |
| 16              | 空闲页              |
| 31（=1+2+4+8+16） | 以上全部，只保留内核数据，最常用 |

保存路径可以是本地目录（`/var/crash`，**需要足够磁盘空间**，见 [du
df](0226_Tools_File_DiskUsage.md)）、NFS（见
[NFS](0238_Tools_Remote_NFS.md)）、ssh 远程服务器（`ssh user@host`）。

## 测试 kdump

**会让系统立即崩溃并重启，务必在测试环境或维护窗口进行。**

``` bash
sudo sh -c 'echo 1 > /proc/sys/kernel/sysrq'              # 启用 sysrq
sudo sh -c 'echo c > /proc/sysrq-trigger'                 # 手动触发内核 panic
# 系统崩溃 → capture 内核保存 vmcore → 自动重启
ls /var/crash/                                             # 出现按时间命名的目录与 vmcore
```

确认转储成功后，才能说 kdump 配置正确。

## 触发条件

| 触发方式                                                | 配置                                                                | 说明                                                                          |
| --------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------- |
| kernel panic                                        | 默认                                                                | 内核检测到不可恢复错误                                                                 |
| oops 后 panic                                        | `kernel.panic_on_oops=1`                                          | oops 默认可能继续运行，设置后直接 panic 转储，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md) |
| 软/硬件锁死                                              | `kernel.softlockup_panic=1`、`nmi_watchdog` + `hardlockup_panic=1` | 检测到锁死时触发                                                                    |
| 手动                                                  | `echo c > /proc/sysrq-trigger`                                    | 测试/挂死时强制转储                                                                  |
| 虚拟机                                                 | `virsh inject-nmi`                                                | 对"完全卡死"的虚拟机注入 NMI 触发转储                                                      |
| `kernel.panic_on_unrecovered_nmi`、`panic_on_io_nmi` | 硬件错误                                                              |                                                                             |
| OOM                                                 | `vm.panic_on_oom=1`                                               | OOM 时转储，用于分析内存耗尽，见 [OOM 分析](0320_Linux_Perf_OOM.md)                         |

参数通过 `sysctl` 设置，见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)。

## crash：分析 vmcore

``` bash
sudo apt install crash linux-image-$(uname -r)-dbgsym     # 需要匹配内核版本的带调试信息 vmlinux（dbgsym 包/ddebs 源）
crash /usr/lib/debug/boot/vmlinux-$(uname -r) /var/crash/202611301200/dump.202611301200
```

进入 crash 的交互界面（与 gdb 类似，但理解内核数据结构）：

``` text
crash> bt                       # 崩溃任务的调用栈（panic 现场）
crash> log                      # 崩溃前的内核日志（相当于 dmesg），查看 panic 信息、oops
crash> ps                       # 崩溃时的进程列表
crash> ps -m | head             # 各进程自上次运行经过的时间（找卡死进程）
crash> bt -a                    # 所有 CPU 上的栈
crash> bt <pid>                 # 指定进程的内核栈
crash> files <pid>              # 进程打开的文件
crash> vm <pid>                 # 进程内存映射
crash> kmem -i                  # 内存使用概览（对应 OOM、内存泄漏）
crash> kmem -s                  # slab 缓存统计，见 slabtop 与 smem
crash> irq                      # 中断信息
crash> dev                      # 设备信息
crash> sys                      # 系统信息：内核版本、panic 任务、时间
crash> struct task_struct <addr>     # 查看内核结构体
crash> rd -x <addr> 32          # 读取内存
crash> dis -l <func>            # 反汇编
crash> foreach bt               # 所有任务的栈
crash> mod                      # 已加载模块
```

### 分析思路

``` mermaid
flowchart TD
    A["crash 载入 vmcore"] --> B["log 看 panic 原因与 oops 信息：BUG 类型 地址 RIP"]
    B --> C["bt 看崩溃现场栈 定位出错函数 与 所属模块"]
    C --> D{"属于哪个模块"}
    D -->|"第三方 驱动模块"| E["确认版本 已知问题 升级或回退驱动"]
    D -->|"内核自身"| F["对照源码分析 对应版本的 bug 邮件列表 补丁"]
    B --> G{"现象是死锁 锁死 hung task"}
    G --> H["bt -a 所有 CPU 栈 与 ps -m 找长时间没运行的任务 分析锁依赖"]
```

图中：

  - 先看 `log` 的 panic 信息（`BUG: unable to handle kernel NULL pointer
    dereference`、`Kernel panic - not syncing: …`），它指出类型与出错指令地址 `RIP`。
  - `bt` 给出现场调用栈，据此确定**出错函数与所属模块**（如
    `[nvidia]`、`[xfs]`）。第三方模块导致的崩溃处理方向是升级/回退/反馈给厂商。
  - 对于**卡死/hung task** 类问题，需要看**所有 CPU 的栈**（`bt -a`）和各任务阻塞状态，见
    [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)；锁依赖与调试工具见 [死锁与
    lockdep](0410_Linux_Kernel_Sync_Lockdep.md)。

## 其他相关内核崩溃分析手段

| 手段                            | 说明                                                                                           |
| ----------------------------- | -------------------------------------------------------------------------------------------- |
| `dmesg`/`journalctl -k -b -1` | 崩溃前最后的日志（如果还能写出），见 [dmesg](0277_Tools_OS_dmesg.md)、[journalctl](0257_Tools_OS_journalctl.md) |
| pstore / ramoops / efi-pstore | 把 panic 日志存放在持久存储（NVRAM、保留内存），重启后读取：`/sys/fs/pstore/`                                        |
| 串口控制台 / netconsole            | 把内核日志实时发到串口/网络，崩溃现场能被远端记录                                                                    |
| `kdump` + `crash`             | 完整内存映像分析（本文）                                                                                 |
| QEMU/GDB 调试内核                 | 开发环境，见 [QEMU 调试内核](0464_Driver_Debug_QEMU.md)、[kgdb](0463_Driver_Debug_kgdb.md)              |
| `kdumpst`、`systemd-pstore`    | 发行版的辅助工具                                                                                     |

## 常见问题

1.  **崩溃后没有生成 vmcore**：未启用 kdump/未预留内存、capture 内核启动失败、磁盘空间不足、路径无写权限；用
    `kdump-config show`/`kdumpctl status` 与串口日志排查，并实际用 sysrq 测试。
2.  **`crashkernel` 预留后 `kdump-config` 仍显示 not ready**：需要重启使预留生效；或
    `crashkernel` 值超出了可预留范围。
3.  **crash 提示 `cannot find vmlinux`/版本不匹配**：必须使用**同一内核版本**的
    `vmlinux`（带调试信息），安装 `linux-image-*-dbgsym`，见
    [dpkg](0206_Tools_OS_dpkg.md)。
4.  **UEFI Secure Boot 下 kexec 失败**：需要使用签名的 capture 内核，发行版已提供支持，或
    `kexec_file_load`。
5.  **转储时间很长**：vmcore 很大，使用 `makedumpfile -d 31` 过滤与压缩，选择快的存储。
6.  **虚拟机上的支持**：需要虚拟机内核启用 kdump；也可以由宿主机转储（`virsh dump`），见 [KVM 与
    QEMU](0298_Linux_Virtualization_KVM.md)。
7.  **转储本身可能含敏感数据**：vmcore 是整个内存映像，注意访问权限与传输安全。

## 相关文章

  - [core dump](0349_Linux_Debug_CoreDump.md)
  - [oops 与 panic 分析](0462_Driver_Debug_Oops.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
  - [dmesg](0277_Tools_OS_dmesg.md)
