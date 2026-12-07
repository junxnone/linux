-----

| Title     | Linux Virt EPT                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:03:36Z`                               |
| Updated @ | `2026-12-07T04:01:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/785) |

-----

# VT-x 与 EPT

**Intel VT-x（AMD-V）** 为 CPU 增加了**虚拟化运行模式**：客户机在 **VMX non-root**
模式运行，特权操作触发 **VM Exit** 回到 **VMX
root**（hypervisor）。**EPT（Extended Page Table，AMD 称 NPT）**
提供**硬件辅助的内存虚拟化**，让客户机拥有自己的页表而不必由 hypervisor 软件模拟。基础见 [KVM
实现原理](0784_Linux_Virt_KVMImpl.md)。

## VT-x：VMCS 与 VM Entry/Exit

| 概念                                          | 说明                                            |
| ------------------------------------------- | --------------------------------------------- |
| VMX root / non-root                         | hypervisor 与客户机运行模式（各有 ring0–3）               |
| **VMCS**（Virtual Machine Control Structure） | 每个 vCPU 一块内存，保存客户机/宿主状态与控制位                   |
| VM Entry（`VMLAUNCH/VMRESUME`）               | 进入客户机，从 VMCS 加载客户机状态                          |
| VM Exit                                     | 事件触发，保存客户机状态、加载宿主状态、记录退出原因                    |
| 控制字段                                        | 哪些指令/事件会导致 Exit（`CPUID` 总是、`HLT`、I/O、MSR 位图…） |

``` bash
grep -m1 -o -E 'vmx|svm' /proc/cpuinfo ; grep -m1 flags /proc/cpuinfo | tr ' ' '\n' | grep -E 'ept|vpid|flexpriority|vnmi|apicv|tpr_shadow' | sort -u
sudo rdmsr 0x480                                   # IA32_VMX_BASIC（msr-tools）
cat /sys/module/kvm_intel/parameters/{ept,vpid,unrestricted_guest}
```

## 内存虚拟化的问题

客户机看到的"物理地址"（GPA）并非真实物理地址（HPA），需要两层映射：

$$GVA \\xrightarrow{\\text{客户机页表}} GPA \\xrightarrow{\\text{EPT}} HPA$$

其中：

  - $GVA$ 为客户机虚拟地址，$GPA$ 为客户机物理地址，$HPA$ 为宿主物理地址；
  - 第一层由**客户机 OS** 自己维护，第二层（EPT）由 **hypervisor** 维护。

| 方案              | 做法                                                  | 代价             |
| --------------- | --------------------------------------------------- | -------------- |
| **影子页表**（无 EPT） | hypervisor 合成 GVA→HPA 的"影子"页表，客户机修改页表要陷入 VM Exit 同步 | 页表更新开销大        |
| **EPT/NPT**     | 硬件**两级页表遍历**，客户机改自己的页表**无需 Exit**                   | TLB miss 时遍历更长 |

## 两维页表遍历

``` mermaid
flowchart LR
    A["客户机虚拟地址 GVA"] --> B["客户机页表 4 级 每级的地址是 GPA"]
    B --> C["每一级 GPA 都需 EPT 4 级翻译成 HPA"]
    C --> D["最坏 约 24 次内存访问 4x5+4"]
    D --> E["TLB 缓存 GVA 到 HPA 的结果"]
```

图中：客户机页表**每一级读取本身都要经过 EPT 翻译**，一次 TLB miss 最坏要 **24 次**内存引用（非虚拟化为 4
次）。因此**TLB 与大页**对虚拟化性能至关重要。

## EPT 缺页（EPT violation）

客户机第一次访问尚未建立 EPT 映射的 GPA：

1.  触发 **EPT violation** VM Exit。
2.  KVM 在宿主上为对应的 `userspace_addr` 分配/换入页（普通缺页流程，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)）。
3.  建立 GPA→HPA 的 EPT 表项，重新进入客户机。

稳定运行后（页都映射好）基本没有 Exit；内存超卖、KSM、balloon、迁移会重新触发。

## 性能相关特性

| 特性                                 | 作用                                                                           |
| ---------------------------------- | ---------------------------------------------------------------------------- |
| **VPID**                           | TLB 条目带虚拟处理器标识，VM Entry/Exit 不用全清 TLB                                        |
| **大页（2MB/1GB）EPT 映射**              | 显著降低两维遍历开销：宿主用 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md) 给客户机内存，客户机内部也用大页 |
| **APICv / Posted Interrupt**       | 中断虚拟化，减少 Exit                                                                |
| **PML（Page Modification Logging）** | 硬件记录脏页，加速热迁移脏页跟踪                                                             |
| **EPT A/D 位**                      | 访问/脏位硬件维护                                                                    |
| **Unrestricted guest**             | 客户机可以在实模式/未分页保护模式运行（无需模拟）                                                    |
| **VMFUNC / EPTP switching**        | 快速切换 EPT 视图（安全隔离）                                                            |

``` bash
perf stat -e dTLB-load-misses,dtlb_load_misses.walk_active -p $(pgrep -f qemu | head -1) sleep 10
sudo perf kvm stat report                              # 看 EPT_VIOLATION 等占比
grep -E 'AnonHugePages|HugePages' /proc/meminfo
```

## AMD 对应

AMD-V + **NPT（Nested Page
Tables）**、**AVIC**、**SEV/SEV-ES/SEV-SNP**（客户机内存加密、机密计算）。Intel
对应 **TDX**。

## 嵌套虚拟化

在虚拟机里再运行虚拟机，需要 L0 hypervisor 模拟 VMX 给 L1，见
[嵌套虚拟化](0790_Linux_Virt_Nested.md)。

## 常见问题

  - `kvm: disabled by bios`：BIOS 开启 Intel VT-x / SVM。
  - 虚拟机里 `/dev/kvm` 不存在：宿主未开嵌套。
  - 性能差：未用大页、vCPU 未绑核、内存超卖严重（EPT violation 多）。

## Reference

  - Intel SDM Vol.3 第 23–33 章
  - [内核文档 KVM MMU](https://docs.kernel.org/virt/kvm/x86/mmu.html)
