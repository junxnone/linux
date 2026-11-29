-----

| Title     | Linux Kernel Cmdline                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:19Z`                               |
| Updated @ | `2026-11-29T17:42:19Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/356) |

-----

# 内核启动参数

引导加载器（如
GRUB）在启动内核时，可以向内核传递一串**命令行参数**，用于指定根文件系统、控制台、调试选项、硬件相关开关、内存预留等。这些参数在内核启动**最早期**生效，很多问题（驱动冲突、黑屏、无法启动）都靠修改启动参数来绕过或排查。

## 查看当前参数

``` bash
cat /proc/cmdline
# BOOT_IMAGE=/boot/vmlinuz-6.8.0-45-generic root=UUID=1a2b... ro quiet splash crashkernel=512M
dmesg | grep -i 'command line'            # 启动日志中的记录，见 dmesg 文章
cat /etc/default/grub | grep CMDLINE      # 持久配置的来源
```

## 参数的两类形式

| 形式              | 例子                                                                                   | 说明                                                                                                  |
| --------------- | ------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------- |
| 内核自身参数          | `quiet`、`root=`、`nomodeset`、`mem=`                                                   | 由内核直接解析，文档见 `Documentation/admin-guide/kernel-parameters.txt`                                       |
| 模块/子系统参数        | `i915.enable_psr=0`、`nvme_core.default_ps_max_latency_us=0`、`usbcore.autosuspend=-1` | 格式为 `模块名.参数名=值`，用于**内置**模块；对作为模块加载的驱动，在 `/etc/modprobe.d/` 配置，见 [模块参数](0426_Driver_Module_Param.md) |
| 传给用户空间 init 的参数 | `systemd.unit=rescue.target`、`single`、`init=/bin/bash`                               | 内核不识别的参数（以及 `--` 之后的）会传给 init（PID 1），见 [target 与启动级别](0255_Linux_systemd_Target.md)                 |

## 临时修改（一次性）

在 GRUB 菜单上选中要启动的项，按 **`e`** 编辑，找到以 `linux`（或 `linuxefi`）开头的行，在行末添加参数，然后
`Ctrl+X`（或 `F10`）启动。**只对本次有效**，重启后恢复，适合试验和救援，见
[GRUB](0360_Linux_Boot_GRUB.md)、[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 永久修改

### Debian / Ubuntu

``` bash
sudo vim /etc/default/grub
# GRUB_CMDLINE_LINUX_DEFAULT="quiet splash intel_iommu=on"      # 普通启动项使用
# GRUB_CMDLINE_LINUX=""                                          # 所有启动项（包括恢复模式）使用
sudo update-grub                                                 # 重新生成 /boot/grub/grub.cfg
sudo reboot
cat /proc/cmdline                                                # 验证
```

### RedHat 系

``` bash
sudo grubby --update-kernel=ALL --args="intel_iommu=on"          # 添加参数
sudo grubby --update-kernel=ALL --remove-args="quiet"            # 删除
sudo grubby --info=ALL
```

### 其他引导方式

systemd-boot：`/etc/kernel/cmdline`、`/boot/loader/entries/*.conf` 的
`options` 行；嵌入式设备在 U-Boot 的 `bootargs` 环境变量里设置，见
[U-Boot](0472_Linux_Embedded_UBoot.md)。

## 常用参数

### 启动与控制台

| 参数                                                              | 作用                                                                       |
| --------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `root=UUID=...` / `root=/dev/sda2`                              | 根文件系统位置                                                                  |
| `ro` / `rw`                                                     | 以只读/读写方式挂载根（通常 `ro`，init 再 remount 为 rw）                                 |
| `rootfstype=ext4`                                               | 根文件系统类型                                                                  |
| `init=/bin/bash`                                                | 指定第一个进程（救援用，绕过 systemd）                                                  |
| `quiet` / `splash`                                              | 减少启动输出 / 显示启动画面（排错时**去掉它们**才能看到完整日志）                                     |
| `loglevel=7`、`debug`、`earlyprintk=...`                          | 提高日志级别、早期调试输出，见 [printk 与 dmesg](0459_Driver_Debug_printk.md)            |
| `console=ttyS0,115200 console=tty0`                             | 指定控制台（串口调试、服务器无显示器场景）                                                    |
| `systemd.unit=rescue.target`、`single`、`systemd.log_level=debug` | 启动到救援模式、详细 systemd 日志                                                    |
| `rd.break`、`break=premount`                                     | 在 initramfs 阶段中断，进入 shell 排错，见 [initramfs](0361_Linux_Boot_initramfs.md) |

### 硬件与驱动

| 参数                                                                        | 作用                                                                                                                             |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `nomodeset`                                                               | 禁用内核显卡模式设置，用基础显示驱动；**黑屏/显卡驱动问题**的首选排查手段，见 [桌面显示问题](0095_Ubuntu_Issues_DesktopDisplay.md)、[DRM 与 KMS](0453_Driver_Media_DRM.md) |
| `nouveau.modeset=0`、`nvidia-drm.modeset=1`                                | 开关特定显卡驱动模式，见 [NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)                                                                |
| `acpi=off`、`acpi_osi=`、`noapic`、`pci=nomsi`                               | 绕过 ACPI/中断/PCI 相关的硬件兼容问题，见 [ACPI](0440_Driver_Model_ACPI.md)                                                                   |
| `nomodeset`、`i915.modeset=0`                                              | 同上，针对 Intel 显卡                                                                                                                 |
| `usbcore.autosuspend=-1`                                                  | 禁用 USB 自动挂起（解决设备断连）                                                                                                            |
| `libata.force=...`、`nvme_core.default_ps_max_latency_us=0`                | 磁盘/NVMe 省电相关问题                                                                                                                 |
| `intel_pstate=disable`、`intel_idle.max_cstate=1`、`processor.max_cstate=1` | 调整 CPU 频率/睡眠状态，见 [turbostat](0314_Tools_OS_turbostat.md)                                                                       |

### 内存与性能

| 参数                                                        | 作用                                                                            |
| --------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `mem=4G`                                                  | 限制可用内存（模拟小内存）                                                                 |
| `crashkernel=512M`                                        | 为 kdump 预留内存，见 [kdump 与 crash](0351_Linux_Debug_kdump.md)                     |
| `hugepagesz=1G hugepages=16`、`transparent_hugepage=never` | 大页配置，见 [大页与透明大页](0387_Linux_Kernel_Memory_HugePage.md)                        |
| `isolcpus=2-7`、`nohz_full=2-7`、`rcu_nocbs=2-7`            | CPU 隔离、无节拍运行（实时/低延迟），见 [CPU 亲和与 NUMA 调度](0375_Linux_Kernel_Sched_Affinity.md) |
| `numa=off`                                                | 关闭 NUMA                                                                       |
| `mitigations=off`                                         | 关闭 CPU 漏洞缓解（提高性能，**降低安全性**，慎用）                                                |
| `threadirqs`、`preempt=full`                               | 中断线程化、抢占模型选择，见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                     |
| `cgroup_no_v1=all`、`systemd.unified_cgroup_hierarchy=1`   | 使用 cgroup v2，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)           |

