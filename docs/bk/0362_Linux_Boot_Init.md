-----

| Title     | Linux Boot Init                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:49Z`                               |
| Updated @ | `2026-11-29T17:42:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/362) |

-----

# init 与 systemd

内核完成自身初始化、挂载根文件系统后，要启动**用户空间的第一个进程**——**init**（PID
1）。它是所有其他用户进程的祖先，负责启动系统服务、管理孤儿进程、响应关机。现代
Linux 发行版的 init 绝大多数是 **systemd**。本文从**内核启动末尾到 init**
的角度讲清楚启动的最后一段；systemd 本身的使用见
[systemd](0187_Linux_systemd.md)。

## 内核如何启动 init

``` mermaid
flowchart TD
    A["内核 start_kernel 初始化各子系统"] --> B["rest_init：创建 kernel_init 线程 PID 1 与 kthreadd PID 2"]
    B --> C["kernel_init：运行 initramfs 的 /init 或 直接挂载根"]
    C --> D["尝试执行：init= 参数 → /sbin/init → /etc/init → /bin/init → /bin/sh"]
    D --> E["成功 exec：该进程成为用户空间的 PID 1（systemd）"]
    D --> F["全部失败：Kernel panic - Attempted to kill init 或 No working init found"]
```

图中：

  - 内核在启动末期创建的第一个线程（`kernel_init`）最终通过 `execve` **变成**用户空间的 init 进程，PID
    保持为 1；同时创建 `kthreadd`（PID
    2），所有内核线程（`[kworker]`、`[ksoftirqd]`）都是它的后代。
  - 内核按顺序尝试：命令行 `init=` 指定的程序 → `/sbin/init` → `/etc/init` → `/bin/init`
    → `/bin/sh`，第一个成功的就是 init。
  - 如果所有尝试都失败，内核 panic。**init 进程不能退出**：一旦 PID 1 退出，内核会 panic（"Attempted
    to kill init\!"）。

<!-- end list -->

``` bash
ls -l /sbin/init                  # 通常是指向 /lib/systemd/systemd 的链接
ps -p 1 -o pid,ppid,comm,args     # PID 1 是谁，见 ps 文章
ps -p 2 -o pid,ppid,comm          # kthreadd
cat /proc/1/cmdline | tr '\0' ' ' # 见 proc 与 sys 文章
```

## PID 1 的特殊职责

| 职责         | 说明                                                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
| 启动系统服务     | 按依赖关系启动网络、日志、登录、用户服务                                                                                                           |
| **收养孤儿进程** | 父进程先退出的子进程由 PID 1 接管并回收，避免僵尸，见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)                                                       |
| 信号处理       | 对 PID 1，**没有处理器的信号默认被忽略**（内核特殊保护），因此容器里 PID 1 不处理 SIGTERM 会导致 `docker stop` 变慢，见 [镜像与容器](0296_Linux_Container_Docker_Image.md) |
| 关机/重启      | 响应 `shutdown`、`reboot`、Ctrl+Alt+Del，有序停止服务与卸载文件系统                                                                              |
| 管理会话/登录    | 通过 logind 等                                                                                                                    |

## init 系统的演变

| 时代 | init 系统                                     | 特点                                                          |
| -- | ------------------------------------------- | ----------------------------------------------------------- |
| 传统 | **SysV init**                               | 按运行级别（0–6）顺序执行 `/etc/rc*.d/` 下的脚本，**串行**启动，慢，依赖靠脚本顺序号       |
| 过渡 | **Upstart**（Ubuntu 6.10–14.10）              | 事件驱动，并行；已被取代                                                |
| 现代 | **systemd**                                 | 并行启动、依赖管理、socket/ D-Bus 激活、cgroup 跟踪进程、统一日志与定时器，几乎所有主流发行版默认 |
| 其他 | OpenRC（Gentoo、Alpine）、runit、s6、BusyBox init | 轻量，嵌入式/容器/极简发行版常用                                           |

## systemd 作为 init 的启动阶段

``` mermaid
flowchart TD
    A["systemd 作为 PID 1 启动 读取 default.target"] --> B["sysinit.target：挂载 /proc /sys /dev 文件系统 设置主机名 时钟 udev"]
    B --> C["basic.target：sockets timers paths 基础服务"]
    C --> D["multi-user.target：网络 ssh cron 等系统服务"]
    D --> E["graphical.target：显示管理器 桌面登录"]
```

图中：

  - systemd 启动后读取 `default.target`（通常是 `graphical.target` 或
    `multi-user.target`），依据依赖关系**并行**启动所需的所有 unit。
  - 各阶段（target）的含义、如何修改默认目标，见 [target
    与启动级别](0255_Linux_systemd_Target.md)；服务配置见 [unit
    文件编写](0254_Linux_systemd_Unit.md)。
  - 从内核到登录提示的各阶段耗时可以用 `systemd-analyze` 查看：

