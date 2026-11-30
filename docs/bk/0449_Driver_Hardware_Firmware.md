-----

| Title     | Driver Hardware Firmware                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:22:09Z`                               |
| Updated @ | `2026-11-30T03:22:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/449) |

-----

# 固件加载

许多设备（Wi-Fi 网卡、GPU、蓝牙、声卡 DSP、触摸屏、NVMe
控制器）自带微控制器，需要**固件（firmware）**才能工作——一个由厂商提供的**二进制程序**，驱动在初始化时上传到设备。固件**不放进内核镜像**（版权/体积/更新独立），而放在文件系统的
`/lib/firmware/`，由内核的 **`request_firmware()`** 接口在运行时请求。这与 BIOS/UEFI
固件（主板上的启动固件）不是一回事，见 [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)。

## 加载流程

``` mermaid
flowchart TD
    A["驱动 probe 调用 request_firmware 名字"] --> B{"内核内置 fw?"}
    B -->|"是 CONFIG_EXTRA_FIRMWARE"| G["直接得到数据"]
    B -->|"否"| C["在 firmware 搜索路径查找 lib/firmware 等"]
    C -->|"找到"| D["读文件 按需解压 xz zst 并校验"]
    C -->|"未找到"| E["回退到 用户态 helper 或 返回 ENOENT"]
    D --> G
    G --> H["驱动把固件下载到设备 启动设备 CPU"]
    H --> I["release_firmware 释放内存"]
```

图中：

  - 驱动调用 `request_firmware(&fw, "vendor/xyz.bin", dev)`；内核在
    `/lib/firmware`（及 `/lib/firmware/<内核版本>/`、`firmware_class.path`
    指定路径）查找；支持 `.xz`、`.zst` 压缩（需要
    `CONFIG_FW_LOADER_COMPRESS`）。
  - 若固件在 initramfs 中（早期启动需要，如显卡/存储驱动），可在
    [initramfs](0361_Linux_Boot_initramfs.md) 里找到；否则 root
    文件系统挂载后才能加载，驱动因此可能**先失败重试**。
  - 成功后驱动把数据写入设备并启动设备上的处理器，之后 `release_firmware` 释放。

## 驱动用法

``` c
#include <linux/firmware.h>

const struct firmware *fw;
int ret = request_firmware(&fw, "mydev/fw_v2.bin", &pdev->dev);       // 阻塞，进程上下文
if (ret) {
    dev_err(&pdev->dev, "firmware load failed: %d\n", ret);            // -ENOENT：没找到文件
    return ret;
}
write_to_device(fw->data, fw->size);                                    // 下载到设备（常用 DMA 或寄存器写入）
release_firmware(fw);

MODULE_FIRMWARE("mydev/fw_v2.bin");                                     // 声明模块依赖该固件，供 initramfs 工具打包
```

| API                           | 说明                                                           |
| ----------------------------- | ------------------------------------------------------------ |
| `request_firmware()`          | 同步加载（可睡眠）；返回 `-ENOENT` 表示找不到                                 |
| `request_firmware_nowait()`   | 异步加载，加载完成回调，适合 probe 不想被阻塞                                   |
| `firmware_request_nowarn()`   | 找不到时不打印警告（可选固件）                                              |
| `request_firmware_into_buf()` | 直接加载到调用者提供的缓冲（如 DMA 缓冲）                                      |
| `MODULE_FIRMWARE("name")`     | 记录依赖固件名，`modinfo -F firmware <mod>` 可见；initramfs 生成工具据此把固件打包 |

## 固件文件在哪里

``` bash
ls /lib/firmware/ | head                      # 固件仓库 amdgpu/ i915/ iwlwifi-*.ucode rtw88/ intel/ ...
modinfo -F firmware iwlwifi | head            # 某驱动需要哪些固件（驱动源码里 MODULE_FIRMWARE）
dpkg -S /lib/firmware/i915/adlp_dmc_ver2_16.bin   # 属于哪个包：linux-firmware，见 dpkg
sudo apt install linux-firmware               # Debian/Ubuntu 的固件包（RedHat: linux-firmware）
dmesg -T | grep -iE 'firmware|fw'             # 加载日志，见 dmesg 文章
# 示例：iwlwifi 0000:00:14.3: loaded firmware version 89.xxx op_mode iwlmvm
# 失败：i915 0000:00:02.0: Direct firmware load for i915/xxx.bin failed with error -2
```

