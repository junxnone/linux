-----

| Title     | Linux Kernel Security Hardening                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:49:13Z`                               |
| Updated @ | `2026-11-30T02:49:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/417) |

-----

# 内核加固

**内核加固（kernel
hardening）**指通过编译选项、启动参数、运行期参数，**增加攻击者利用内核漏洞的难度**，并**缩小内核暴露给用户态的攻击面**。内核漏洞一旦被利用就是**完全控制系统**，所以加固是纵深防御的重要一环。系统层面的整体加固见
[系统加固](0290_Security_Hardening.md)，本文聚焦**内核自身**。

## 加固的两大思路

``` mermaid
flowchart TD
    A["内核加固"] --> B["减少攻击面：禁用不需要的功能 限制对用户态的暴露"]
    A --> C["提高利用难度：随机化 栈保护 内存隔离 控制流完整性"]
    A --> D["检测与响应：审计 日志 漏洞缓解可见性"]
    B --> B1["不编译不需要的驱动与协议 限制 bpf perf ptrace user namespace"]
    C --> C1["KASLR 栈金丝雀 强化拷贝检查 SLAB 随机化 CFI SMEP SMAP"]
```

图中：

  - **减少攻击面**：能不开的功能不开（没有的代码就没有漏洞），不让非特权用户使用容易出问题的接口（eBPF、perf、user
    namespace、`/dev/mem`）。
  - **提高利用难度**：即使存在漏洞，也让**内存破坏类**利用变得困难（地址随机、边界检查、不可执行数据、间接调用校验）。
  - 这些措施多数由 **KSPP**（Kernel Self Protection Project）推动合入主线。

## 一、编译期选项

| 选项                                                                             | 作用                                                                                          |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `CONFIG_RANDOMIZE_BASE`（**KASLR**）                                             | 启动时随机化内核映像地址，使攻击者难以预知函数/数据地址                                                                |
| `CONFIG_RANDOMIZE_MEMORY`                                                      | 随机化直接映射、vmalloc 等区域基址                                                                       |
| `CONFIG_STACKPROTECTOR_STRONG`                                                 | **栈金丝雀（canary）**：函数返回前检查栈上的随机值，检测栈溢出                                                        |
| `CONFIG_VMAP_STACK`                                                            | 内核栈放在 vmalloc 区，带 **guard page**，栈溢出立即触发异常而非覆盖相邻数据                                          |
| `CONFIG_FORTIFY_SOURCE`                                                        | 编译期/运行期检查 `memcpy`/`strcpy` 等的目标缓冲区大小                                                       |
| `CONFIG_HARDENED_USERCOPY`                                                     | `copy_to/from_user` 时检查被复制内核对象是否在合法 slab 对象/栈范围内，防越界泄漏                                      |
| `CONFIG_SLAB_FREELIST_RANDOM` / `SLAB_FREELIST_HARDENED`                       | 随机化 slab 空闲链表顺序、保护空闲指针，增加堆喷射/UAF 利用难度，见 [伙伴系统与 slab](0383_Linux_Kernel_Memory_BuddySlab.md) |
| `CONFIG_INIT_ON_ALLOC_DEFAULT_ON` / `INIT_ON_FREE_DEFAULT_ON`                  | 分配/释放时**清零**内存，防信息泄漏与未初始化使用                                                                 |
| `CONFIG_PAGE_POISONING` / `CONFIG_KFENCE`                                      | 释放页毒化 / 低开销采样式内存错误检测                                                                        |
| `CONFIG_RANDSTRUCT`                                                            | 随机化关键结构体布局（需自行编译）                                                                           |
| `CONFIG_CFI_CLFANG`（Clang CFI）/ `SHADOW_CALL_STACK`（ARM64）                     | **控制流完整性**：间接调用前校验目标函数签名；影子调用栈保护返回地址                                                        |
| `CONFIG_RETPOLINE`、`CONFIG_MITIGATION_*`                                       | Spectre/Meltdown 缓解                                                                         |
| `CONFIG_STRICT_KERNEL_RWX` / `STRICT_MODULE_RWX`                               | 内核代码段只读可执行、数据段不可执行（W^X）                                                                     |
| `CONFIG_DEBUG_LIST`、`CONFIG_BUG_ON_DATA_CORRUPTION`、`CONFIG_DEBUG_CREDENTIALS` | 数据结构一致性检查，发现损坏立即 BUG                                                                        |
| `CONFIG_SECURITY_*`、`CONFIG_MODULE_SIG_FORCE`                                  | 启用 LSM、强制模块签名，见 [LSM](0415_Linux_Kernel_Security_LSM.md)                                    |
| `CONFIG_DEVMEM=n` / `STRICT_DEVMEM=y` / `IO_STRICT_DEVMEM`                     | 禁用或限制 `/dev/mem`（直接读写物理内存）                                                                  |
| `CONFIG_LEGACY_VSYSCALL_NONE`                                                  | 去掉固定地址的 vsyscall 页（ROP 常用 gadget 来源），见 [vDSO](0365_Linux_Kernel_vDSO.md)                    |

