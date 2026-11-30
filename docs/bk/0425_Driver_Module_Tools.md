-----

| Title     | Driver Module Tools                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:13Z`                               |
| Updated @ | `2026-11-30T03:10:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/425) |

-----

# insmod rmmod modprobe

管理内核模块的命令来自 **kmod**
软件包：`lsmod`（列出）、`modinfo`（查看信息）、`insmod`/`rmmod`（低级加载/卸载）、`modprobe`（**智能**加载/卸载，自动处理依赖）、`depmod`（生成依赖表）。日常**优先用
`modprobe`**；`insmod` 主要用于加载刚编译、不在系统模块目录里的 `.ko`（见
[最小内核模块](0424_Driver_Module_Hello.md)）。

## 命令速览

| 命令                    | 作用                                                                       |
| --------------------- | ------------------------------------------------------------------------ |
| `lsmod`               | 列出已加载模块、大小、**引用计数**与使用者                                                  |
| `modinfo 模块`          | 显示模块元数据：路径、许可证、作者、描述、**依赖**、**参数**、别名、签名                                 |
| `insmod file.ko [参数]` | **直接**加载指定的 `.ko` 文件，**不解析依赖**（依赖未加载会失败）                                 |
| `rmmod 模块`            | 卸载模块（不处理依赖，引用计数不为 0 则失败）                                                 |
| `modprobe 模块 [参数]`    | 在 `/lib/modules/$(uname -r)/` 中查找，**自动先加载所有依赖**，应用 `/etc/modprobe.d/` 配置 |
| `modprobe -r 模块`      | 卸载模块及不再需要的依赖                                                             |
| `depmod -a`           | 重新生成模块依赖数据库                                                              |

``` bash
lsmod | head
# Module                  Size  Used by
# nvme                   57344  3
# nvme_core             176128  4 nvme
# e1000e                294912  0
modinfo e1000e
# filename:   /lib/modules/6.8.0-45-generic/kernel/drivers/net/ethernet/intel/e1000e/e1000e.ko
# license:    GPL v2
# depends:    ptp
# parm:       debug:Debug level (0=none,...,16=all) (int)
# alias:      pci:v00008086d000015BC...
modinfo -F depends nvme                          # 只取某个字段
modinfo -p snd_hda_intel                          # 只看参数
```

`lsmod` 的 **Used by**：数字是**引用计数**（被多少个使用者引用）；后面列出依赖它的模块名。计数大于 0 时
`rmmod` 会失败。

## 加载与卸载

``` bash
sudo modprobe e1000e                               # 加载，自动加载依赖 ptp
sudo modprobe e1000e debug=3                       # 带参数加载，见 模块参数
sudo modprobe -r e1000e                            # 卸载
sudo modprobe -v e1000e                            # 显示执行的 insmod 命令（调试依赖）
sudo modprobe -n -v e1000e                         # 演习：只显示将做什么
sudo modprobe --show-depends e1000e                # 显示依赖链
sudo insmod ./hello.ko count=3                     # 加载本地 .ko
sudo rmmod hello
sudo rmmod -f hello                                # 强制卸载（极度危险，仅在内核开启 MODULE_FORCE_UNLOAD 时可用）
```

## modprobe 如何找到模块

``` mermaid
flowchart TD
    A["modprobe e1000e"] --> B["读取 /etc/modprobe.d/*.conf：alias options blacklist install remove softdep"]
    B --> C["在 /lib/modules/内核版本/modules.dep.bin 中查找 e1000e 及依赖"]
    C --> D["按依赖顺序对每个模块调用 init_module 系统调用 finit_module"]
    D --> E["内核加载 并执行 init"]
```

图中：

  - `depmod` 扫描 `/lib/modules/<ver>/` 下所有 `.ko`，分析符号依赖，生成
    **`modules.dep`**（依赖表）、**`modules.alias`**（设备 ID
    别名）、`modules.symbols`、`modules.builtin` 等；**安装新模块后必须运行 `sudo
    depmod -a`**，modprobe 才找得到。
  - `modprobe` 本质是读这些表，然后依次调用 `finit_module`/`init_module` 系统调用；`insmod`
    则直接调用一次。

<!-- end list -->

``` bash
ls /lib/modules/$(uname -r)/
# kernel/ modules.dep modules.dep.bin modules.alias modules.symbols modules.builtin modules.order modules.softdep ...
grep -w e1000e /lib/modules/$(uname -r)/modules.dep
find /lib/modules/$(uname -r) -name 'e1000e*'      # 见 find 文章
```

## 自动加载：设备出现时

**插入硬件或总线枚举到设备时，udev 根据设备的 modalias 自动 `modprobe` 对应驱动**：

``` mermaid
flowchart LR
    A["内核发现设备 PCI USB 等"] --> B["uevent 携带 MODALIAS 如 pci:v00008086d000015BC..."]
    B --> C["udev 收到事件 执行 modprobe $MODALIAS"]
    C --> D["modules.alias 中匹配到驱动 加载"]
    D --> E["驱动 probe 设备 创建 /dev 节点 网络接口"]
```

图中：这就是"插上 U 盘/网卡驱动自动工作"的原理，见 [udev 规则](0438_Driver_Model_udev.md)、[总线 设备
驱动](0436_Driver_Model_Bus.md)；模块声明自己支持哪些设备用 `MODULE_DEVICE_TABLE(pci,
ids)`（生成别名）。