固件来源于 **linux-firmware**
仓库（`git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git`），厂商向其提交；常见错误"`Direct
firmware load for ... failed with error -2`"即**文件缺失**，更新
`linux-firmware` 包通常即可。**自行构建内核时要确保固件版本与驱动匹配**（新驱动需要新固件）。

## 内置固件与 initramfs

| 方式                           | 说明                                                    | 场景                                                             |
| ---------------------------- | ----------------------------------------------------- | -------------------------------------------------------------- |
| 放入 `/lib/firmware/`          | 默认，rootfs 挂载后可用                                       | 一般外设                                                           |
| 打进 **initramfs**             | `dracut`/`update-initramfs` 根据 `MODULE_FIRMWARE` 自动打包 | 早期启动需要的驱动：显卡（KMS）、存储（NVMe/RAID）、网络启动                           |
| 内核内置 `CONFIG_EXTRA_FIRMWARE` | 编进 vmlinux，不依赖文件系统                                    | 嵌入式无 initramfs，见 [Buildroot](0471_Linux_Embedded_Buildroot.md) |

``` bash
lsinitramfs /boot/initrd.img-$(uname -r) | grep firmware | head     # Debian 系，见 initramfs
sudo update-initramfs -u                                              # 更新固件后重新生成
```

## 升级设备固件：fwupd 与 UEFI Capsule

上面是**设备运行时**加载的固件；BIOS、SSD、触控板、Thunderbolt 控制器本身**固化在设备 Flash 中的固件**则通过
**fwupd**（LVFS 厂商固件服务）升级：

``` bash
sudo apt install fwupd
fwupdmgr get-devices                    # 列出支持固件升级的设备
fwupdmgr refresh && fwupdmgr get-updates
sudo fwupdmgr update                    # 下载并安装；BIOS 通常通过 UEFI capsule，重启时刷写
```

该机制依赖 UEFI ESP 与 Secure Boot 信任链，见 [UEFI 与
BIOS](0359_Linux_Boot_UEFI.md)。

## 微码（Microcode）

CPU 微码是另一类固件，用于修复 CPU 缺陷（如 Spectre/Meltdown 缓解），在**启动早期**由内核从 initramfs
加载：

``` bash
dmesg | grep -i microcode            # microcode: updated early: 0x... -> 0x..., date = ...
cat /proc/cpuinfo | grep microcode | head -1
sudo apt install intel-microcode      # 或 amd64-microcode
```

## 常见问题

1.  **`firmware: failed to load ... (-2)`**：缺固件文件；`apt install
    linux-firmware`，确认路径与文件名（区分大小写，含子目录）。
2.  **更新内核后设备失效**：新驱动请求了新版本固件，旧 `linux-firmware` 没有；升级固件包。
3.  **加载 20 秒超时，设备才工作**：旧内核回退到用户态 helper
    等待；`CONFIG_FW_LOADER_USER_HELPER` 相关，通常是路径错误。
4.  **自定义固件路径**：`echo -n /my/fw >
    /sys/module/firmware_class/parameters/path`，或内核参数
    `firmware_class.path=`。
5.  **固件能否随驱动一起打包进模块**：可以 `CONFIG_EXTRA_FIRMWARE`，但通常不这么做（许可）。
6.  **许可问题**：多数固件是闭源二进制（"redistributable"），发行版仓库区分 `non-free-firmware`，见
    [开源许可证](0193_Linux_License_GPL.md)。

## 相关文章

  - [PCIe](0446_Driver_Hardware_PCIe.md)
  - [电源管理](0448_Driver_Hardware_PowerManagement.md)
  - [initramfs](0361_Linux_Boot_initramfs.md)
  - [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)
