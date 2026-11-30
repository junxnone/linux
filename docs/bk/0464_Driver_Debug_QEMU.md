-----

| Title     | Driver Debug QEMU                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:27Z`                               |
| Updated @ | `2026-11-30T03:38:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/464) |

-----

# QEMU 调试内核

调试内核最方便的环境是**虚拟机**：崩溃了重启只要一秒，不会损坏真实机器，还能直接把 **gdb 接到 QEMU
的内置调试存根**，不需要串口线、不需要第二台机器。流程：用 QEMU
直接启动自己编译的内核（`-kernel`）加一个最小 initramfs，gdb
连上去设断点。虚拟化基础见
[KVM](0298_Linux_Virtualization_KVM.md)，kgdb 对比见
[kgdb](0463_Driver_Debug_kgdb.md)。

## 整体思路

``` mermaid
flowchart TD
    A["编译内核 带调试信息 vmlinux 与 bzImage"] --> B["制作最小 rootfs initramfs busybox 或 buildroot"]
    B --> C["qemu-system-x86_64 -kernel bzImage -initrd -append -s"]
    C --> D["QEMU 暴露 gdb 存根 tcp 1234"]
    D --> E["gdb vmlinux 然后 target remote :1234"]
    E --> F["断点 单步 查看 变量 与 内核数据结构"]
```

图中：

  - QEMU 的 `-s` 在 **TCP 1234** 打开 gdb 存根，`-S` 让虚拟机启动时**暂停在第一条指令**等 gdb。
  - 不需要磁盘镜像：`-kernel` 直接加载内核，`-initrd` 提供一个最小根文件系统，几秒内启动。
  - gdb 读取 `vmlinux` 获取符号与源码，所有断点/变量显示与调试普通程序一致。

## 步骤

### 1\. 编译带调试信息的内核

``` bash
cd linux
make defconfig
./scripts/config -e DEBUG_INFO -e DEBUG_INFO_DWARF5 -e GDB_SCRIPTS -e FRAME_POINTER -d RANDOMIZE_BASE -e DEBUG_KERNEL
./scripts/config -e VIRTIO_PCI -e VIRTIO_BLK -e VIRTIO_NET -e 9P_FS -e NET_9P_VIRTIO -e SERIAL_8250_CONSOLE
make olddefconfig && make -j$(nproc)
ls -lh vmlinux arch/x86/boot/bzImage                # vmlinux 带符号（大），bzImage 用于启动
```

关键项：`DEBUG_INFO`、**关闭
`RANDOMIZE_BASE`（KASLR）**，否则符号地址与运行时不一致，断点无效。配置与编译见
[内核配置](0354_Linux_Kernel_Config.md)、[编译与安装内核](0355_Linux_Kernel_Build.md)。

### 2\. 制作最小 initramfs

``` bash
# 用 busybox 静态编译版本
mkdir -p rootfs/{bin,sbin,etc,proc,sys,dev}
cp /usr/bin/busybox rootfs/bin/ && ( cd rootfs/bin && for c in sh ls cat mount insmod rmmod dmesg ps; do ln -sf busybox $c; done )
cat > rootfs/init <<'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t devtmpfs none /dev
echo "Booted: $(uname -r)"
exec /bin/sh
EOF
chmod +x rootfs/init
( cd rootfs && find . | cpio -o -H newc | gzip > ../initramfs.cpio.gz )      # 见 initramfs 文章
```

更完整的方案可使用 [Buildroot](0471_Linux_Embedded_Buildroot.md) 生成 rootfs，或
`virtme-ng`（`vng`）一条命令启动当前内核树：`vng --build; vng`，见
[initramfs](0361_Linux_Boot_initramfs.md)。

### 3\. 启动 QEMU（暂停等待调试器）

``` bash
qemu-system-x86_64 \
  -kernel arch/x86/boot/bzImage \
  -initrd initramfs.cpio.gz \
  -append "console=ttyS0 nokaslr root=/dev/ram0 rdinit=/init" \
  -nographic -m 1G -smp 2 \
  -s -S                      # -s = -gdb tcp::1234 ；-S = 启动时暂停 CPU
# 若支持 KVM 加速可加 -enable-kvm（注意：使用 KVM 时硬件断点需 -cpu host 并用 hbreak，软件断点可能不稳定）
```

退出 QEMU：`Ctrl-A` 然后 `x`（`-nographic` 模式）。

### 4\. 连接 gdb

``` bash
gdb vmlinux
(gdb) target remote :1234
(gdb) hbreak start_kernel                   # 早期用硬件断点（KVM 下尤其）
(gdb) c
(gdb) bt
(gdb) b do_sys_openat2                     # 软件断点（TCG 模式）
(gdb) c
(gdb) p $lx_current().comm                 # 当前进程名（GDB_SCRIPTS 提供的 helper）
(gdb) lx-dmesg                              # 内核日志
(gdb) lx-ps ; lx-lsmod
(gdb) lx-symbols ./                         # 加载模块符号（模块加载后）
```