``` bash
udevadm info -q property -p /sys/class/net/eth0 | grep MODALIAS
cat /sys/class/net/eth0/device/modalias
modprobe --resolve-alias pci:v00008086d000015BC*     # 查别名对应哪个模块
```

## 配置：/etc/modprobe.d/

`/etc/modprobe.d/*.conf`（以及 `/lib/modprobe.d/`）：

``` text
# 模块参数（每次加载自动应用）
options snd_hda_intel power_save=1
options usbcore autosuspend=-1

# 黑名单：阻止被 udev 自动加载（但手动 modprobe 仍可加载）
blacklist nouveau
blacklist pcspkr

# 彻底禁用：让加载命令变成空操作（对 modprobe 也有效，防依赖间接加载）
install dccp /bin/true

# 别名与依赖
alias eth-mydev e1000e
softdep nvidia pre: nvidia-modeset

# 卸载时的额外动作
remove mymod /sbin/modprobe -r --ignore-remove mymod
```

| 指令                | 含义                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------- |
| `options 模块 参数=值` | 加载时自动附加参数，见 [模块参数](0426_Driver_Module_Param.md)                                             |
| `blacklist 模块`    | 不自动按别名加载（驱动冲突，如 `nouveau` 与 NVIDIA 驱动，见 [NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)） |
| `install 模块 命令`   | **替换**加载动作，`/bin/true` 实现彻底禁用（用于[内核加固](0417_Linux_Kernel_Security_Hardening.md)）            |
| `softdep`         | 软依赖：加载顺序偏好                                                                                  |

修改黑名单后，若模块在 [initramfs](0361_Linux_Boot_initramfs.md) 里，需要 `sudo
update-initramfs -u` 才生效。

## 开机自动加载指定模块

``` bash
echo vfio-pci | sudo tee /etc/modules-load.d/vfio.conf      # 开机由 systemd-modules-load 加载，见 systemctl 文章
cat /etc/modules                                              # 旧式（Debian）
```

## 模块与内核启动参数

内置于内核的驱动参数用**启动参数** `模块名.参数=值`（见
[内核启动参数](0356_Linux_Kernel_Cmdline.md)）；作为模块时用 `options`
或 `modprobe 模块 参数=值`。运行中可通过 `/sys/module/<模块>/parameters/` 读取（部分可写）。

## 卸载失败与引用计数

``` bash
sudo rmmod nvme_core
# rmmod: ERROR: Module nvme_core is in use by: nvme
lsmod | grep nvme_core                    # Used by 列
sudo lsof /dev/nvme0n1                    # 谁在使用设备，见 lsof 文章
sudo fuser -vm /mnt/data
cat /sys/module/nvme_core/refcnt          # 引用计数
ls /sys/module/nvme_core/holders/         # 依赖它的模块
```

卸载要**从上层到下层**（先卸载使用者再卸载被依赖者），`modprobe -r`
自动处理。**内置到内核（`=y`）的驱动无法卸载**，`/lib/modules/<ver>/modules.builtin`
列出内置模块。

## 与 taint（污染）

加载某些模块会让内核"被污染"，影响 bug 报告可信度：

``` bash
cat /proc/sys/kernel/tainted        # 0 = 干净；非 0 为位掩码
# P 专有（非 GPL）模块 G 全 GPL O 外部（out-of-tree）模块 E 未签名模块 F 强制加载 R 强制卸载 ...
dmesg | grep -i taint
```

## 签名与 Secure Boot

Secure Boot 下只加载**签名模块**；未签名模块报 `Key was rejected by
service`。选项：为模块签名并注册 MOK（`mokutil
--import`、`kmodsign`），或使用 [DKMS](0428_Driver_Module_DKMS.md) 自动签名流程，见
[UEFI 与
BIOS](0359_Linux_Boot_UEFI.md)、[内核加固](0417_Linux_Kernel_Security_Hardening.md)。

``` bash
modinfo -F signer nvme_core
modinfo -F sig_key nvme_core
cat /proc/sys/kernel/modules_disabled      # 1 = 之后禁止加载任何模块（不可逆）
```

## 常见问题

1.  **`modprobe: FATAL: Module xxx not found in directory
    /lib/modules/...`**：该模块不存在于当前内核（未编译、包未装），或 `depmod` 未更新。
2.  **`insmod: ERROR: could not insert module: Unknown symbol in
    module`**：依赖符号未提供，改用 `modprobe`，或先加载依赖，见
    [模块依赖与导出符号](0427_Driver_Module_Symbol.md)。
3.  **黑名单后仍被加载**：被其他模块依赖加载、initramfs 里的拷贝、`install` 才能彻底禁用。
4.  **`Invalid module format`**：vermagic 不匹配，重新为当前内核编译。
5.  **想看模块加载日志**：`dmesg -w` 或 `journalctl -kf`，见
    [dmesg](0277_Tools_OS_dmesg.md)。
6.  **容器里加载模块**：容器无权限；在宿主机加载，容器共享内核。

## 相关文章

  - [最小内核模块](0424_Driver_Module_Hello.md)
  - [模块参数](0426_Driver_Module_Param.md)
  - [模块依赖与导出符号](0427_Driver_Module_Symbol.md)
  - [DKMS](0428_Driver_Module_DKMS.md)
