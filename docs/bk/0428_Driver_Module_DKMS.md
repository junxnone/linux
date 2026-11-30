-----

| Title     | Driver Module DKMS                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:29Z`                               |
| Updated @ | `2026-11-30T03:10:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/428) |

-----

# DKMS

外部（out-of-tree）内核模块（NVIDIA 驱动、VirtualBox、WireGuard
旧版、Wi-Fi/声卡的第三方驱动）与**特定内核版本**绑定：**每次升级内核都要重新编译**。**DKMS**（Dynamic
Kernel Module
Support，动态内核模块支持）把这件事自动化：保存模块源码，**内核升级时自动为新内核重新编译并安装**，用户无感知。模块基础见
[最小内核模块](0424_Driver_Module_Hello.md)，依赖见
[模块依赖与导出符号](0427_Driver_Module_Symbol.md)。

## 解决什么问题

``` mermaid
flowchart TD
    A["内核升级 5.15 到 6.8"] --> B["旧内核的 外部模块 .ko 与新内核 vermagic 不匹配 不能加载"]
    B --> C["没有 DKMS：手工重新编译安装 每次升级都要做 容易遗忘 导致 驱动失效 显卡黑屏 网卡消失"]
    B --> D["有 DKMS：内核包安装触发钩子 自动用新内核 headers 编译并安装模块"]
```

图中：

  - 外部模块的 **vermagic** 与具体内核绑定，内核一升级旧 `.ko`
    就无法加载，表现为升级后图形驱动失效、虚拟机/网卡驱动消失，见
    [NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)。
  - DKMS 通过**内核包的后安装钩子**（Debian 系 `/etc/kernel/postinst.d/dkms`、RedHat 系
    `kernel-install` 插件）在每次安装新内核时**自动编译已注册的模块**，并签名（若配置）。

## 安装与基本命令

``` bash
sudo apt install dkms build-essential linux-headers-$(uname -r)       # 需要对应内核的 headers
sudo dnf install dkms kernel-devel kernel-headers                      # RedHat 系（EPEL）
dkms status                                                            # 列出已注册的模块及状态
# nvidia/535.183, 6.8.0-45-generic, x86_64: installed
# vboxhost/7.0.18, 6.8.0-45-generic, x86_64: installed
```

| 命令                                | 作用                                               |
| --------------------------------- | ------------------------------------------------ |
| `dkms add -m 名 -v 版本`             | 把 `/usr/src/名-版本/` 注册到 DKMS 树                    |
| `dkms build -m 名 -v 版本 [-k 内核版本]` | 为指定内核编译（产物在 `/var/lib/dkms/`）                    |
| `dkms install -m 名 -v 版本 [-k 内核]` | 安装到 `/lib/modules/<内核>/updates/dkms/` 并 `depmod` |
| `dkms uninstall`/`remove`         | 卸载 / 从 DKMS 移除                                   |
| `dkms autoinstall [-k 内核]`        | 为指定内核构建并安装所有已注册的模块                               |
| `dkms status`                     | 状态：added / built / installed                     |
| `dkms mkdeb/mkrpm`                | 打包成发行版安装包                                        |

## 目录结构

``` bash
ls /usr/src/                                   # DKMS 源码：<名>-<版本>/ 含 dkms.conf 与源码
ls /usr/src/nvidia-535.183/
ls /var/lib/dkms/                              # 构建产物与状态：/var/lib/dkms/<名>/<版本>/<内核>/<架构>/module/
ls /lib/modules/$(uname -r)/updates/dkms/       # 安装后的 .ko（优先于内核自带模块 kernel/ 目录）
```

DKMS 安装的模块放在 `updates/dkms/` 下，**`depmod` 的搜索顺序让 `updates/` 优先于
`kernel/`**，所以可以覆盖内核自带的同名模块（常用于"用新版驱动替换旧版"），见 [insmod rmmod
modprobe](0425_Driver_Module_Tools.md)。

## 编写 dkms.conf（让自己的模块支持 DKMS）

把源码放到 `/usr/src/mydrv-1.0/`，包含 `Makefile`（Kbuild）、源码和 `dkms.conf`：

``` text
PACKAGE_NAME="mydrv"
PACKAGE_VERSION="1.0"
BUILT_MODULE_NAME[0]="mydrv"                  # 编译出的模块名（不含 .ko）
BUILT_MODULE_LOCATION[0]="src/"               # 编译产物相对路径（可省略）
DEST_MODULE_LOCATION[0]="/updates/dkms"       # 安装目录
AUTOINSTALL="yes"                              # 内核升级时自动构建安装
MAKE[0]="make -C ${kernel_source_dir} M=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build modules"
CLEAN="make -C ${kernel_source_dir} M=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build clean"
# 多模块：BUILT_MODULE_NAME[1]="mydrv_helper" ...
# 版本限制：BUILD_EXCLUSIVE_KERNEL="^6\.[0-9]+\." 
```

``` bash
sudo mkdir -p /usr/src/mydrv-1.0 && sudo cp -r hello.c Makefile dkms.conf /usr/src/mydrv-1.0/
sudo dkms add -m mydrv -v 1.0
sudo dkms build -m mydrv -v 1.0
sudo dkms install -m mydrv -v 1.0
sudo modprobe mydrv && lsmod | grep mydrv
```

