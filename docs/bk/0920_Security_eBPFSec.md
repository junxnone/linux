-----

| Title     | Security eBPFSec                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:45Z`                               |
| Updated @ | `2026-12-07T04:02:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/920) |

-----

# eBPF 安全

eBPF 与安全有**两面**：作为**防御工具**（运行时检测与阻断、网络策略、LSM 钩子），也作为**攻击面**（eBPF
子系统漏洞、被用来做 rootkit）。基础见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 防御用途

| 能力                                 | 工具/机制                                                                                                                                  |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **运行时检测**                          | Falco、Tracee、Tetragon（系统调用/进程/文件/网络），见 [Tracee 与 Falco](0684_Security_Falco.md)、[eBPF 可观测 Cilium 与 Pixie](0896_Linux_Cloud_eBPFObs.md) |
| **BPF LSM**（`CONFIG_BPF_LSM`，5.7+） | 用 eBPF 程序挂在 **LSM 钩子**上做访问控制（`file_open`、`bprm_check_security`、`socket_connect`），**动态加载、可编程**，无需重编译内核                                  |
| **网络策略**                           | Cilium 的 L3–L7 策略、XDP DDoS 过滤，见 [XDP 入门](0665_Linux_Perf_XDP.md)                                                                       |
| **seccomp-bpf**                    | 经典 BPF 过滤系统调用，见 [seccomp profile](0922_Security_seccompProfile.md)                                                                     |
| **cgroup BPF**                     | `cgroup/sock_addr`、`cgroup/connect4` 控制容器出站连接                                                                                          |
| 阻断                                 | Tetragon `Sigkill`/`Override` 动作                                                                                                       |

BPF LSM 例子（C）：

``` c
SEC("lsm/bprm_check_security")
int BPF_PROG(deny_tmp_exec, struct linux_binprm *bprm) {
    char path[64]; bpf_probe_read_kernel_str(path, sizeof path, bprm->filename);
    if (bpf_strncmp(path, 5, "/tmp/") == 0) return -EPERM;       // 禁止执行 /tmp 下的程序
    return 0;
}
```

启用：`cat /sys/kernel/security/lsm` 含 `bpf`；启动参数 `lsm=...,bpf`。见
[LSM](0415_Linux_Kernel_Security_LSM.md)。

## 攻击面与加固

``` mermaid
flowchart TD
    A["攻击者 想要 利用 eBPF"] --> B["非特权 加载 BPF 程序 利用 verifier 漏洞 提权"]
    A --> C["特权 获得后 加载 BPF rootkit 隐藏进程 文件 劫持 syscall 外传数据"]
    D["防御"] --> E["unprivileged_bpf_disabled 1 或 2 禁止非特权加载"]
    D --> F["CAP_BPF CAP_PERFMON 最小授权 容器 默认无"]
    D --> G["bpf_jit_harden 2 与 lockdown 限制 读内核内存"]
    D --> H["审计 bpf 系统调用 监控 bpftool prog list 异常程序"]
```

图中：两类威胁——**verifier/JIT 漏洞**让非特权用户提权（历史多个 CVE），以及**攻击者拿到 root 后用 BPF
做隐蔽后门**。

``` bash
sysctl kernel.unprivileged_bpf_disabled                       # 1 禁止非特权（可恢复）/ 2 永久禁用到重启
sudo sysctl -w kernel.unprivileged_bpf_disabled=2 net.core.bpf_jit_harden=2 net.core.bpf_jit_kallsyms=0
sudo bpftool prog list ; sudo bpftool map list ; sudo bpftool net ; sudo bpftool link list     # 排查异常/隐藏程序
sudo auditctl -a always,exit -F arch=b64 -S bpf -k bpf_load ; sudo ausearch -k bpf_load       # 审计加载，见 [审计 auditd](0291_Security_auditd.md)
cat /sys/kernel/security/lockdown                              # integrity/confidentiality 限制 BPF 读内核内存，见 [lockdown 模式](0776_Linux_Kernel_Lockdown.md)
```

## 防护建议

| 措施                                    | 说明                                                                                                                                   |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| 禁止非特权 BPF                             | `kernel.unprivileged_bpf_disabled=1/2`                                                                                               |
| 容器不授予 `CAP_BPF/SYS_ADMIN/CAP_PERFMON` | 默认 seccomp 禁用 `bpf`，见 [seccomp profile](0922_Security_seccompProfile.md)、[capabilities](0413_Linux_Kernel_Container_Capabilities.md) |
| 及时更新内核                                | verifier 漏洞修复，见 [CVE 与补丁管理](0913_Security_CVEPatch.md)                                                                               |
| Secure Boot + lockdown                | 防 root 绕过，见 [Secure Boot 与 MOK](0707_Linux_Boot_SecureBoot.md)                                                                       |
| 监控 `bpf()` 调用和已加载程序                   | 对基线外的程序告警（Falco/Tetragon 规则、auditd）                                                                                                  |
| 对 BPF 工具本身的供应链                        | agent 是高特权，见 [Trivy 镜像扫描](0916_Linux_Security_Trivy.md)                                                                              |
| 证书化 BPF 程序签名（`BPF signing`，6.x 进行中）   | 只允许签名程序加载                                                                                                                            |

## 对比

| 机制                     | 灵活性        | 开销  | 说明                                                                                                         |
| ---------------------- | ---------- | --- | ---------------------------------------------------------------------------------------------------------- |
| SELinux/AppArmor       | 策略语言       | 低   | 静态策略，见 [SELinux 策略编写](0919_Security_SELinuxPolicy.md)、[AppArmor profile](0910_Security_AppArmorProfile.md) |
| Landlock               | 进程自限       | 低   | 见 [Landlock](0774_Linux_Kernel_Landlock.md)                                                                |
| **BPF LSM / Tetragon** | **可编程、动态** | 低–中 | 自定义检测逻辑                                                                                                    |
| 内核模块                   | 极高         | 低   | 风险大、需签名，见 [内核模块签名](0700_Linux_Kernel_ModSign.md)                                                           |

verifier 原理见 [eBPF verifier](0782_Linux_Kernel_BPFVerifier.md)。

## Reference

  - [内核文档 BPF LSM](https://docs.kernel.org/bpf/prog_lsm.html)
