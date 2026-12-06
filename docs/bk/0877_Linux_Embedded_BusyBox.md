-----

| Title     | Linux Embedded BusyBox                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:48Z`                               |
| Updated @ | `2026-12-06T04:40:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/877) |

-----

# BusyBox

**BusyBox** 把**数百个常用 Unix
命令**（`ls`、`cp`、`grep`、`sh`、`mount`、`ifconfig`、`init`…）**合并成一个可执行文件**，体积通常
**1 MB 以内**。是\*\*嵌入式
Linux、initramfs、救援系统、容器基础镜像（busybox、Alpine）\*\*的"瑞士军刀"，有"嵌入式
Linux 的瑞士军刀"之称。构建系统见 [Buildroot](0471_Linux_Embedded_Buildroot.md)。

## 工作方式：多调用二进制

``` mermaid
flowchart LR
    A["/bin/busybox 一个二进制 内含 ls cp sh 等 applet"] --> B["符号链接 /bin/ls to busybox /bin/cp to busybox"]
    B --> C["执行 ls 实际运行 busybox argv0 为 ls"]
    C --> D["busybox 读取 argv0 分派 到 对应 applet"]
```

图中：所有命令是指向同一个 `busybox` 的**符号链接（或硬链接）**；程序根据 **`argv[0]`（被调用的名字）**决定执行哪个
applet。因此**共享代码、体积极小**。

``` bash
busybox --list | head ; busybox --help | head -20
busybox ls -l /
busybox --install -s /target/bin                    # 在目录创建所有 applet 的符号链接
ls -l /bin/ls                                       # lrwxrwxrwx ... /bin/ls -> busybox
busybox | head -3                                    # 版本、编译选项
```

## 配置与构建

``` bash
wget https://busybox.net/downloads/busybox-1.36.1.tar.bz2 ; tar xf busybox-*.tar.bz2 ; cd busybox-*
make defconfig                                       # 默认配置；allnoconfig 为最小
make menuconfig                                      # 选 applet 与特性，类似内核 Kconfig，见 [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
#  Settings → Build static binary (no shared libs)  静态链接（initramfs 推荐，不依赖 libc）
make CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc)     # 交叉编译，见 [交叉编译工具链](0872_Linux_Embedded_Toolchain.md)
make CROSS_COMPILE=aarch64-linux-gnu- CONFIG_PREFIX=./_install install     # 输出 _install/ 带链接
file busybox ; ls -l busybox                         # 静态链接约 1–2 MB（含全部 applet）
```

| 配置                                               | 说明                                                                                 |
| ------------------------------------------------ | ---------------------------------------------------------------------------------- |
| 静态 vs 动态                                         | 静态：无依赖，适合 initramfs/救援；动态：共享 libc，rootfs 体积更小                                      |
| 裁剪 applet                                        | 只保留需要的（几百 KB）；关闭 `FEATURE_*` 减小体积                                                  |
| musl vs glibc                                    | 静态 + musl 更小，见 [Alpine Linux](0480_Linux_Distro_Alpine.md)                         |
| `FEATURE_PREFER_APPLETS`、`FEATURE_SH_STANDALONE` | `ash` 内部优先调用 applet，不 fork                                                         |
| `INSTALL_APPLET_SYMLINKS` / HARDLINKS            | 链接方式                                                                               |
| setuid applet                                    | `su`、`passwd`、`mount` 需 setuid root（`CONFIG_FEATURE_SUID`），默认读 `/etc/busybox.conf` |

## 常用 applet 与限制