`.gdbinit` 需允许加载 `scripts/gdb/vmlinux-gdb.py`：`add-auto-load-safe-path
/path/to/linux`。

## 调试内核模块

``` bash
# 开发机：用 9p 共享或把 .ko 放进 initramfs，在虚拟机里 insmod
qemu-system-x86_64 ... -virtfs local,path=$PWD/mods,mount_tag=mods,security_model=none
# 虚拟机内
mkdir /mnt && mount -t 9p mods /mnt && insmod /mnt/mydrv.ko
# gdb 中
(gdb) lx-symbols /path/to/mods              # 自动获取模块加载地址并加载符号
(gdb) b my_read
(gdb) c
# 在虚拟机里触发：cat /dev/mydev   →   gdb 命中断点
```

要点：模块符号需要它被加载后才有地址；`lx-symbols` 会在新模块加载时自动更新（它会在 `load_module` 上设置钩子）。

## 模拟硬件

QEMU 提供大量可模拟设备，便于为自己的驱动搭测试环境：

| 设备          | 参数                                                       | 用途                                                                       |
| ----------- | -------------------------------------------------------- | ------------------------------------------------------------------------ |
| virtio 块/网卡 | `-drive if=virtio` `-netdev user,... -device virtio-net` | 高性能半虚拟化，见 [KVM](0298_Linux_Virtualization_KVM.md)                        |
| PCI 设备      | `-device edu`（教学 PCI 设备）、`-device pci-testdev`           | 练习 PCI 驱动，见 [PCIe](0446_Driver_Hardware_PCIe.md)                         |
| I2C/SPI 外设  | 在 ARM 板 `-machine`（如 `virt`）上挂载模拟器件                      | 练习 [I2C](0443_Driver_Hardware_I2C.md)、[SPI](0444_Driver_Hardware_SPI.md) |
| NVMe        | `-device nvme,drive=...,serial=...`                      | 存储驱动                                                                     |
| USB         | `-device usb-ehci -device usb-kbd`                       | USB 驱动                                                                   |
| 自定义设备       | 用 QEMU 的 QOM 写一个模拟设备                                     | 为私有硬件写驱动                                                                 |

``` bash
# ARM64 内核调试示例
qemu-system-aarch64 -M virt -cpu cortex-a57 -m 1G -nographic \
  -kernel arch/arm64/boot/Image -initrd initramfs.cpio.gz -append "console=ttyAMA0 nokaslr" -s -S
gdb-multiarch vmlinux -ex 'target remote :1234'
```

## 实用技巧

  - **快照**：`-snapshot` 或 `savevm`/`loadvm`，调试复现步骤时反复回到同一状态。
  - **反向调试**：QEMU 的 record/replay（`-icount
    shift=auto,rr=record,rrfile=...`）可确定性重放，gdb `reverse-continue`
    往回执行，调试偶发 bug 极有价值。
  - **串口日志**：`-serial file:out.log`，崩溃的完整日志落盘。
  - **kdump 测试**：虚拟机里 `echo c > /proc/sysrq-trigger` 触发 panic，练习
    [kdump](0351_Linux_Debug_kdump.md) 与 `crash`。
  - **加载特定 ACPI/设备树**：ARM `-dtb`，调试设备树驱动，见
    [设备树](0439_Driver_Model_DeviceTree.md)。
  - **打印早期日志**：`-append "earlyprintk=serial,ttyS0 debug"`，见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## 常见问题

1.  **断点不命中**：KASLR 没关（`nokaslr`）；软件断点在 KVM 下失效用 `hbreak`；vmlinux 与启动的
    bzImage 不是同一构建。
2.  **gdb 连接超时**：端口占用，QEMU 没带 `-s`；用 `-gdb tcp::1235` 换端口。
3.  **启动卡在 `Kernel panic - not syncing: VFS: Unable to mount root
    fs`**：没有 `-initrd` 或 initramfs 里缺 `/init`，见
    [initramfs](0361_Linux_Boot_initramfs.md)。
4.  **`-nographic` 下没有输出**：缺 `console=ttyS0`。
5.  **想调试模块 init**：`lx-symbols` 加载后在 `my_init` 设断点，再 `insmod`。
6.  **QEMU 运行很慢**：不使用 KVM 是 TCG 软件模拟；调试时可接受，需速度时
    `-enable-kvm`（WSL/嵌套虚拟化可能不可用）。

## 相关文章

  - [kgdb](0463_Driver_Debug_kgdb.md)
  - [KVM](0298_Linux_Virtualization_KVM.md)
  - [oops 与 panic 分析](0462_Driver_Debug_Oops.md)
  - [Buildroot](0471_Linux_Embedded_Buildroot.md)
