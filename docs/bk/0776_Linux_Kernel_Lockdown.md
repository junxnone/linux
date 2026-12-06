-----

| Title     | Linux Kernel Lockdown                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:40Z`                               |
| Updated @ | `2026-12-06T03:59:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/776) |

-----

# lockdown 模式

**lockdown LSM（5.4+）** 限制**即使是 root 也不能**做会破坏内核完整性或泄露机密的操作：直接写
`/dev/mem`、加载未签名内核模块、`kexec` 未签名镜像、访问 PCI BAR、`debugfs`、`hibernate` 到未加密
swap、修改 MSR 等。目的是让 **Secure Boot** 的保证不被 root 绕过。

## 两个级别

| 级别                    | 说明                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------ |
| `none`                | 无限制                                                                                        |
| **`integrity`**       | 阻止**修改**运行中内核的途径（`/dev/mem` 写、未签名模块、`kexec` 未签名、`iopl`、`MSR` 写、`debugfs` 写、ACPI 表覆盖）       |
| **`confidentiality`** | 额外阻止**读出**内核机密信息（`/proc/kcore`、`/sys/kernel/debug`、`perf`/`bpf` 读内核内存、`tracefs`、`kprobes`） |

``` bash
cat /sys/kernel/security/lockdown                 # none [integrity] confidentiality
sudo dmesg | grep -i lockdown
# 手动提升（不可降低）
echo integrity | sudo tee /sys/kernel/security/lockdown
echo confidentiality | sudo tee /sys/kernel/security/lockdown
# 启动参数：lockdown=integrity  或  lockdown=confidentiality
```

**不可撤销**：运行时只能提升不能降低（降低需重启；曾有 SysRq+x 内核补丁允许物理用户降级，用于调试）。

## 与 Secure Boot 联动

``` mermaid
flowchart LR
    A["UEFI Secure Boot 启用"] --> B["shim 与 内核 通知 内核 secure boot 状态"]
    B --> C["内核自动进入 lockdown integrity"]
    C --> D["root 无法 加载未签名模块 写 /dev/mem 等"]
```

图中：启用 Secure Boot 的系统**默认进入 lockdown integrity**（多数发行版），否则 root 能直接改内存关闭
Secure Boot 的保证，**见 [Secure Boot 与
MOK](0707_Linux_Boot_SecureBoot.md)**。

## 被限制的操作

| 受限能力                                | 影响示例                                                                               |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| 未签名内核模块                             | NVIDIA/VirtualBox 旧模块需签名，见 [内核模块签名](0700_Linux_Kernel_ModSign.md)                  |
| `/dev/mem`、`/dev/kmem`、`/dev/port`  | `devmem2`、部分硬件调试工具                                                                 |
| `kexec_load`（未签名）                   | 需 `kexec_file_load` + 签名                                                           |
| `/dev/mem` 访问 PCI BAR、`ioperm/iopl` | 老式直接 IO 程序（改用 UIO/VFIO，见 [用户态驱动](0423_Driver_Userspace.md)）                        |
| MSR 写                               | `wrmsr`                                                                            |
| hibernation                         | 休眠需加密 swap                                                                         |
| ACPI 自定义方法/表                        | 内核参数覆盖 DSDT                                                                        |
| `debugfs`                           | 完整访问（confidentiality 下受限），影响 [ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md) 部分功能 |
| `perf`/`bpf` 读内核（confidentiality）   | `bpftrace` 读内核内存受限                                                                 |
| kprobes、`/proc/kcore`               | 调试受限                                                                               |

## 调试与例外

  - 开发/调试时临时在 BIOS 关闭 Secure Boot，或启动参数 `lockdown=none`（Secure Boot
    开启时无效）。
  - 内核调试选项：可使用 `CONFIG_LOCK_DOWN_IN_EFI_SECURE_BOOT`（默认开）。
  - 一些发行版（Fedora、Ubuntu）在 Secure Boot 下可能额外保持 `integrity`，对 `bpf`/`perf`
    的限制可以由 `kernel.unprivileged_bpf_disabled`、`perf_event_paranoid` 调整。
  - 日志示例：`Lockdown: insmod: unsigned module loading is restricted; see
    man kernel_lockdown.7`。

## 与其他安全机制的关系

| 机制          | 关系                                                                                |
| ----------- | --------------------------------------------------------------------------------- |
| Secure Boot | 建立信任根，lockdown 保持运行时信任                                                            |
| 模块签名        | 由 lockdown 强制                                                                     |
| IMA/EVM     | 保护文件完整性，见 [IMA 与 EVM](0773_Linux_Kernel_IMAEVM.md)                                |
| TPM 度量      | 证明启动状态，见 TPM 与度量启动                                                                |
| LSM         | lockdown 是一个 LSM，与 SELinux/AppArmor 并存，见 [LSM](0415_Linux_Kernel_Security_LSM.md) |
| kernel 加固   | 见 [内核加固](0417_Linux_Kernel_Security_Hardening.md)                                 |

## Reference

  - `man 7 kernel_lockdown`
  - [内核文档 lockdown](https://docs.kernel.org/admin-guide/LSM/index.html)