配置方法见 [内核配置 menuconfig](0354_Linux_Kernel_Config.md)；可用
**kernel-hardening-checker**（`kconfig-hardened-check`）对比当前
`.config`、启动参数、sysctl 与推荐加固基线：

``` bash
pip install kernel-hardening-checker
kernel-hardening-checker -c /boot/config-$(uname -r) -l /proc/cmdline -s <(sysctl -a 2>/dev/null)
grep -E 'CONFIG_RANDOMIZE_BASE|STACKPROTECTOR|FORTIFY|HARDENED_USERCOPY|INIT_ON_ALLOC' /boot/config-$(uname -r)
```

## 二、CPU 硬件特性

内核依赖 CPU 提供的保护：

| 特性                         | 作用                                                                         |
| -------------------------- | -------------------------------------------------------------------------- |
| **NX/XD**                  | 数据页不可执行，见 [虚拟内存与页表](0381_Linux_Kernel_Memory_VirtualMemory.md)（PTE 的 NX 位） |
| **SMEP**                   | 禁止内核态**执行**用户态页（防 ret2usr）                                                 |
| **SMAP**                   | 禁止内核态**访问**用户态页（除非显式 `stac/clac`，对应 `copy_*_user`），防内核被诱导读写用户数据            |
| **UMIP**                   | 禁止用户态执行特权信息读取指令                                                            |
| **CET**（Shadow Stack/IBT）  | 硬件影子栈与间接分支跟踪                                                               |
| **PAN/PAC/BTI/MTE**（ARM64） | 特权访问禁止、指针认证、分支目标指示、内存标记                                                    |

``` bash
grep -oE 'smep|smap|nx|umip|ibt|shstk' /proc/cpuinfo | sort | uniq -c       # 见 uniq 文章
```

## 三、启动参数

见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)：

| 参数                                       | 作用                                         |
| ---------------------------------------- | ------------------------------------------ |
| `kaslr`（默认） / `nokaslr`（调试）              | KASLR 开关                                   |
| `init_on_alloc=1 init_on_free=1`         | 开启内存清零（若编译时未默认）                            |
| `slab_nomerge`                           | 不合并相似 slab 缓存，增加堆利用隔离                      |
| `page_alloc.shuffle=1`                   | 随机化页分配器空闲链表                                |
| `vsyscall=none`                          | 禁用 vsyscall                                |
| `mitigations=auto,nosmt`                 | CPU 漏洞缓解（并关闭 SMT）；`mitigations=off` 反之，不推荐 |
| `lockdown=integrity` / `confidentiality` | 内核锁定模式                                     |
| `module.sig_enforce=1`                   | 只加载签名模块                                    |
| `randomize_kstack_offset=on`             | 每次系统调用随机化内核栈偏移                             |
| `lsm=landlock,lockdown,yama,apparmor`    | 启用的 LSM 顺序                                 |
| `iommu=force`/`intel_iommu=on`           | 开启 IOMMU，防恶意 DMA 设备                        |

## 四、运行期 sysctl

见 [sysctl 参数](0357_Linux_Kernel_sysctl.md)：

