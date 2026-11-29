-----

| Title     | Linux Kernel Config                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:42:09Z`                               |
| Updated @ | `2026-11-29T17:42:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/354) |

-----

# 内核配置 menuconfig

Linux
内核有**数千个可选功能**（驱动、文件系统、网络协议、调试选项……）。编译之前要决定"要哪些、不要哪些、以模块还是内置方式"，这个过程就是**内核配置**，结果保存在源码根目录的
`.config` 文件中。配置界面最常用的是基于终端的 **menuconfig**。编译安装见
[编译与安装内核](0355_Linux_Kernel_Build.md)。

## Kconfig：配置系统

``` mermaid
flowchart LR
    K["各目录下的 Kconfig 文件 定义选项 依赖 帮助"] --> T["make menuconfig 等配置工具 读取并交互"]
    T --> C[".config 保存用户选择 CONFIG_XXX=y m 或 未设置"]
    C --> H["构建时生成 include/generated/autoconf.h 与 Makefile 变量"]
    H --> B["编译：按配置决定是否编译某源文件 或 某段代码"]
```

图中：

  - 每个子系统目录里的 `Kconfig` 文件用声明式语法定义**配置选项**及其**依赖关系**；`menuconfig`
    读取它们并显示成菜单。
  - 用户的选择写入 `.config`；构建时转为 C 宏（`CONFIG_XXX`）和 Makefile 变量，决定哪些源文件被编译、哪些
    `#ifdef` 被启用。
  - 关键结论：**`.config` 是内核构建的"配方"**；同一份源码不同的 `.config` 得到完全不同的内核。

## 选项的三种取值

| 取值          | `.config` 中的写法            | 含义                                                                              |
| ----------- | ------------------------- | ------------------------------------------------------------------------------- |
| `y`（Yes）    | `CONFIG_EXT4_FS=y`        | **内置**到内核映像（`vmlinuz`），启动即可用，不能卸载                                               |
| `m`（Module） | `CONFIG_E1000E=m`         | 编译成**模块**（`.ko`），按需加载/卸载，见 [insmod rmmod modprobe](0425_Driver_Module_Tools.md) |
| `n`（No）     | `# CONFIG_FOO is not set` | 不编译                                                                             |

选择原则：启动阶段必需的（根文件系统驱动、磁盘控制器、initramfs 支持）选 `y` 或确保 initramfs 里有模块，见
[initramfs](0361_Linux_Boot_initramfs.md)；不常用的驱动选 `m`，减小内核体积、按需加载。

## 常用的配置命令

``` bash
cd linux
make menuconfig             # 终端菜单界面（需要 libncurses-dev）
make nconfig                # 另一种 ncurses 界面
make xconfig                # Qt 图形界面（需要 Qt）
make gconfig                # GTK 图形界面
make oldconfig              # 以现有 .config 为基础，只询问新版本新增的选项
make olddefconfig           # 同上，但新选项一律取默认值（无交互，最常用）
make defconfig              # 使用架构的默认配置
make localmodconfig         # 根据当前已加载的模块生成精简配置（只编译本机用到的驱动）
make localyesconfig         # 同上，但全部内置
make allyesconfig / allmodconfig / allnoconfig / randconfig    # 全选/全模块/全不选/随机（测试用）
make savedefconfig          # 生成精简的 defconfig（只含与默认值不同的项）
make kvm_guest.config       # 合并预设的配置片段（kernel/configs 目录）
```

安装依赖：

``` bash
sudo apt install build-essential libncurses-dev bison flex libssl-dev libelf-dev bc dwarves
```

## 从当前系统的配置开始（推荐）

发行版内核的配置在 `/boot/config-$(uname -r)`，是个很好的起点：

``` bash
cp /boot/config-$(uname -r) .config
make olddefconfig                 # 补全新选项的默认值
make menuconfig                   # 按需调整
# 有些发行版配置含证书/密钥路径，编译会失败，需要清空：
scripts/config --disable SYSTEM_TRUSTED_KEYS --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str LOCALVERSION "-custom"
```

也可以从运行内核导出：`zcat /proc/config.gz > .config`（需 `CONFIG_IKCONFIG_PROC`）。

## menuconfig 使用

| 按键                        | 功能                                    |
| ------------------------- | ------------------------------------- |
| `↑` `↓`                   | 移动                                    |
| `Enter`                   | 进入子菜单                                 |
| `Space` / `y` / `n` / `m` | 切换选项（对应 `y`、`n`、`m`）                  |
| `?`                       | 查看选项**帮助**（含依赖、选择的影响、默认值）             |
| `/`                       | **搜索**选项名（如 `/EXT4`），显示位置与依赖，按编号可直接跳转 |
| `Esc` `Esc`               | 返回上一级/退出                              |
| `<Save>` / `<Load>`       | 保存/加载配置文件                             |

菜单项后面的标记：`[*]` 内置，`[M]` 模块（或 `<M>`），`[ ]` 不选，`--->` 子菜单，`(NEW)` 新增选项。

### 依赖与选择

``` text
config FOO
    tristate "Support for Foo device"
    depends on PCI && NET
    select CRC32
    default m
    help
      说明文字……
```

