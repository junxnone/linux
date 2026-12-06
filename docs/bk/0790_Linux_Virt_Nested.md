-----

| Title     | Linux Virt Nested                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:04:21Z`                               |
| Updated @ | `2026-12-06T04:04:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/790) |

-----

# 嵌套虚拟化

**嵌套虚拟化（nested virtualization）** 指**在虚拟机里再运行虚拟机**：L0 是物理机上的
hypervisor，L1 是客户机（里面也运行 KVM），L2 是 L1 里的客户机。用于**云上跑 KVM/Docker
Desktop/Android 模拟器/CI**、开发测试 hypervisor、实验环境（Vagrant、minikube，见 [kind 与
minikube](0618_Linux_Container_kindMinikube.md)）。

## 层次

``` mermaid
flowchart TD
    A["L0 物理机 KVM 真实硬件 VT-x"] --> B["L1 客户机 也运行 KVM 看到虚拟的 VMX"]
    B --> C["L2 客户机 嵌套 VM"]
    C -.VM Exit 先到 L0.-> A
    A -.L0 判断 转发给 L1 hypervisor 处理.-> B
```

图中：真实硬件只有一层。L2 的 VM Exit 先到 **L0**，L0 判断是否应该由 **L1** 处理，如是就**模拟一次到 L1 的
VM Exit**；因此嵌套虚拟化需要 L0 **模拟 VMX 指令与 VMCS**（VMCS12 → VMCS02 合成）。

## 启用

``` bash
# L0 宿主（Intel）
cat /sys/module/kvm_intel/parameters/nested          # Y 或 1（新内核默认开启）
sudo modprobe -r kvm_intel && sudo modprobe kvm_intel nested=1
echo 'options kvm_intel nested=1' | sudo tee /etc/modprobe.d/kvm-nested.conf
# AMD：kvm_amd nested=1
# QEMU/libvirt：CPU 模型需包含 vmx
#   -cpu host   或 libvirt: <cpu mode='host-passthrough'/>
# L1 客户机内验证
grep -c -E 'vmx|svm' /proc/cpuinfo ; ls /dev/kvm
virt-host-validate qemu
```

云上：AWS（.metal 或支持嵌套的实例）、GCP（需启用嵌套虚拟化选项）、Azure（Dv3/Ev3 等）、阿里云（部分规格）。

## 性能代价

| 开销来源       | 说明                                                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------------------------------------- |
| VM Exit 放大 | L2 的一次 Exit 要经 L0 → L1 → L0（多次 VMREAD/VMWRITE 触发 Exit），CPU 密集通常损耗 5–15%，**IO/特权指令密集可到 2–10 倍慢**                             |
| 内存虚拟化      | **EPT-on-EPT**：L0 把 L1 的 EPT（EPT12）与自己的（EPT01）**合并成 EPT02**（影子 EPT）；L1 修改 EPT 要陷入 L0，见 [VT-x 与 EPT](0785_Linux_Virt_EPT.md) |
| 设备 I/O     | L2 virtio 后端在 L1 QEMU 里，数据再经 L1→L0，路径长，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md)                                           |
| 中断         | APICv 嵌套支持有限                                                                                                                |

优化：L1 给 L2 用**大页**、`virtio` 设备、减少 Exit 频繁的设备；对 L2 使用 `-cpu host`；L0 开
**VMCS shadowing**（硬件加速 VMREAD/VMWRITE，减少 Exit）；AMD 用 **NPT**
嵌套、`nested=1`。

## 限制

  - 并非所有硬件特性嵌套可用：**PML、APICv、posted interrupts、SGX、SEV/TDX
    机密计算**嵌套支持有限或没有。
  - **热迁移**：含嵌套 VM 的虚拟机迁移复杂（需保存 L1 的 VMX 状态，QEMU 5.x+ 支持，但不稳）。
  - 安全：L1 获得 hypervisor 能力，攻击面增加；云厂商常默认关闭。
  - 稳定性：不同 L0/L1 内核版本组合可能有 bug，需要保持内核较新。
  - ARM：KVM/arm64 嵌套（NV）从 6.x 开始支持，较新。
  - 替代方案：**容器**（轻量，无需嵌套）、**Firecracker/Kata 在裸金属**、云厂商的 `.metal`
    实例、Windows WSL2（Hyper-V 嵌套）。

## 典型场景

``` bash
# 在云虚拟机中运行 KVM 虚拟机
sudo apt install qemu-kvm libvirt-daemon-system virtinst
virt-install --name l2 --memory 2048 --vcpus 2 --disk size=10 --cdrom ubuntu.iso --os-variant ubuntu22.04
# 在 CI 里运行 Android 模拟器 / minikube --driver=kvm2
# 在 WSL2 中使用 KVM：需 nestedVirtualization=true（.wslconfig）
```

KVM 基本使用见 [KVM 与
QEMU](0298_Linux_Virtualization_KVM.md)、[libvirt](0299_Linux_Virtualization_libvirt.md)，原理见
[KVM 实现原理](0784_Linux_Virt_KVMImpl.md)。

## 排错

| 现象                      | 原因                                   |
| ----------------------- | ------------------------------------ |
| L1 里没有 `/dev/kvm`       | L0 未开启 nested，或云厂商不支持，或 CPU 模型未带 vmx |
| L2 很慢或启动失败              | 用了 TCG（纯软件模拟）；确认 `-enable-kvm` 生效    |
| L1 崩溃/重启                | 内核 bug，升级 L0/L1                      |
| `kvm: disabled by bios` | 物理机 BIOS 关闭 VT-x                     |

## Reference

  - [内核文档 nested
    VMX](https://docs.kernel.org/virt/kvm/x86/nested-vmx.html)
  - [KVM nested guests (QEMU
    docs)](https://www.linux-kvm.org/page/Nested_Guests)
