-----

| Title     | Linux Kernel Source                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:04Z`                               |
| Updated @ | `2026-11-29T17:42:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/353) |

-----

# 内核源码树与版本

Linux 内核源码是一个庞大但结构清晰的 C 项目（约 3000
万行）。读懂它的**目录结构**，知道各部分在哪里，是阅读和修改内核的第一步；了解**版本号与发布节奏**（主线、稳定版、LTS）则决定你该选择哪个内核。内核概览见
[Kernel 概览](0013_Linux_Kernel.md)。

## 获取源码

``` bash
git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git      # 主线仓库（体积大，可加 --depth 1），见 git 文章
git clone --depth 1 -b v6.8 https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.8.tar.xz && tar xf linux-6.8.tar.xz    # 发布包
sudo apt install linux-source                                    # 发行版打过补丁的源码包（/usr/src/）
```

## 顶层目录

``` mermaid
flowchart TD
    R["linux/"] --> A["arch/ 各 CPU 架构相关代码 x86 arm64 riscv"]
    R --> K["kernel/ 核心：调度 进程 信号 定时器"]
    R --> M["mm/ 内存管理"]
    R --> F["fs/ 文件系统与 VFS"]
    R --> N["net/ 网络协议栈"]
    R --> D["drivers/ 设备驱动 占代码量大头"]
    R --> I["include/ 头文件 include/linux uapi"]
    R --> O["其他 block crypto security ipc lib init sound tools Documentation scripts"]
```

图中：

  - 内核按**子系统**分目录：进程调度在 `kernel/sched/`，内存在 `mm/`，文件系统在 `fs/`，网络在
    `net/`，设备驱动在 `drivers/`（体量最大，通常占一半以上）。
  - `arch/` 存放与具体 CPU 架构相关的代码（启动、中断、页表、系统调用入口），其余目录基本与架构无关，所以同一份内核能运行在多种
    CPU 上。
  - 关键结论：想看某个功能的实现，先根据功能找到对应子系统目录。

| 目录                                           | 内容                                                     | 本站相关文章                                                                                              |
| -------------------------------------------- | ------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| `arch/x86/`                                  | x86 启动、中断、页表、系统调用入口（`entry/`）                          | [系统调用路径](0364_Linux_Kernel_Syscall.md)                                                              |
| `kernel/`                                    | 调度（`sched/`）、进程创建（`fork.c`）、信号、定时器、cgroup、`printk`     | [CFS 与 EEVDF](0372_Linux_Kernel_Sched_CFS.md)、[fork exec clone](0368_Linux_Kernel_ForkExecClone.md) |
| `mm/`                                        | 页分配、slab、缺页、回收、mmap、大页                                 | [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)                                                |
| `fs/`                                        | VFS（`namei.c`、`inode.c`…）及 ext4、xfs、btrfs、proc、sysfs 等 | [VFS](0391_Linux_Kernel_VFS.md)                                                                     |
| `net/`                                       | socket、TCP/IP（`ipv4/`）、netfilter                       | [socket 与 TCP](0399_Linux_Kernel_Network_Socket.md)                                                 |
| `block/`                                     | 块层与 I/O 调度器                                            | [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)                                                       |
| `drivers/`                                   | 字符设备、块设备、网卡、GPU、USB、PCI 等所有驱动                          | [驱动概览](0005_Driver.md)                                                                              |
| `include/linux/`                             | 内核内部头文件（`sched.h`、`fs.h`…）                             |                                                                                                     |
| `include/uapi/`                              | **用户空间可见**的头文件（系统调用号、ioctl 定义），ABI 稳定                  |                                                                                                     |
| `init/`                                      | 内核启动入口 `main.c` 的 `start_kernel()`                     | [启动信息](0061_Tools_OS_ShowBootInfo.md)                                                               |
| `ipc/`                                       | System V IPC、POSIX 消息队列                                | [IPC 总览](0086_Linux_IPC.md)                                                                         |
| `security/`                                  | LSM、SELinux、AppArmor                                   | [LSM](0415_Linux_Kernel_Security_LSM.md)                                                            |
| `crypto/`                                    | 加密算法                                                   |                                                                                                     |
| `lib/`                                       | 通用库函数（字符串、红黑树、bitmap…）                                 |                                                                                                     |
| `scripts/`                                   | 构建脚本、`checkpatch.pl`、Kconfig 工具                        | [代码风格 checkpatch](0466_Driver_Dev_CodeStyle.md)                                                     |
| `tools/`                                     | 用户态工具：`perf`、`bpf`、`testing/selftests`                 | [perf stat](0337_Tools_Perf_perfstat.md)、[kselftest](0469_Driver_Dev_kselftest.md)                  |
| `Documentation/`                             | **官方文档**（rst），强烈建议参考                                   |                                                                                                     |
| `Kconfig`、`Makefile`、`MAINTAINERS`、`.config` | 配置系统、构建、维护者列表、当前配置                                     | [内核配置 menuconfig](0354_Linux_Kernel_Config.md)                                                      |

## 阅读源码的工具

``` bash
cd linux
make tags cscope                    # 生成 ctags/cscope 索引，见 ctags 文章
ctags -R .                          # 见 ctags 文章
grep -rn "SYSCALL_DEFINE3(read" fs/ | head
scripts/get_maintainer.pl -f mm/vmscan.c       # 查询某文件的维护者
git log --oneline -- mm/vmscan.c | head        # 某文件的历史
git blame fs/read_write.c | head
```