| 关键字                 | 含义                      |
| ------------------- | ----------------------- |
| `depends on`        | 依赖：条件不满足则选项**不可见/不可选**  |
| `select`            | 自动选中另一个选项（强制，可能绕过依赖，慎用） |
| `default`           | 默认值                     |
| `tristate` / `bool` | 三态（y/m/n）/ 二态（y/n）      |

在 menuconfig 里选项灰色/不显示，通常是**依赖没满足**，用 `/` 搜索看 `Depends on`。

## 用命令行修改配置

``` bash
scripts/config --enable CONFIG_BPF_SYSCALL
scripts/config --module CONFIG_E1000E
scripts/config --disable CONFIG_DEBUG_INFO
scripts/config --set-val CONFIG_HZ 250
scripts/config --state CONFIG_EXT4_FS           # 查看状态
make olddefconfig                                # 修改后让依赖保持一致
```

适合脚本化、CI 与重复构建；修改后总是跑一次 `olddefconfig` 校正依赖。

## 对比配置差异

``` bash
scripts/diffconfig /boot/config-6.5.0 .config        # 比较两份配置，输出差异项
diff <(sort old.config) <(sort .config) | less        # 见 diff 与 patch 文章
```

升级内核版本时用 `diffconfig` 检查哪些选项变化了。

## 常见重要选项分类

| 方向     | 示例选项                                                                                                 | 说明                                                                                                     |
| ------ | ---------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 调度与抢占  | `CONFIG_PREEMPT_*`、`CONFIG_HZ`、`CONFIG_NO_HZ_FULL`                                                   | 见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)；服务器/桌面/实时取值不同                                             |
| 调试与追踪  | `CONFIG_DEBUG_INFO`、`CONFIG_FTRACE`、`CONFIG_KPROBES`、`CONFIG_BPF_SYSCALL`、`CONFIG_DEBUG_INFO_BTF`    | eBPF/追踪需要，见 [eBPF 与 bpftrace](0347_Tools_Trace_bpftrace.md)；调试选项增大体积与开销                                |
| 内存检测   | `CONFIG_KASAN`、`CONFIG_KMEMLEAK`、`CONFIG_LOCKDEP`                                                    | 开发期使用，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)                                                  |
| 安全     | `CONFIG_SECURITY_SELINUX`、`CONFIG_SECURITY_APPARMOR`、`CONFIG_STACKPROTECTOR`、`CONFIG_RANDOMIZE_BASE` | 见 [SELinux 与 AppArmor](0288_Security_SELinux.md)、[内核加固](0417_Linux_Kernel_Security_Hardening.md)       |
| 虚拟化与容器 | `CONFIG_KVM`、`CONFIG_NAMESPACES`、`CONFIG_CGROUPS`                                                    | 见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)、[namespace](0411_Linux_Kernel_Container_Namespace.md) |
| 文件系统/块 | `CONFIG_EXT4_FS`、`CONFIG_XFS_FS`、`CONFIG_BTRFS_FS`、`CONFIG_BLK_DEV_NVME`                             | 启动盘相关的要内置或在 initramfs 中                                                                                |
| 网络     | `CONFIG_NETFILTER`、`CONFIG_TCP_CONG_BBR`                                                             | 见 [防火墙](0271_Tools_Networks_Firewall.md)                                                               |
| 内核体积   | `CONFIG_MODULES`、各驱动 `m`                                                                             | 通过 `localmodconfig` 精简                                                                                 |

## 配置的实践流程

``` mermaid
flowchart TD
    A["准备起点配置 /boot/config 或 defconfig"] --> B["make olddefconfig 补全新选项"]
    B --> C["make menuconfig 按需求增删 例如开启追踪或精简驱动"]
    C --> D["scripts/diffconfig 对比变更 保存配置到版本控制"]
    D --> E["make 编译 见编译与安装内核"]
    E --> F["启动测试 并与旧配置对比功能与性能"]
```

图中：

  - 原则：**从已知可用的配置出发，小步修改**，每次只改动少量选项，便于出问题时定位。
  - 把最终的 `.config`（或 `defconfig`）纳入 [git](0244_Tools_git.md)
    管理，记录每次修改理由。

## 常见问题

1.  **menuconfig 提示缺少 ncurses**：`sudo apt install libncurses-dev`。
2.  **选项显示不出来**：依赖未满足，用 `/` 搜索并按 `Depends on` 逐项开启。
3.  **编译报 `No rule to make target
    'debian/canonical-certs.pem'`**：从发行版配置带来的证书路径，清空
    `SYSTEM_TRUSTED_KEYS` 等，见上文。
4.  **新内核无法启动，卡在找不到根文件系统**：根盘控制器/文件系统驱动没有编译进内核且 initramfs 缺模块，见
    [initramfs](0361_Linux_Boot_initramfs.md)。
5.  **`localmodconfig`
    精简后某设备不工作**：只保留了当前已加载的模块，之后才插入的设备驱动被去掉；先接入所有常用设备再运行。
6.  **想知道某个选项被谁选中**：`/` 搜索页面里的 `Selected by`。

## 相关文章

  - [内核源码树与版本](0353_Linux_Kernel_Source.md)
  - [编译与安装内核](0355_Linux_Kernel_Build.md)
  - [Kernel 概览](0013_Linux_Kernel.md)
  - [内核加固](0417_Linux_Kernel_Security_Hardening.md)