| 参数                                              | 推荐        | 作用                                                                     |
| ----------------------------------------------- | --------- | ---------------------------------------------------------------------- |
| `kernel.kptr_restrict`                          | 2         | 隐藏内核指针（`/proc/kallsyms`、`%p`），防泄漏地址破 KASLR                             |
| `kernel.dmesg_restrict`                         | 1         | 普通用户不能读 `dmesg`，见 [dmesg](0277_Tools_OS_dmesg.md)                      |
| `kernel.perf_event_paranoid`                    | 2–3       | 限制 perf 使用，见 [perf stat](0337_Tools_Perf_perfstat.md)                  |
| `kernel.unprivileged_bpf_disabled`              | 1 或 2     | 禁止非特权 eBPF，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)           |
| `net.core.bpf_jit_harden`                       | 2         | JIT 常量致盲，防 JIT 喷射                                                      |
| `kernel.yama.ptrace_scope`                      | 1–2       | 限制 ptrace，见 [strace](0343_Tools_Trace_strace.md)                       |
| `kernel.kexec_load_disabled`                    | 1         | 禁止 kexec 加载新内核，见 [kdump 与 crash](0351_Linux_Debug_kdump.md)            |
| `kernel.randomize_va_space`                     | 2         | 用户态 ASLR，见 [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)              |
| `kernel.modules_disabled`                       | 1（运行稳定后）  | 之后禁止加载任何模块（不可逆至重启）                                                     |
| `kernel.io_uring_disabled`                      | 2（按需）     | 禁用 io\_uring，见 [io\_uring](0402_Linux_Kernel_Network_iouring.md)       |
| `user.max_user_namespaces`                      | 0（不需要容器时） | 禁用用户命名空间，减少提权面，见 [namespace](0411_Linux_Kernel_Container_Namespace.md) |
| `fs.protected_symlinks/hardlinks/fifos/regular` | 1/1/1–2/2 | 防止 /tmp 竞争类攻击                                                          |
| `fs.suid_dumpable`                              | 0         | setuid 程序不产生 core，见 [core dump](0349_Linux_Debug_CoreDump.md)          |
| `kernel.sysrq`                                  | 0 或 4     | 限制魔术 SysRq                                                             |

## 五、锁定模式（Lockdown）

在 **Secure Boot** 下默认启用，限制**即使 root 也不能**修改运行中内核：

| 模式                | 限制                                                                                         |
| ----------------- | ------------------------------------------------------------------------------------------ |
| `none`            | 不限制                                                                                        |
| `integrity`       | 禁止可能破坏内核完整性的操作：未签名模块、`/dev/mem`、`kexec`（未签名）、休眠到非加密 swap、`debugfs` 部分写入、ACPI 表覆盖、`MSR` 写入等 |
| `confidentiality` | 在 integrity 基础上还禁止可能泄漏内核机密的操作：读取 `/proc/kcore`、`kprobes`、perf 部分功能、BPF 读内核内存、`debugfs` 读取等 |

``` bash
cat /sys/kernel/security/lockdown        # none [integrity] confidentiality
```

这与 [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md) 的 Secure Boot
信任链配合：从固件到内核、模块的签名验证链完整，防止 root 被攻破后植入
rootkit。

## 六、CPU 漏洞缓解

Spectre、Meltdown、MDS、Retbleed、L1TF、SRBDS 等微架构侧信道需要软件缓解（有性能代价）：

``` bash
grep . /sys/devices/system/cpu/vulnerabilities/*       # 各漏洞状态：Mitigation: ... / Vulnerable / Not affected
lscpu | sed -n '/Vulnerabilit/,$p'                      # 见 lscpu 文章
sudo dmesg | grep -iE 'mitigation|spectre|meltdown'
```

多数建议保持**默认（`mitigations=auto`）**；在不运行不可信代码的专用计算节点上才考虑关闭以换性能，要有书面风险评估。KPTI
等的性能影响见 [系统调用路径](0364_Linux_Kernel_Syscall.md)。

## 七、减少攻击面的做法

