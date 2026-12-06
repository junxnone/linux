-----

| Title     | Linux Kernel Suspend                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:05:24Z`                               |
| Updated @ | `2026-12-06T04:05:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/799) |

-----

# 系统睡眠流程

Linux
支持多种**系统级睡眠状态**：**挂起到内存（suspend-to-RAM，S3）**、**休眠到磁盘（hibernate，S4）**、**空闲挂起（s2idle）**、混合睡眠。笔记本合盖、手机待机、服务器节能都依赖。设备级
[runtime PM](0798_Linux_Kernel_RuntimePM.md) 是它的补充。

## 状态

| 状态                                 | `/sys/power/state` 值 | 内存                  | 说明                                         |
| ---------------------------------- | -------------------- | ------------------- | ------------------------------------------ |
| **s2idle**（Suspend-to-Idle，freeze） | `freeze`             | 保持，CPU 进深度空闲        | 纯软件，所有设备低功耗，**现代笔记本 "Modern Standby"**，唤醒快 |
| **S3**（standby/mem）                | `mem`（`deep`）        | **DRAM 自刷新**        | 除内存几乎断电，约 0.5–1 W，唤醒 1–3 秒                 |
| **S4**（hibernate）                  | `disk`               | 内存写入 swap/文件后**断电** | 零功耗，恢复慢，需要足够 swap                          |
| 混合睡眠                               | `suspend-to-both`    | 同时 S3 和 S4 镜像       | 断电时可回到 S4                                  |

``` bash
cat /sys/power/state                         # freeze mem disk
cat /sys/power/mem_sleep                     # s2idle [deep]
echo deep | sudo tee /sys/power/mem_sleep    # 选择 mem 对应的类型
sudo systemctl suspend ; sudo systemctl hibernate ; sudo systemctl hybrid-sleep ; sudo systemctl suspend-then-hibernate
cat /sys/power/disk                          # platform shutdown reboot suspend
cat /sys/power/resume ; cat /sys/power/image_size
```

## 睡眠流程

``` mermaid
flowchart TD
    A["用户 触发 systemctl suspend 或 合盖"] --> B["冻结用户空间进程 freeze_processes 与 内核线程"]
    B --> C["设备 suspend 回调 按依赖逆序 prepare suspend suspend_late suspend_noirq"]
    C --> D["关闭非引导 CPU 离线 CPU hotplug"]
    D --> E["平台 进入 睡眠 S3 通过 ACPI 写 SLP_TYP 内存自刷新 或 s2idle 进入 idle"]
    E --> F["唤醒事件 键盘 电源键 RTC 网卡 WoL"]
    F --> G["恢复 平台 CPU 上线 设备 resume_noirq resume_early resume complete"]
    G --> H["解冻进程 恢复用户空间"]
```

图中：先**冻结**用户态，再按**依赖反序挂起设备**，关闭其他
CPU，平台进入睡眠；唤醒后以相反顺序恢复。任何一步失败（设备返回错误）都会**中止睡眠并回滚**。

## 设备 PM 回调阶段

| 阶段                                         | 说明                  |
| ------------------------------------------ | ------------------- |
| `prepare`                                  | 通知即将睡眠，不应改变硬件       |
| `suspend`                                  | 保存状态，关闭设备           |
| `suspend_late` / `suspend_noirq`           | 中断已关闭后的挂起（中断处理器之外）  |
| `resume_noirq` / `resume_early` / `resume` | 恢复                  |
| `complete`                                 | 完成，设备可以正常使用         |
| `freeze/thaw/poweroff/restore`             | 休眠（hibernate）使用的另一套 |

驱动实现 `struct dev_pm_ops`：`SET_SYSTEM_SLEEP_PM_OPS(my_suspend,
my_resume)`；可复用 runtime PM：`pm_runtime_force_suspend/resume`，见 [runtime
PM 内核实现](0798_Linux_Kernel_RuntimePM.md)。

## 休眠（hibernate）

``` mermaid
flowchart LR
    A["冻结进程 并 释放 可回收页"] --> B["写内存快照 到 swap 分区 或 swapfile"]
    B --> C["断电关机"]
    C --> D["开机 引导内核 在 initramfs 中 读取 resume= 指定的 swap"]
    D --> E["恢复内存镜像 继续执行"]
```

图中：休眠需要 swap 容量 ≥ 内存镜像大小（压缩后），启动参数 `resume=UUID=...`（和 `resume_offset=`
用于 swapfile）。Secure Boot/lockdown 下要求加密 swap，见 [lockdown
模式](0776_Linux_Kernel_Lockdown.md)；swap 见 [增加
Swap](0083_Ubuntu_IncreaseSwap.md)。

``` bash
# swap 文件休眠：
sudo filefrag -v /swapfile | head -4            # 取第一个 physical_offset
# GRUB: resume=UUID=<swap所在分区> resume_offset=<offset>；更新 initramfs 的 resume 配置
sudo update-initramfs -u
```

## 唤醒源与调试

``` bash
cat /proc/acpi/wakeup                           # ACPI 唤醒设备（一般 echo 设备名 切换）
for d in /sys/devices/**/power/wakeup; do :; done ; grep -r enabled /sys/devices/*/*/power/wakeup 2>/dev/null | head
sudo rtcwake -m mem -s 30                        # 睡 30 秒后 RTC 唤醒（测试）
sudo dmesg | grep -E 'PM:|Freezing|suspend|resume|ACPI: PM'
echo 1 | sudo tee /sys/power/pm_debug_messages ; echo 1 | sudo tee /sys/power/pm_print_times      # 每个设备 suspend 耗时
sudo journalctl -b -u systemd-suspend.service
cat /sys/kernel/debug/suspend_stats               # 成功/失败次数，最后一次失败的设备
cat /sys/power/pm_trace                           # 配合 pm_trace 精确定位卡住的设备
```

| 现象                         | 常见原因                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------- |
| 睡眠失败、立即醒来                  | 唤醒源触发（USB、网卡 WoL、蓝牙），禁用 `/proc/acpi/wakeup`、`power/wakeup`                            |
| 睡眠后黑屏/无法唤醒                 | GPU 驱动 resume bug、固件问题；尝试 `s2idle`/`mem_sleep_default=deep`、更新内核/BIOS                 |
| `Freezing of tasks failed` | 某进程/内核线程不可冻结（D 状态，NFS 挂载）                                                             |
| 唤醒后外设失效                    | 驱动 resume 回调缺陷                                                                        |
| 耗电大（s2idle）                | 设备没进入低功耗：`powertop`、`/sys/kernel/debug/pmc_core/package_cstate_show`（Intel 封装 C10 驻留） |

## 现代待机（s2idle）要点

s2idle 依赖**所有设备进入 runtime-suspend、CPU 进入最深 C-state、封装进入 PC10**，见
[cpuidle 框架](0796_Linux_Kernel_cpuidle.md)；任何一个设备阻止就会耗电。Intel 平台看 `S0ix`
驻留：`sudo cat /sys/kernel/debug/pmc_core/slp_s0_residency_usec`。

## 虚拟机与服务器

服务器通常**不使用睡眠**（用 CPU C-state + 调频）；云主机 `systemctl suspend` 无意义。嵌入式（手机）使用
**wakelock/autosleep**（`/sys/power/autosleep`）。

## Reference

  - [内核文档 system
    sleep](https://docs.kernel.org/admin-guide/pm/sleep-states.html)
  - [内核文档
    devices.rst](https://docs.kernel.org/driver-api/pm/devices.html)
