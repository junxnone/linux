-----

| Title     | Linux Perf Mitigations                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:24:11Z`                               |
| Updated @ | `2026-12-06T03:24:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/647) |

-----

# 微码与漏洞缓解的性能影响

2018 年的 Spectre/Meltdown 以后，CPU
推测执行相关漏洞（L1TF、MDS、TAA、Retbleed、Downfall…）不断出现。**内核补丁
+ CPU 微码**缓解这些漏洞，但通常带来**性能下降**（系统调用密集、虚拟化、IO 密集场景影响最明显）。

## 查看当前缓解状态

``` bash
grep . /sys/devices/system/cpu/vulnerabilities/*
# spectre_v2: Mitigation: Enhanced / Automatic IBRS; IBPB: conditional; RSB filling
# meltdown:  Mitigation: PTI
# mds:       Mitigation: Clear CPU buffers; SMT vulnerable
lscpu | grep -i vulnerab
cat /proc/cpuinfo | grep -m1 microcode
sudo apt install spectre-meltdown-checker && sudo spectre-meltdown-checker
cat /proc/cmdline                          # 是否有 mitigations= 参数
```

## 主要缓解技术与代价

| 缓解                                         | 对应漏洞       | 代价                                                  |
| ------------------------------------------ | ---------- | --------------------------------------------------- |
| **PTI**（页表隔离，KPTI）                         | Meltdown   | 每次内核/用户态切换要切 CR3、TLB 刷新（PCID 减轻）；系统调用多、上下文切换多的负载最敏感 |
| **Retpoline / IBRS / eIBRS**               | Spectre v2 | 间接分支变慢；eIBRS 在新 CPU 上开销小                            |
| **IBPB / STIBP**                           | Spectre v2 | 进程切换时刷新分支预测器                                        |
| **MDS / TAA 清除缓冲区**（`VERW`）                | MDS、TAA    | 每次返回用户态额外开销                                         |
| **SSBD**（Speculative Store Bypass Disable） | Spectre v4 | 默认按进程选择（seccomp），影响特定负载                             |
| **关闭 SMT**                                 | L1TF、MDS   | 吞吐降低，见 [SMT 超线程影响](0644_Linux_Perf_SMT.md)          |
| **Retbleed、SRSO、Downfall**                 | 新漏洞        | 视 CPU 型号开销不同（部分情况 10%–30%）                          |

## 性能影响的来源

``` mermaid
flowchart LR
    A["用户态 到 内核态 切换"] --> B["PTI 切换页表 刷 TLB"]
    B --> C["缓冲区清除 VERW"]
    C --> D["间接分支 retpoline IBRS"]
    D --> E["系统调用 中断 上下文切换 变慢"]
    E --> F["IO 密集 网络 数据库 虚拟化 受影响更大"]
```

图中：缓解主要加在**特权级切换**路径上，所以"计算密集、很少进内核"的程序几乎不受影响，"频繁系统调用/中断"的程序影响大；比较方法可用
`perf stat` 看系统调用与 `sys` 时间占比，见 [CPU 使用率分解 us sy
wa](0311_Linux_Perf_CPUUsage.md)。

## 控制

``` bash
# 内核启动参数
mitigations=off              # 关闭所有可选缓解（只用于可信、隔离环境）
mitigations=auto,nosmt       # 自动并关闭 SMT
nopti                        # 单独关 PTI（CPU 已不受 Meltdown 影响时自动关闭）
spectre_v2=off ; mds=off ; tsx_async_abort=off
```

测试影响：

``` bash
sysbench cpu run ; fio ... ; wrk ...             # 同一负载 on/off 对比
perf stat -e syscalls:sys_enter_read -a sleep 5
dd if=/dev/zero of=/dev/null bs=1 count=2000000   # 系统调用微基准，最敏感
```

对比方法见 [性能回归测试](0638_Linux_Perf_Regression.md)。

## 取舍与安全

  - **多租户云、浏览器所在桌面、运行不可信代码**的环境：应保持缓解开启。
  - 内部独占、可信负载的**HPC/批处理**：可评估关闭以换取性能，但要接受风险，并保证物理隔离。
  - 新 CPU（Ice Lake+、Zen 3+）很多漏洞**硬件已修复**，缓解开销显著降低；这也是更新硬件的一个理由。
  - 微码更新：`intel-microcode`、`amd64-microcode` 包，**需要重启生效**；`dmesg | grep
    microcode` 查看。

## 排查"升级后变慢"

1.  对比升级前后 `/sys/devices/system/cpu/vulnerabilities/*` 与
    `/proc/cmdline`。
2.  `uname -r` 与 `microcode` 版本变化。
3.  比较 `sys` CPU 占比、系统调用速率；差分火焰图，见 [火焰图](0340_Tools_Perf_FlameGraph.md)。
4.  在测试机用 `mitigations=off` 验证是否是缓解造成，再决定策略。

## Reference

  - [内核文档：硬件漏洞](https://docs.kernel.org/admin-guide/hw-vuln/index.html)
  - [Spectre & Meltdown](https://meltdownattack.com/)