| 做法           | 说明                                                                                                                                                                        |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 精简内核配置       | 去掉不需要的驱动、文件系统、网络协议（`localmodconfig`），见 [内核配置 menuconfig](0354_Linux_Kernel_Config.md)                                                                                     |
| 黑名单模块        | `/etc/modprobe.d/blacklist.conf`：`install dccp /bin/true`，禁用不用的协议（dccp、sctp、rds、tipc）、`usb-storage`（按需）、`firewire`，见 [insmod rmmod modprobe](0425_Driver_Module_Tools.md) |
| 限制用户可触达的接口   | bpf、perf、userns、io\_uring、`/dev/mem`、`/dev/kmem`、`debugfs`（不挂载）                                                                                                           |
| 只读挂载与 nosuid | `/boot`、`/proc` `hidepid=2`，见 [mount 与 fstab](0260_Tools_OS_mount.md)                                                                                                     |
| 及时更新内核       | 大量漏洞通过上游稳定版修复，见 [内核源码树与版本](0353_Linux_Kernel_Source.md)、[内核升级](0073_Tools_OS_KernelUpgrade.md)                                                                            |
| 实时补丁         | livepatch（Canonical Livepatch、kpatch）无需重启修复关键漏洞                                                                                                                           |

## 加固的取舍

| 措施                 | 代价                                                                  |
| ------------------ | ------------------------------------------------------------------- |
| KASLR、栈保护          | 极小                                                                  |
| `init_on_alloc`    | 约 1–3% 性能                                                           |
| `init_on_free`、页毒化 | 更高（几个百分点），部分负载明显                                                    |
| CFI、影子栈            | 数个百分点                                                               |
| 关闭 SMT             | 约 20–30% 多线程吞吐损失，仅高安全场景                                             |
| 禁用 bpf/perf        | 影响可观测性与性能分析，见 [perf record 与 report](0338_Tools_Perf_perfrecord.md) |
| Lockdown           | 影响自编译内核/DKMS 模块需签名，见 [DKMS](0428_Driver_Module_DKMS.md)             |

建议：先启用**几乎零成本**的（KASLR、STACKPROTECTOR、FORTIFY、HARDENED\_USERCOPY、SLAB
随机化、SMEP/SMAP、kptr/dmesg 限制、ptrace\_scope），再按威胁模型评估有性能代价的措施，并用
[基线与对比](0303_Linux_Perf_Baseline.md) 方法验证影响。

## 验证与检测

``` bash
sudo lynis audit system | grep -iE 'kernel|sysctl'      # 综合审计，见 系统加固
cat /proc/sys/kernel/{kptr_restrict,dmesg_restrict,perf_event_paranoid,unprivileged_bpf_disabled}
sudo sysctl -a 2>/dev/null | grep -E 'yama|bpf_jit_harden|randomize'
cat /proc/cmdline
```

## 常见问题

1.  **KASLR 开着，为什么还能被绕过**：内核地址泄漏（`kptr_restrict`
    未限制、侧信道、日志）可破解随机化，需配合限制信息泄漏。
2.  **加固会让某些软件失效**：部分调试/监控工具（`bpftrace`、`perf`、`strace
    -p`、`gdb`）、容器运行时、VirtualBox/NVIDIA
    自编译模块在严格设置下需要放行或签名。
3.  **容器能加固内核吗**：容器共享宿主内核，内核加固需在宿主机上做；容器内可用 seccomp/LSM/capabilities
    减少暴露，见 [seccomp](0366_Linux_Kernel_seccomp.md)。
4.  **要自己编译内核吗**：多数发行版内核已启用大部分低成本加固；需要极致加固（RANDSTRUCT、CFI）才自编译，见
    [编译与安装内核](0355_Linux_Kernel_Build.md)。
5.  **如何知道某个选项是否已启用**：`/boot/config-$(uname -r)` 或 `/proc/config.gz`。

## 相关文章

  - [系统加固](0290_Security_Hardening.md)
  - [LSM](0415_Linux_Kernel_Security_LSM.md)
  - [内核启动参数](0356_Linux_Kernel_Cmdline.md)
  - [sysctl 参数](0357_Linux_Kernel_sysctl.md)