在线工具：Bootlin
Elixir（elixir.bootlin.com）可跨版本交叉引用浏览，是读源码最方便的方式之一；[ctags](0003_Tools_ctags.md)、[git](0244_Tools_git.md)
见对应文章。

## 版本号

内核版本形如 `6.8.12`，含义：

| 部分     | 含义                                           |
| ------ | -------------------------------------------- |
| `6`    | 主版本号（Linus 在数字太大时递增，**不代表重大变化**，现在 6.x 持续多年） |
| `8`    | 次版本号，对应一个**主线发布周期**（约 9–10 周一个）              |
| `12`   | 稳定版修订号（stable），只包含 bug 与安全修复                 |
| `-rc3` | 候选发布（release candidate），尚在开发中                |

``` bash
uname -r                       # 如 6.8.0-45-generic：内核版本 + 发行版修订号 + 变种
cat /proc/version
make kernelversion             # 在源码树中查看
```

## 发布周期

``` mermaid
flowchart LR
    A["合并窗口 约 2 周：合入新功能"] --> B["rc1 rc2 ... rc7 约 7–8 周：只修 bug"]
    B --> C["正式发布 6.N"]
    C --> D["稳定版 6.N.1 6.N.2 ... 持续数月"]
    C --> A
```

图中：

  - 每个周期开始是约 **2 周的合并窗口**，Linus 合入各子系统维护者准备好的新功能，之后发布 `rc1`。
  - 接着约 7–8 周只接受 bug 修复（rc2…rc7/8），稳定后正式发布。整个周期约 **9–10 周**。
  - 发布后进入**稳定分支**，由稳定版维护者（Greg Kroah-Hartman 等）把主线上的修复回移植到
    `6.N.y`，直到该版本被新的稳定版取代（通常几个月）。

## 分支类型与 LTS

| 类型            | 说明                                | 维护时间           | 适合               |
| ------------- | --------------------------------- | -------------- | ---------------- |
| 主线（mainline）  | Linus 的仓库，最新开发                    | 到下一版发布         | 开发者、测试新特性        |
| 稳定版（stable）   | 每个主线版本发布后的修复分支                    | 约 3–4 个月       | 想用较新版本的用户        |
| **长期支持（LTS）** | 每年选定一个版本长期维护                      | **2–6 年**（视版本） | **生产环境、嵌入式、发行版** |
| linux-next    | 各子系统待合入的集成测试树                     | —              | 集成测试             |
| 发行版内核         | 在稳定/LTS 基础上打补丁、回移植（如 Ubuntu、RHEL） | 发行版支持周期        | 使用发行版的普通用户       |

LTS 一览（以 kernel.org 的 releases 页面为准，周期可能调整）：每年最后一个主线版本通常被指定为 LTS，如
5.4、5.10、5.15、6.1、6.6、6.12 等。**生产系统优先选用 LTS 或发行版内核**，嵌入式/Yocto
项目常固定在某个 LTS 上，见
[Yocto](0084_Linux_Yocto.md)、[BSP](0473_Linux_Embedded_BSP.md)。

## 发行版内核的版本号

``` text
6.8.0-45-generic
│ │ │ │  └── 变种：generic、lowlatency、aws、kvm
│ │ │ └───── 发行版修订号（打包版本）
│ │ └─────── 上游稳定版修订的基准（这里 0 表示基于 6.8）
└─┴───────── 上游主线版本
```

发行版内核（如 Ubuntu/RHEL）会**回移植**大量补丁和驱动，所以"内核 5.14"的 RHEL 9 实际功能与上游 5.14
差别很大，不能只看版本号判断功能。管理与升级见
[设置默认内核](0114_Ubuntu_SetDefaultKernel.md)、[内核升级](0073_Tools_OS_KernelUpgrade.md)。

## 选择内核版本的建议

| 场景             | 建议                                                     |
| -------------- | ------------------------------------------------------ |
| 生产服务器、企业环境     | 发行版官方内核或 LTS                                           |
| 新硬件支持（新显卡/CPU） | 较新的稳定版或发行版提供的 HWE 内核（Ubuntu `linux-generic-hwe`）       |
| 嵌入式产品          | 选定一个 LTS，长期维护与打补丁                                      |
| 内核开发、学习        | 最新主线或 linux-next，阅读 `Documentation/`                   |
| 安全敏感           | 及时跟进稳定版/LTS 的安全更新，见 [系统加固](0290_Security_Hardening.md) |

## 常见问题

1.  **版本号 6.x 比 5.x 有重大变化吗**：没有，只是 Linus 觉得次版本号太大而升主版本。
2.  **LTS 就是最稳定吗**：LTS 指**维护时间长**，修复持续回移植；新特性较少，稳定性取决于所用补丁与配置。
3.  **自己编译内核该下载哪里的源码**：kernel.org 的稳定版/LTS 发布包，编译见
    [编译与安装内核](0355_Linux_Kernel_Build.md)。
4.  **如何查看某个补丁在哪个版本引入**：`git describe --contains <commit>` 或 `git tag
    --contains`。
5.  **源码太大下载慢**：`--depth 1` 浅克隆，或使用镜像，见
    [代理总览](0080_Tools_Networks_Proxy.md)。

## 相关文章

  - [Kernel 概览](0013_Linux_Kernel.md)
  - [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
  - [编译与安装内核](0355_Linux_Kernel_Build.md)
  - [ctags](0003_Tools_ctags.md)