dkms.conf
中可用的变量：`${kernelver}`（目标内核版本）、`${kernel_source_dir}`（`/lib/modules/${kernelver}/build`）、`${dkms_tree}`、`${source_tree}`、`${arch}`。发行版包（`.deb`/`.rpm`）通常把
`/usr/src/名-版本/` 作为包内容，包的 `postinst` 脚本执行 `dkms
add/build/install`，`prerm` 执行 `dkms remove`。

## 内核升级时的行为

``` mermaid
flowchart LR
    A["apt install linux-image-新版本"] --> B["postinst 钩子 /etc/kernel/postinst.d/dkms"]
    B --> C["对每个 AUTOINSTALL=yes 的已注册模块 用新内核 headers 编译"]
    C --> D["安装到 /lib/modules/新版本/updates/dkms/ 并 depmod"]
    D --> E["update-initramfs 生成新内核 initramfs 含 DKMS 模块"]
    E --> F["重启进入新内核 模块可用"]
```

图中：

  - 前提：**新内核的 headers 包必须已安装**（`linux-headers-新版本`），否则构建失败；元包
    `linux-headers-generic` 会随内核自动拉取。
  - 构建完成后需更新
    [initramfs](0361_Linux_Boot_initramfs.md)（如果模块在启动早期需要，如显卡/存储驱动）。
  - 构建日志在 `/var/lib/dkms/<名>/<版本>/build/make.log`，失败时首先看这里。

<!-- end list -->

``` bash
cat /var/lib/dkms/mydrv/1.0/build/make.log | tail -30        # 见 cat less head tail 文章
dkms status                                                   # 为不同内核的状态
sudo dkms autoinstall -k $(uname -r)                          # 手动重试
sudo dkms build -m nvidia -v 535.183 -k 6.8.0-45-generic --force
```

## Secure Boot 与签名

开启 Secure Boot 的系统只加载**签名模块**。DKMS 支持自动签名：

``` bash
# 生成密钥（Ubuntu 的 dkms 通常使用 /var/lib/shim-signed/mok/ 下的 MOK.priv/MOK.der）
sudo update-secureboot-policy --new-key        # Ubuntu：生成并提示注册 MOK
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der      # 设置一次性密码，重启时在蓝屏（MokManager）确认注册
mokutil --list-enrolled | head
modinfo -F signer nvidia                         # 检查模块签名者
```

dkms 配置（`/etc/dkms/framework.conf`）：

``` text
mok_signing_key="/var/lib/dkms/mok.key"
mok_certificate="/var/lib/dkms/mok.pub"
sign_tool="/etc/dkms/sign_helper.sh"
```

如果未签名，加载时报 `modprobe: ERROR: could not insert 'nvidia': Key was rejected
by service`，见 [UEFI 与
BIOS](0359_Linux_Boot_UEFI.md)、[内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## 与发行版内核模块、容器的关系

| 对比       | DKMS 模块                                                                    | 发行版自带模块   |
| -------- | -------------------------------------------------------------------------- | --------- |
| 来源       | 厂商/第三方源码，本机编译                                                              | 内核包预编译    |
| 升级       | 内核升级时自动重编（依赖 headers）                                                      | 随内核包更新    |
| 优先级      | `updates/dkms/` 优先，可覆盖同名                                                   | `kernel/` |
| 风险       | 新内核 API 变化可能**编译失败**，导致升级后驱动缺失                                             | 稳定        |
| 内核 taint | 外部模块（`O`）、未签名（`E`），许可证非 GPL 还标 `P`，见 [最小内核模块](0424_Driver_Module_Hello.md) | 否         |
| 容器       | 在**宿主机**安装；容器共享内核，不能在容器里 DKMS                                              | —         |

## 常见问题

1.  **内核升级后显卡/网卡/虚拟机驱动没了**：DKMS 构建失败（新内核 API 不兼容、缺 headers）。查看 `dkms
    status` 与 `make.log`，升级驱动版本或暂用旧内核（GRUB 选择，见
    [GRUB](0360_Linux_Boot_GRUB.md)）。
2.  **`Error! Your kernel headers for kernel X cannot be found`**：安装
    `linux-headers-X`。
3.  **安装了多个版本的同一模块**：`dkms status` 查看，`dkms remove -m 名 -v 旧版本 --all`
    清理。
4.  **构建很慢**：NVIDIA 等大模块需要几分钟，属正常。
5.  **自己的模块要不要 DKMS**：分发给多台机器/多内核版本，或需要随内核升级自动适配，就用 DKMS；开发调试直接 `make`
    即可，见 [编译与安装内核](0355_Linux_Kernel_Build.md)。
6.  **想卸载 DKMS 模块**：`sudo dkms remove -m 名 -v 版本 --all`，再 `sudo apt
    remove` 相关包并 `update-initramfs -u`。

## 相关文章

  - [最小内核模块](0424_Driver_Module_Hello.md)
  - [模块依赖与导出符号](0427_Driver_Module_Symbol.md)
  - [编译与安装内核](0355_Linux_Kernel_Build.md)
  - [UEFI 与 BIOS](0359_Linux_Boot_UEFI.md)
