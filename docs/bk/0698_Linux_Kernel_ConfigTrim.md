-----

| Title     | Linux Kernel ConfigTrim                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:36:38Z`                               |
| Updated @ | `2026-12-06T03:36:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/698) |

-----

# 内核裁剪与 CONFIG 精简

发行版内核为兼容各种硬件启用了数千个配置项。嵌入式、云镜像、安全加固场景需要**裁剪**：减小体积、缩短启动时间、缩小攻击面。配置基础见
[内核配置 menuconfig](0354_Linux_Kernel_Config.md)。

## 方法

``` bash
make localmodconfig                 # 只保留当前加载模块对应的配置（需先 lsmod 状态完整）
make localyesconfig                 # 同上，但编译进内核（无模块）
make tinyconfig                     # 最小配置起点
make allnoconfig ; make menuconfig  # 全关，再逐项开启
scripts/diffconfig .config.old .config    # 对比两份配置
scripts/config --disable DEBUG_INFO --enable KVM_GUEST    # 命令行修改
make olddefconfig                   # 新内核补默认值
scripts/kconfig/merge_config.sh -m base.config fragment.config   # 配置片段合并
```

## 评估体积与启动

| 度量     | 命令                                                                    |
| ------ | --------------------------------------------------------------------- |
| 镜像体积   | `ls -l arch/x86/boot/bzImage`，`size vmlinux`                          |
| 每个符号大小 | `scripts/bloat-o-meter vmlinux.old vmlinux`                           |
| 启动耗时   | `dmesg \| grep -E '\[ +[0-9.]+\]'`、`initcall_debug`、`systemd-analyze` |
| 启动时间详情 | 内核参数 `initcall_debug printk.time=1`，`scripts/bootgraph.pl`            |

## 常见裁剪项

| 类别        | 做法                                                                                                             |
| --------- | -------------------------------------------------------------------------------------------------------------- |
| 调试        | 关闭 `DEBUG_INFO`、`DEBUG_KERNEL`、`KALLSYMS`（视需要）、`FTRACE`（生产可保留）                                                 |
| 驱动        | 只保留目标硬件的驱动，其余关闭                                                                                                |
| 文件系统/网络协议 | 保留实际用的，如 ext4、overlayfs；关闭 NFS、CIFS、IPv6（若不需）                                                                  |
| 压缩        | `KERNEL_ZSTD`/`XZ` 减小体积（启动解压耗时折中）                                                                              |
| 模块        | 小系统可 `MODULES=n`，减少 initramfs 复杂度                                                                              |
| 安全        | 开启 `HARDENED_USERCOPY`、`STACKPROTECTOR_STRONG`、关闭 `/dev/mem`，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md) |

## 流程

``` mermaid
flowchart LR
    A["确定目标硬件与功能"] --> B["起点 defconfig 或 localmodconfig"]
    B --> C["menuconfig 逐项裁剪"]
    C --> D["编译 启动测试"]
    D --> E{"功能与稳定性"}
    E -->|缺功能| C
    E -->|通过| F["保存配置 片段 纳入版本管理"]
```

图中：裁剪是**迭代**过程；每次改动后要启动并回归测试，把最终配置作为片段进入版本控制。

## 注意

  - 依赖关系：关闭一项可能让依赖它的项消失，`make menuconfig` 用 `/` 搜索符号并查看 `Depends on`。
  - 没有 `initramfs` 时，根设备驱动必须**编译进内核**（`=y`），否则 `VFS: unable to mount
    root`，见 [initramfs](0361_Linux_Boot_initramfs.md)。
  - 编译过程见 [编译与安装内核](0355_Linux_Kernel_Build.md)；嵌入式配合
    [Buildroot](0471_Linux_Embedded_Buildroot.md)、[Yocto](0084_Linux_Yocto.md)。

## Reference

  - [内核文档 Kconfig](https://docs.kernel.org/kbuild/kconfig-language.html)