| 类别    | 例子                                                                          | 与 GNU 差异                                                                                   |
| ----- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Shell | `ash`（Almquist shell，POSIX）                                                 | 无 bash 扩展（数组、`[[ ]]`、进程替换）；脚本写 POSIX sh，见 [脚本最佳实践与模板](0517_Tools_Shell_Script_Template.md) |
| 文件    | `ls cp mv rm ln find tar gzip`                                              | 选项**少于** GNU（如 `find -printf`、`cp --reflink`、`sed -E` 有限、`date -d` 受限）                     |
| 文本    | `grep sed awk sort uniq vi`                                                 | `awk` 简化，`vi` 精简                                                                           |
| 系统    | `mount umount init getty login ps top free dmesg syslogd klogd mdev udhcpc` |                                                                                            |
| 网络    | `ifconfig ip route wget nc telnetd httpd ping udhcpc ntpd`                  |                                                                                            |
| 嵌入式   | `mdev`（设备热插拔）、`modprobe insmod`、`switch_root`、`pivot_root`                  |                                                                                            |

对照
[Shell](0134_Tools_Shell.md)、[文本工具总览](0078_Tools_Text.md)、[文件工具总览](0077_Tools_File.md)（GNU
版）：BusyBox 命令选项是子集，脚本要在目标环境验证。

## 最小系统（initramfs）

``` bash
mkdir -p rootfs/{bin,sbin,etc,proc,sys,dev,tmp,usr/bin,usr/sbin}
cp -a _install/* rootfs/
cat > rootfs/init <<'EOF'
#!/bin/busybox sh
mount -t proc none /proc ; mount -t sysfs none /sys ; mount -t devtmpfs none /dev
echo "Hello from BusyBox"
exec /bin/sh
EOF
chmod +x rootfs/init
(cd rootfs && find . | cpio -o -H newc | gzip) > initramfs.cpio.gz
qemu-system-x86_64 -kernel bzImage -initrd initramfs.cpio.gz -append "console=ttyS0" -nographic     # 见 [QEMU 调试内核](0464_Driver_Debug_QEMU.md)
```

内核启动 `rdinit=/init`，见
[initramfs](0361_Linux_Boot_initramfs.md)、[启动流程](0704_Linux_Boot_Process.md)。

## init 系统与设备管理

`/etc/inittab`（BusyBox init，类似 SysV 简化版）：

``` text
::sysinit:/etc/init.d/rcS
ttyS0::respawn:/sbin/getty -L ttyS0 115200 vt100
::ctrlaltdel:/sbin/reboot
::shutdown:/bin/umount -a -r
```

**`mdev`**：BusyBox 的轻量 udev（设置 `/proc/sys/kernel/hotplug` 或 `mdev -s` 扫描
`/sys`，规则 `/etc/mdev.conf`），对比 [udev
规则](0438_Driver_Model_udev.md)；`udhcpc` 为 DHCP 客户端，见 [DHCP 与
dnsmasq](0583_Tools_Networks_DHCPdnsmasq.md)；`syslogd/klogd` 对应
[rsyslog](0275_Tools_OS_rsyslog.md)。

## 用途对比与取舍

| 场景                           | 说明                                                                                                         |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
| 嵌入式 rootfs                   | 体积小；对比完整 GNU coreutils（数 MB–十几 MB）                                                                         |
| initramfs、救援                 | 单文件静态，几乎零依赖                                                                                                |
| **容器镜像**（`busybox`、`alpine`） | 极小基础镜像，见 [Alpine Linux](0480_Linux_Distro_Alpine.md)、[Dockerfile 最佳实践](0612_Linux_Container_Dockerfile.md) |
| 嵌入式调试                        | 板子上 `busybox` 提供应急命令                                                                                       |
| 不适合                          | 需要完整 GNU 行为的复杂脚本、构建环境；此时用 GNU coreutils（`toybox` 是类似的 BSD 许可替代，Android 用）                                  |

## 许可与安全

  - BusyBox 使用 **GPLv2**：发布含 BusyBox 的产品需提供源码；合规工具
    `busybox.net/license`。
  - 以 root 运行的服务（`telnetd`、`httpd`）要谨慎；定期更新修复 CVE。
  - 裁掉不需要的 applet，减少攻击面（如 `telnetd`、`ftpd`）。

## Reference

  - [BusyBox](https://busybox.net/)
  - [BusyBox 命令列表](https://busybox.net/downloads/BusyBox.html)
