-----

| Title     | Linux Kernel Build                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:14Z`                               |
| Updated @ | `2026-11-29T17:42:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/355) |

-----

# 编译与安装内核

自己编译内核可以：使用最新/特定版本、启用或裁剪功能、加入补丁、为嵌入式设备定制。流程是：**获取源码 → 配置 → 编译 →
安装模块与内核映像 → 更新引导 → 重启验证**。配置见 [内核配置
menuconfig](0354_Linux_Kernel_Config.md)，升级发行版内核（不自己编译）见
[内核升级](0073_Tools_OS_KernelUpgrade.md)。**操作前确保能进入旧内核（保留旧版本），并有恢复手段**，见
[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 整体流程

``` mermaid
flowchart TD
    A["准备依赖：编译工具链 与 库"] --> B["获取源码 kernel.org"]
    B --> C["配置：复制 /boot/config 然后 olddefconfig menuconfig"]
    C --> D["make -j 编译 vmlinux bzImage 与模块"]
    D --> E["make modules_install：安装模块到 /lib/modules/版本"]
    E --> F["make install：安装 vmlinuz initramfs System.map 并更新 GRUB"]
    F --> G["重启 选择新内核 uname -r 验证"]
```

图中：

  - 编译产物主要有三类：内核映像（`arch/x86/boot/bzImage`）、模块（`.ko`）、符号表（`System.map`、`vmlinux`）。
  - 安装阶段把它们放到 `/boot` 和 `/lib/modules/<version>/`，生成
    [initramfs](0361_Linux_Boot_initramfs.md)，更新
    [GRUB](0360_Linux_Boot_GRUB.md) 菜单。
  - 关键结论：**新内核装到 `/boot` 旁边，旧内核仍在**，出问题可以从 GRUB 选旧内核启动。

## 1\. 安装依赖

``` bash
# Debian / Ubuntu
sudo apt install build-essential libncurses-dev bison flex libssl-dev libelf-dev bc dwarves \
                 libdw-dev rsync cpio zstd pahole fakeroot
# RedHat 系
sudo dnf group install "Development Tools"
sudo dnf install ncurses-devel bison flex elfutils-libelf-devel openssl-devel dwarves
```

编译器版本需满足内核要求（`Documentation/process/changes.rst`）。见 [gcc 与
make](0242_Tools_gcc.md)。磁盘空间：源码约 1.5 GB，编译产物（带调试信息）可达 20 GB 以上，见 [du
df](0226_Tools_File_DiskUsage.md)。

## 2\. 获取源码并配置

``` bash
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.8.12.tar.xz
tar xf linux-6.8.12.tar.xz && cd linux-6.8.12
cp /boot/config-$(uname -r) .config
make olddefconfig
scripts/config --set-str LOCALVERSION "-custom"          # 给版本加后缀，避免覆盖发行版内核
scripts/config --disable SYSTEM_TRUSTED_KEYS --disable SYSTEM_REVOCATION_KEYS
scripts/config --disable DEBUG_INFO                      # 可选：不要调试信息，大幅减小体积和时间
make menuconfig                                          # 可选：进一步调整
```

加速并精简：`make localmodconfig` 只编译当前加载的模块。

## 3\. 编译

``` bash
make -j"$(nproc)"                         # 并行编译，耗时从十几分钟到几小时
make -j"$(nproc)" LOCALVERSION=-custom    # 也可命令行指定
make -j"$(nproc)" 2>&1 | tee build.log    # 同时保存日志，见 tee 文章
```

常见目标：

| 命令                                                      | 产物                                                      |
| ------------------------------------------------------- | ------------------------------------------------------- |
| `make`（默认）                                              | `vmlinux`（未压缩）、`arch/x86/boot/bzImage`（压缩映像）、`*.ko` 模块  |
| `make bzImage`                                          | 只编译内核映像                                                 |
| `make modules`                                          | 只编译模块                                                   |
| `make -C . M=drivers/net/ethernet/intel/e1000e modules` | 只编译某目录的模块（开发驱动，见 [最小内核模块](0424_Driver_Module_Hello.md)） |
| `make clean` / `mrproper` / `distclean`                 | 清理编译产物 / 清理并删除 `.config` / 再清理备份文件                      |

加速手段：`ccache`（`make CC="ccache gcc"`）、`-j$(nproc)`、关闭调试信息、`make V=1`
查看完整命令。

### 打包成 deb/rpm（推荐，便于卸载）

``` bash
make -j"$(nproc)" bindeb-pkg LOCALVERSION=-custom          # 生成 ../linux-image-*.deb 与 linux-headers-*.deb
sudo dpkg -i ../linux-image-6.8.12-custom_*.deb ../linux-headers-6.8.12-custom_*.deb     # 见 dpkg 文章
# RedHat 系：make -j$(nproc) binrpm-pkg
```

打成包安装，可用 `dpkg -r`/`apt remove` 干净卸载，比 `make install` 更易管理。

## 4\. 安装（传统方式）

``` bash
sudo make modules_install            # 安装模块到 /lib/modules/6.8.12-custom/
sudo make install                    # 复制 vmlinuz、System.map、config 到 /boot，生成 initramfs，更新引导
# 等价地手动：
#   sudo cp arch/x86/boot/bzImage /boot/vmlinuz-6.8.12-custom
#   sudo cp System.map /boot/System.map-6.8.12-custom
#   sudo cp .config /boot/config-6.8.12-custom
#   sudo update-initramfs -c -k 6.8.12-custom        # 生成 initramfs，见 initramfs 文章
#   sudo update-grub                                  # 更新 GRUB 菜单
```

`make install` 会调用发行版的 `installkernel`/`/sbin/installkernel`
脚本，自动完成上述步骤。检查：

``` bash
ls -l /boot | grep custom
ls /lib/modules/
grep -E 'menuentry|submenu' /boot/grub/grub.cfg | head
```

## 5\. 重启验证

``` bash
sudo reboot
uname -r                                  # 应显示 6.8.12-custom
dmesg -T | head -50                       # 启动日志，见 dmesg 文章
dmesg --level=err,warn                    # 有无错误
lsmod | head                              # 模块加载情况，见 insmod rmmod modprobe
journalctl -b -p err                      # 见 journalctl 文章
```

若新内核无法启动，重启时在 GRUB 的 "Advanced options" 中选择旧内核，修复后再试；默认内核的设置见
[设置默认内核](0114_Ubuntu_SetDefaultKernel.md)。

## 在虚拟机里试验（推荐）

在真机上直接试错成本高，可先用 QEMU 直接启动编译出的内核：

``` bash
qemu-system-x86_64 -enable-kvm -m 2G -smp 2 -kernel arch/x86/boot/bzImage \
    -append "console=ttyS0 root=/dev/vda rw" -drive file=rootfs.img,if=virtio,format=raw -nographic
```

配合 [QEMU 调试内核](0464_Driver_Debug_QEMU.md) 与 [KVM 与
QEMU](0298_Linux_Virtualization_KVM.md) 开发内核非常高效，不需要反复重启物理机。

## 安全启动（Secure Boot）

开启 Secure Boot 的机器只会加载**签名**的内核与模块。自己编译的内核需要：

  - 暂时关闭 Secure Boot（不推荐长期）；或
  - 生成自己的密钥，用 `mokutil` 注册 MOK，并用 `sbsign`/`kmodsign` 签名内核与模块。

外部模块（DKMS 的 NVIDIA 驱动）同样需要签名，见 [DKMS](0428_Driver_Module_DKMS.md)。

## 清理旧内核

``` bash
dpkg --list | grep linux-image                     # 已装内核，见 dpkg 文章
sudo apt remove linux-image-6.8.12-custom           # 卸载（保留至少一个能启动的内核）
sudo rm -rf /lib/modules/6.8.12-custom /boot/*6.8.12-custom   # 手动安装的需手动清理，慎重
sudo update-grub
du -sh /lib/modules/*                               # 占用，见 du df
```

## 常见问题

1.  **编译报错缺少头文件/工具**：按错误提示安装对应开发包（如 `libssl-dev`、`libelf-dev`、`dwarves`
    提供 `pahole`）。
2.  **`No rule to make target
    'debian/canonical-certs.pem'`**：清空证书配置项，见上文。
3.  **编译很慢/磁盘占满**：关闭 `DEBUG_INFO`、使用 `localmodconfig`、ccache、增加并行度。
4.  **新内核无 root 文件系统**：根盘驱动/文件系统未编译进内核且 initramfs 缺失，见
    [initramfs](0361_Linux_Boot_initramfs.md)。
5.  **启动后网卡/显卡驱动缺失**：模块没有装到对应版本目录，或第三方驱动（NVIDIA）需要重新编译，见 [NVIDIA
    驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)。
6.  **版本号冲突覆盖了发行版内核**：设置 `LOCALVERSION`，避免与现有 `/lib/modules/<ver>` 同名。
7.  **想应用补丁**：`patch -p1 < x.patch` 或 `git am`，见 [diff 与
    patch](0231_Tools_Text_diff.md)。

## 相关文章

  - [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
  - [内核源码树与版本](0353_Linux_Kernel_Source.md)
  - [内核升级](0073_Tools_OS_KernelUpgrade.md)
  - [initramfs](0361_Linux_Boot_initramfs.md)