### 虚拟化与安全

| 参数                                                 | 作用                                                                   |
| -------------------------------------------------- | -------------------------------------------------------------------- |
| `intel_iommu=on iommu=pt`、`amd_iommu=on`           | 启用 IOMMU（设备直通 VFIO），见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md) |
| `kvm.ignore_msrs=1`                                | KVM 对未知 MSR 的处理                                                      |
| `selinux=0`、`enforcing=0`、`apparmor=0`、`security=` | 关闭/调整 LSM，见 [SELinux 与 AppArmor](0288_Security_SELinux.md)           |
| `module.sig_enforce=1`、`lockdown=integrity`        | 模块签名与内核锁定，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md)          |
| `audit=1`                                          | 启用审计，见 [审计 auditd](0291_Security_auditd.md)                          |

## 参数传递流程

``` mermaid
flowchart LR
    A["/etc/default/grub 或 grubby 配置"] -->|"update-grub"| B["/boot/grub/grub.cfg 中的 linux 行"]
    B --> C["GRUB 启动内核 并传入命令行"]
    C --> D["内核早期解析 __setup 和 early_param"]
    D --> E["未识别参数 传给 init 进程 PID 1"]
    D --> F["模块参数 模块名.参数 传给内置驱动"]
```

图中：

  - 配置先写入 GRUB 的配置文件，GRUB 启动内核时把命令行放到内存里交给内核。
  - 内核在启动早期解析自己认识的参数（`early_param`、`__setup`），**不认识的**会传给 init（如
    `systemd.*`），模块参数传给对应的内置驱动。
  - 修改持久配置后一定要**执行 `update-grub` 并重启**才生效。

## 验证与排错

``` bash
cat /proc/cmdline                         # 是否包含新参数
dmesg | grep -iE 'unknown kernel command line|Unknown command line'
# Unknown kernel command line parameters "foo=bar", will be passed to user space.
sysctl -a 2>/dev/null | head              # 运行期参数，见 sysctl 文章
cat /sys/module/i915/parameters/*         # 模块当前参数值
```

提示 "Unknown kernel command line
parameters"，表示该参数内核不识别（拼写错或版本不支持），会被传给用户空间（通常无害，但说明可能没生效）。

## 注意事项

1.  **一次改一个参数**，出问题易定位；先用 GRUB 临时修改验证，确认有效再持久化。
2.  多个参数以**空格**分隔，值含空格要加引号；顺序一般无关（例外：`console=` 最后一个是主控制台）。
3.  修改前保留一个能启动的条目；错误的 `root=`、`init=` 会导致无法启动，需要救援，见
    [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。
4.  参数是否存在/含义随内核版本变化，以对应版本的 `kernel-parameters.txt` 为准，见
    [内核源码树与版本](0353_Linux_Kernel_Source.md)。
5.  与 `sysctl`（运行期可调的 `/proc/sys`）不同，启动参数**只在启动时**读取，见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)。

## 常见问题

1.  **改了 `/etc/default/grub` 不生效**：忘了 `sudo update-grub`；或改成了
    `GRUB_CMDLINE_LINUX_DEFAULT` 而恢复模式条目只读 `GRUB_CMDLINE_LINUX`。
2.  **`quiet splash` 导致看不到错误**：排错时去掉。
3.  **`/etc/default/grub.d/*.cfg` 覆盖了设置**：云镜像/发行版的片段文件优先，检查该目录。
4.  **云主机/容器的参数**：云厂商镜像可能在
    `/etc/default/grub.d/50-cloudimg-settings.cfg` 设置串口控制台等。
5.  **UEFI 与 BIOS**：配置位置不同（`grub.cfg` 在 `/boot/grub` 或
    `/boot/efi/EFI/...`），`update-grub` 会处理。

## 相关文章

  - [GRUB](0360_Linux_Boot_GRUB.md)
  - [sysctl 参数](0357_Linux_Kernel_sysctl.md)
  - [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
  - [启动信息](0061_Tools_OS_ShowBootInfo.md)