<!-- end list -->

``` bash
systemd-analyze                       # Startup finished in 3s (firmware) + 4s (loader) + 2s (kernel) + 9s (userspace)
systemd-analyze blame | head -15      # 各服务耗时
systemd-analyze critical-chain        # 关键路径，见 服务依赖与排错
dmesg -T | head -50                   # 内核阶段日志，见 dmesg 文章
journalctl -b -o short-monotonic | head    # 从启动开始的时间线，见 journalctl 文章
```

## 整个启动链路

``` mermaid
flowchart LR
    A["固件 UEFI BIOS"] --> B["引导加载器 GRUB"]
    B --> C["内核 + initramfs"]
    C --> D["initramfs 中的 init：找到并挂载根"]
    D --> E["switch_root → 真正的 /sbin/init = systemd"]
    E --> F["target 与 服务 并行启动"]
    F --> G["登录界面 或 shell"]
```

图中：

  - 将本章前面几篇串起来：[UEFI 与 BIOS](0359_Linux_Boot_UEFI.md) →
    [GRUB](0360_Linux_Boot_GRUB.md) →
    [内核启动参数](0356_Linux_Kernel_Cmdline.md) 与内核 →
    [initramfs](0361_Linux_Boot_initramfs.md) → init/systemd → 登录。
  - 每一环出问题的现象不同：固件找不到启动项、GRUB 菜单/`grub rescue>`、内核 panic 找不到根、掉入
    `(initramfs)`、systemd 进入 emergency/rescue、服务失败，定位时按此顺序推进。

## init 相关的内核参数与调试

| 参数                                                                  | 作用                                                                        |
| ------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `init=/bin/bash`                                                    | 指定第一个进程为 bash（救援，绕过 systemd），见 [系统恢复与救援模式](0294_Linux_Backup_Recovery.md) |
| `init=/sbin/init`                                                   | 显式指定 init                                                                 |
| `systemd.unit=rescue.target`、`emergency.target`、`multi-user.target` | 启动到指定 target                                                              |
| `systemd.log_level=debug`、`systemd.log_target=kmsg`                 | systemd 详细日志                                                              |
| `systemd.show_status=1`                                             | 显示启动状态                                                                    |
| `single`、`1`                                                        | 单用户模式                                                                     |
| `rhgb`、`quiet`、`splash`                                             | 图形启动界面/静默                                                                 |
| `-- <参数>`                                                           | `--` 之后的参数传给 init                                                         |

参数设置见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)、[GRUB](0360_Linux_Boot_GRUB.md)。

## SysV init 简介（了解即可）

传统系统中：

``` bash
runlevel                              # 当前运行级别
cat /etc/inittab                      # 配置默认级别（旧系统）
ls /etc/rc3.d/                        # S 开头：启动；K 开头：停止；数字：顺序
service ssh restart                   # 兼容命令，在 systemd 系统上转为 systemctl
chkconfig sshd on                     # 旧：开机自启，对应 systemctl enable
```

systemd 兼容这些命令，但推荐直接使用 [systemctl](0186_Tools_OS_systemctl.md)。运行级别与
target 的对应见 [target 与启动级别](0255_Linux_systemd_Target.md)。

## 容器里的 PID 1

容器中的第一个进程（`CMD`/`ENTRYPOINT`）就是该命名空间的 PID 1，没有 systemd：

  - 它需要**自己处理信号**与回收子进程，否则会积累僵尸、`docker stop` 超时后被 SIGKILL。
  - 解决：使用 `--init`（tini）、`dumb-init`，或让应用正确处理 SIGTERM，见 [Docker
    基础](0295_Linux_Container_Docker.md)、[namespace](0411_Linux_Kernel_Container_Namespace.md)。

## 常见问题

1.  **`Kernel panic - not syncing: Attempted to kill init!`**：PID 1
    退出/崩溃（如 `init=/bin/bash` 里执行了 `exit`）。
2.  **`Kernel panic - not syncing: No working init found`**：根文件系统挂载了但找不到
    `/sbin/init`，或架构/库不匹配。
3.  **启动很慢**：`systemd-analyze blame`
    找慢服务，常见是等待网络（`network-online.target`），见
    [服务依赖与排错](0258_Linux_systemd_Troubleshooting.md)。
4.  **想在不重启下"重新执行" init**：`sudo systemctl daemon-reexec`。
5.  **关机卡住**：`systemd` 等待服务停止（默认 90 秒超时），查看 `journalctl -b -1` 找哪个 unit
    阻塞，或调整 `DefaultTimeoutStopSec`。
6.  **`ps -p 1` 不是 systemd**：容器、嵌入式（BusyBox）、WSL1 等环境，行为不同。

## 相关文章

  - [systemd](0187_Linux_systemd.md)
  - [initramfs](0361_Linux_Boot_initramfs.md)
  - [target 与启动级别](0255_Linux_systemd_Target.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
