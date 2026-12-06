-----

| Title     | Linux Boot Optimize                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:54Z`                               |
| Updated @ | `2026-12-06T03:37:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/709) |

-----

# 启动耗时优化

缩短启动时间对**嵌入式、车载、云实例（冷启动）、桌面**体验都重要。优化原则：**先测量，找关键路径，再并行化、延后、裁剪**。

## 1 测量

``` bash
systemd-analyze                              # Startup finished in 3.1s (firmware) + 2.0s (loader) + 4.2s (kernel) + 12.3s (userspace)
systemd-analyze blame | head -15             # 每个 unit 耗时
systemd-analyze critical-chain               # 关键路径
systemd-analyze plot > boot.svg              # 甘特图
dmesg --time-format iso | tail -5            # 内核各阶段时间
# 内核阶段：initcall_debug
dmesg | grep 'initcall' | sed 's/.*initcall \(.*\) returned.*after \(.*\) usecs/\2 \1/' | sort -rn | head
```

详见 [systemd-analyze](0564_Linux_systemd_Analyze.md)。启动分为四段，各有对策：

``` mermaid
flowchart LR
    A["固件 3s 快速启动 关自检"] --> B["引导加载程序 2s 缩短 GRUB 超时 或 systemd-boot"]
    B --> C["内核 4s 裁剪 压缩 并行 initcall"]
    C --> D["用户空间 12s 精简 并行化 延迟启动 socket 激活"]
```

图中：先看哪一段占大头再投入；云实例的"firmware"时间在云上不可控，用户空间通常最大。

## 2 固件与引导

| 手段                                                      | 说明           |
| ------------------------------------------------------- | ------------ |
| BIOS 开启 Fast Boot、关闭多余 POST/网络启动                        | 可省数秒         |
| 缩短 GRUB 超时 `GRUB_TIMEOUT=0`                             | 隐藏菜单（保留热键进入） |
| 使用 [systemd-boot](0706_Linux_Boot_SystemdBoot.md) 或 UKI | 更少的引导层       |
| 微码、内存训练缓存                                               | 固件设置         |

## 3 内核

| 手段                                     | 说明                                                   |
| -------------------------------------- | ---------------------------------------------------- |
| 裁剪不用的驱动与功能                             | 见 [内核裁剪与 CONFIG 精简](0698_Linux_Kernel_ConfigTrim.md) |
| 压缩算法                                   | LZ4/ZSTD 解压更快（`KERNEL_LZ4`），体积换速度                    |
| 内置驱动代替 initramfs 模块                    | 嵌入式可省 initramfs                                      |
| 内核参数 `quiet loglevel=3`                | 减少控制台输出（串口输出很慢）                                      |
| `initcall_blacklist=`、`nomodeset`（视需要） | 跳过耗时初始化                                              |
| 并行探测                                   | `driver_async_probe=`                                |

## 4 用户空间

``` bash
systemctl disable --now ModemManager.service cups.service bluetooth.service    # 不需要的服务
systemctl mask apt-daily.timer                                                  # 禁止开机后台任务
systemctl list-unit-files --state=enabled
systemd-analyze critical-chain network-online.target
```

| 手段                    | 说明                                                                        |
| --------------------- | ------------------------------------------------------------------------- |
| 禁用/延迟非关键服务            | `Type=idle`、`After=` 调整；定时延迟启动                                            |
| **socket/timer 激活**   | 按需启动，见 [systemd socket 激活](0562_Linux_systemd_Socket.md)                  |
| 避免 `*-wait-online` 阻塞 | `systemctl disable NetworkManager-wait-online.service`                    |
| 并行化依赖                 | 去掉不必要的 `After=`/`Requires=`                                               |
| 文件系统                  | 缩短 `fsck`（`fsck.mode=skip` 对日志系统）、减少挂载项、`x-systemd.automount`             |
| 预读                    | `systemd-readahead`（已废弃）→ 使用 SSD/NVMe                                     |
| 日志                    | journald 压缩/持久化选项，见 [journald 配置与持久化](0587_Tools_OS_journald.md)          |
| 容器/云镜像                | 精简镜像、`cloud-init` 只启用必要模块，见 [cloud-init](0486_Linux_Install_CloudInit.md) |
| 用 Preload/snap 优化     | 桌面首登录慢常来自 snap/GNOME 插件                                                   |

## 5 验证与回归

优化后重复 `systemd-analyze`（3 次取平均），记录基线；在 CI/镜像构建中加入启动时间回归检测，见
[性能回归测试](0638_Linux_Perf_Regression.md)。

## 嵌入式极致方案

| 方案                         | 说明                                                         |
| -------------------------- | ---------------------------------------------------------- |
| 精简 init（BusyBox init）      | 见 BusyBox                                                  |
| Falcon mode（U-Boot 直接启动内核） | 跳过 SPL 之后的 U-Boot，见 [U-Boot](0472_Linux_Embedded_UBoot.md) |
| 冻结/快照启动（hibernation image） | 恢复比冷启动快                                                    |
| 只读根 + overlay              | 见 squashfs 与只读根文件系统                                        |

## Reference

  - [Boot time optimization (elinux.org)](https://elinux.org/Boot_Time)
  - `man systemd-analyze`
