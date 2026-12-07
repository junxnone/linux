-----

| Title     | Linux Boot Process                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:19Z`                               |
| Updated @ | `2026-12-07T03:40:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/704) |

-----

# 从加电到 login 全流程

理解一次完整启动过程，是排查启动故障、做启动优化和理解 Linux 内部的基础。以 x86-64 UEFI + GRUB + systemd
的典型服务器为例。

## 总览

``` mermaid
flowchart TD
    A["加电 CPU 复位向量 固件 UEFI"] --> B["POST 硬件自检 初始化内存 PCIe"]
    B --> C["UEFI 读取 ESP 分区 加载 shim 与 GRUB"]
    C --> D["GRUB 读配置 加载 vmlinuz 与 initramfs"]
    D --> E["内核解压 start_kernel 初始化子系统"]
    E --> F["挂载 initramfs 加载驱动 找到根设备"]
    F --> G["switch_root 到真实根文件系统 执行 /sbin/init 即 systemd"]
    G --> H["systemd 按 target 启动服务 挂载 fstab 网络"]
    H --> I["getty 或 显示管理器 登录界面 login"]
```

图中：固件→引导程序→内核→initramfs→真实根→init→服务→登录，八个环节，每个环节出错症状不同，见
[启动失败救援案例](0696_Linux_Perf_CaseBootRescue.md)。

## 各阶段

| 阶段            | 做什么                                                           | 相关                                                                     |
| ------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------- |
| 固件            | CPU 从复位向量执行 UEFI/BIOS，POST，初始化设备，按启动顺序找引导设备                   | [UEFI 与 BIOS](https://junxnone.github.io/xwiki/#/0343_X_BIOS_UEFI)     |
| Secure Boot   | 验证 shim/GRUB/内核签名                                             | [Secure Boot 与 MOK](0707_Linux_Boot_SecureBoot.md)                     |
| 引导加载程序        | GRUB 读 `grub.cfg`，用户选择内核，传递**内核参数**，加载 vmlinuz 和 initrd 到内存   | [GRUB](0360_Linux_Boot_GRUB.md)                                        |
| 内核启动          | 解压自身，`start_kernel()` 初始化调度、内存、中断、驱动，挂载 initramfs，执行 `/init`  | [start\_kernel 与早期启动](0705_Linux_Boot_StartKernel.md)                  |
| initramfs     | 临时根，含加载**存储驱动**、解密 LUKS、组装 LVM/RAID 所需工具，找到真正根并 `switch_root` | [initramfs](0361_Linux_Boot_initramfs.md)                              |
| init（systemd） | PID 1，读取 `default.target` 依赖树，并行启动服务，挂载 fstab，网络，日志           | [init 与 systemd](0362_Linux_Boot_Init.md)                              |
| 登录            | `getty` 在 tty 上运行 `login`（PAM 认证），或图形登录管理器                    | [PAM 认证](0065_Security_PAM.md)、[显示管理器](0286_Desktop_DisplayManager.md) |

## 观察每一阶段

``` bash
systemd-analyze                              # 固件、loader、内核、用户空间各花多少
systemd-analyze blame ; systemd-analyze critical-chain     # 见 [systemd-analyze](0564_Linux_systemd_Analyze.md)
journalctl -b -k | head -50                  # 内核启动日志
dmesg --time-format iso | head
cat /proc/cmdline                            # 内核参数
ls /sys/firmware/efi                         # 存在则为 UEFI 启动
efibootmgr -v                                # UEFI 启动项
lsinitramfs /boot/initrd.img-$(uname -r) | head
systemctl get-default ; systemctl list-dependencies default.target | head
last -x | head                               # 启动与关机记录，见 [last 与 lastb](0278_Tools_OS_last.md)
```

内核参数加 `debug`、`earlyprintk`、`systemd.log_level=debug` 获得更多信息，见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)。

## BIOS 与 UEFI 的区别

| 项目          | BIOS（Legacy）   | UEFI                                               |
| ----------- | -------------- | -------------------------------------------------- |
| 分区表         | MBR（引导扇区 446B） | GPT + **ESP（FAT32）**                               |
| 引导程序位置      | 磁盘前几个扇区 / 嵌入间隙 | ESP 中的 `.efi` 文件                                   |
| 启动项         | 硬盘顺序           | NVRAM 中的启动项（`efibootmgr`）                          |
| Secure Boot | 无              | 有                                                  |
| 网络启动        | PXE            | PXE/HTTP Boot，见 [PXE 网络启动](0708_Linux_Boot_PXE.md) |

## 学习路径

1.  先看
    [GRUB](0360_Linux_Boot_GRUB.md)、[initramfs](0361_Linux_Boot_initramfs.md)、[init
    与 systemd](0362_Linux_Boot_Init.md)。
2.  再看内核早期启动 [start\_kernel 与早期启动](0705_Linux_Boot_StartKernel.md)。
3.  实验：用 QEMU 启动自编译内核 + 最小 initramfs，见 [QEMU
    调试内核](0464_Driver_Debug_QEMU.md)。

## Reference

  - [Linux
    启动流程（kernel.org）](https://docs.kernel.org/admin-guide/init.html)
  - `man bootup`
