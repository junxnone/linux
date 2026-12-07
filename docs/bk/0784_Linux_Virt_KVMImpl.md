-----

| Title     | Linux Virt KVMImpl                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:03:29Z`                               |
| Updated @ | `2026-12-07T04:01:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/784) |

-----

# KVM 实现原理

**KVM（Kernel-based Virtual Machine）** 把 Linux 内核变成 **Type-1
风格的虚拟机监控器**：内核模块 `kvm`（+ `kvm_intel`/`kvm_amd`）利用
CPU 硬件虚拟化扩展运行客户机，**用户态进程（QEMU）负责设备模拟与管理**。使用见 [KVM 与
QEMU](0298_Linux_Virtualization_KVM.md)、[libvirt](0299_Linux_Virtualization_libvirt.md)。

## 架构

``` mermaid
flowchart TD
    A["QEMU 用户态 设备模拟 机器模型"] -->|ioctl /dev/kvm| B["KVM 内核模块"]
    B --> C["硬件虚拟化 VT-x 或 AMD-V VMCS VMCB"]
    C --> D["客户机 在 vCPU 上以 VMX non-root 模式运行"]
    D -->|VM Exit| B
    B -->|需要设备模拟| A
```

图中：QEMU 通过 `/dev/kvm` ioctl 创建 VM 与 vCPU 并调用
`KVM_RUN`；内核进入客户机模式运行，遇到\*\*需要处理的事件（VM
Exit）\*\*时回到内核，简单的内核处理，否则返回用户态由 QEMU 模拟设备。

## 核心对象与 ioctl

| 对象          | 获取方式              | 说明                                                                                                     |
| ----------- | ----------------- | ------------------------------------------------------------------------------------------------------ |
| `/dev/kvm`  | `open`            | 系统级：`KVM_GET_API_VERSION`、`KVM_CREATE_VM`                                                              |
| **VM fd**   | `KVM_CREATE_VM`   | `KVM_SET_USER_MEMORY_REGION`（映射客户机物理内存）、`KVM_CREATE_VCPU`、`KVM_CREATE_IRQCHIP`、`KVM_IRQFD`/`IOEVENTFD` |
| **vCPU fd** | `KVM_CREATE_VCPU` | `KVM_RUN`、`KVM_GET/SET_REGS`、`mmap` 得到 `kvm_run` 共享结构                                                  |

``` c
int kvm = open("/dev/kvm", O_RDWR);
int vm  = ioctl(kvm, KVM_CREATE_VM, 0);
void *mem = mmap(NULL, 0x1000, PROT_READ|PROT_WRITE, MAP_SHARED|MAP_ANONYMOUS, -1, 0);   // 客户机物理内存 = 宿主进程虚拟内存
memcpy(mem, guest_code, sizeof guest_code);                                                // 一小段客户机机器码
struct kvm_userspace_memory_region r = { .slot=0, .guest_phys_addr=0x1000, .memory_size=0x1000, .userspace_addr=(unsigned long)mem };
ioctl(vm, KVM_SET_USER_MEMORY_REGION, &r);
int vcpu = ioctl(vm, KVM_CREATE_VCPU, 0);
struct kvm_run *run = mmap(NULL, ioctl(kvm, KVM_GET_VCPU_MMAP_SIZE, 0), PROT_READ|PROT_WRITE, MAP_SHARED, vcpu, 0);
/* 设置 sregs（实模式）与 regs（rip=0x1000） */
for (;;) {
    ioctl(vcpu, KVM_RUN, 0);
    switch (run->exit_reason) {
    case KVM_EXIT_HLT: return 0;
    case KVM_EXIT_IO:  /* 端口 IO：run->io.port，QEMU 在这里模拟设备 */ break;
    case KVM_EXIT_MMIO: /* MMIO 访问 */ break;
    }
}
```

## VM Exit 的处理

| Exit 原因                   | 谁处理                        | 说明                                                                                            |
| ------------------------- | -------------------------- | --------------------------------------------------------------------------------------------- |
| 外部中断、定时器                  | **内核** KVM                 | 注入/调度，快                                                                                       |
| `CPUID`、`MSR`、控制寄存器、`HLT` | 内核                         | 模拟                                                                                            |
| EPT violation（缺页）         | 内核                         | 见 [VT-x 与 EPT](0785_Linux_Virt_EPT.md)                                                        |
| **端口 IO / MMIO（设备访问）**    | **返回 QEMU**（用户态）或内核内 vhost | 慢路径，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md)、[vhost 与 vhost-user](0787_Linux_Virt_Vhost.md) |
| 异常/NMI                    | 内核                         |                                                                                               |

**性能关键**：减少 VM Exit 次数，尤其是需要回用户态的 Exit。

## 关键机制

  - **vCPU = 宿主线程**：每个 vCPU 是 QEMU 的一个线程，由 Linux 调度器调度；可 `taskset`
    绑核、`cgroup` 限制，见
    [taskset](0034_Tools_Process_taskset.md)、[isolcpus 与 CPU
    隔离](0645_Linux_Perf_isolcpus.md)。
  - **客户机内存 = 宿主进程匿名内存**：可大页、可 KSM（[KSM
    内存合并](0733_Linux_Kernel_KSM.md)）、可 NUMA 绑定（[numactl 与
    NUMA 调优](0650_Linux_Perf_numactl.md)）。
  - **中断虚拟化**：虚拟 APIC（APICv）/ posted interrupts，减少中断导致的
    Exit；`irqfd`/`ioeventfd` 用 [eventfd](0758_Linux_IPC_EventFD.md)
    在内核与用户态/内核线程间直通通知。
  - **时钟**：`kvm-clock`（半虚拟化时间），见 [时间戳与 TSC](0729_Linux_Kernel_TSC.md)。
  - **脏页跟踪**：热迁移用，可借 [userfaultfd](0734_Linux_Kernel_Userfaultfd.md) 做
    post-copy。

## 观察

``` bash
lsmod | grep kvm ; ls -l /dev/kvm ; grep -E 'vmx|svm' /proc/cpuinfo | head -1
sudo cat /sys/kernel/debug/kvm/*          # 各类 exit 统计（需 debugfs）
sudo perf kvm stat record -a sleep 10 ; sudo perf kvm stat report      # 按 exit 原因统计与耗时
sudo trace-cmd record -e kvm sleep 5
virsh domstats vm1 --vcpu ; virsh dominfo vm1
cat /sys/module/kvm_intel/parameters/{nested,ept,enable_apicv}
```

## 与 Xen 对比

| 项目          | KVM                        | Xen                  |
| ----------- | -------------------------- | -------------------- |
| 架构          | 内核模块 + 普通 Linux 调度/内存      | 独立 hypervisor + Dom0 |
| 复用 Linux 能力 | **全部**（驱动、调度、cgroup、NUMA）  | Dom0 提供              |
| 现状          | 云厂商主流（AWS Nitro 基于 KVM 技术） | 逐步减少                 |

## Reference

  - [内核文档 KVM API](https://docs.kernel.org/virt/kvm/api.html)
  - [KVM 示例 kvmtool /
    kvm-hello-world](https://github.com/dpw/kvm-hello-world)
