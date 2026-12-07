-----

| Title     | Security CVEPatch                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:26:55Z`                               |
| Updated @ | `2026-12-07T04:02:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/913) |

-----

# CVE 与补丁管理

**CVE（Common Vulnerabilities and Exposures）**
是漏洞的公开编号（`CVE-2024-3094`），**CVSS**
给出严重度评分。**补丁管理**是持续的流程：**发现影响面 → 评估优先级 → 测试 → 部署
→ 验证 → 记录**。

## 信息来源

| 来源           | 内容                                                          |
| ------------ | ----------------------------------------------------------- |
| NVD / MITRE  | CVE 描述、CVSS、受影响版本                                           |
| 发行版安全公告      | Ubuntu USN、Debian DSA、RHEL RHSA（含修复版本）                      |
| **CISA KEV** | **已被在野利用**的漏洞清单（最高优先级）                                      |
| **EPSS**     | 被利用概率评分                                                     |
| 厂商/上游        | 内核 CNA 批量 CVE，见 [稳定版回移流程](0868_Linux_Dev_StableBackport.md) |

## 查询本机

``` bash
apt list --upgradable ; apt changelog openssl | grep -i CVE ; sudo unattended-upgrade --dry-run
sudo apt install debsecan ; debsecan --suite $(lsb_release -cs) --only-fixed       # Debian：已有修复的 CVE
sudo dnf updateinfo list security ; sudo dnf updateinfo info --cve CVE-2024-3094 ; sudo dnf check-update --security
ubuntu-security-status ; pro fix CVE-2024-3094                                       # Ubuntu
uname -r ; cat /sys/devices/system/cpu/vulnerabilities/*                              # 内核与 CPU 缓解，见 [微码与漏洞缓解的性能影响](0647_Linux_Perf_Mitigations.md)
trivy fs / ; trivy image app:1.0 ; grype dir:/                                         # 扫描软件包与镜像，见 [Trivy 镜像扫描](0916_Linux_Security_Trivy.md)
```

**注意**：发行版常**回移修复而不升版本号**（`openssl 3.0.2-0ubuntu1.15` 已修
CVE），只比对上游版本会误报，要查发行版公告或 `changelog`。

## 优先级判断

``` mermaid
flowchart TD
    A["新 CVE"] --> B{"本环境 使用 该组件 且 版本受影响"}
    B -->|否| X["记录 无需处理"]
    B -->|是| C{"在 CISA KEV 或 有公开利用 EPSS 高"}
    C -->|是| D["紧急 24 到 72 小时 内修复 或 缓解"]
    C -->|否| E{"暴露面 互联网 内网 CVSS 与 业务重要性"}
    E -->|高| F["本周 修复"]
    E -->|低| G["纳入 月度 补丁窗口"]
```

图中：**可利用性 + 暴露面 + 资产价值**比单纯 CVSS 更重要；无补丁时先**缓解**（禁用功能、WAF/防火墙规则、配置加固）。

## 流程

1.  **资产清单**（软件版本、容器镜像、SBOM，见 [SBOM](0918_Security_SBOM.md)）。
2.  自动订阅公告，扫描比对。
3.  **测试环境验证**，灰度（金丝雀）→ 分批。
4.  部署：`unattended-upgrades`（安全更新自动）、Ansible 批量，见
    [Ansible](0627_Linux_Ops_Ansible.md)；内核/glibc 需**重启**或 [livepatch
    热补丁](0699_Linux_Kernel_Livepatch.md)。
5.  **验证**：重新扫描、`needrestart`（找仍使用旧库的进程）、`checkrestart`。
6.  回滚预案、变更记录与审计。

<!-- end list -->

``` bash
sudo apt install unattended-upgrades needrestart ; sudo dpkg-reconfigure -plow unattended-upgrades
sudo needrestart -r l ; sudo lsof -nP +c0 | grep 'DEL.*libssl'                 # 已更新但进程仍在用旧库
sudo reboot ; uname -r ; cat /var/run/reboot-required
```

## 常见难点

| 问题        | 对策                                                            |
| --------- | ------------------------------------------------------------- |
| 无法立即升级    | 缓解措施 + 网络隔离 + 监控利用迹象                                          |
| 容器镜像里的旧库  | 重建镜像（CI 定期重建）、基础镜像更新，见 [镜像构建 CI](0900_Linux_Cloud_ImageCI.md) |
| 第三方/自编译软件 | 订阅上游，纳入 SBOM                                                  |
| 大量误报      | 以发行版安全跟踪器为准，VEX 声明"不受影响"                                      |
| 补丁致故障     | 灰度、快照、回滚，见 [快照](0293_Linux_Backup_Snapshot.md)                |

合规加固基线见 [OpenSCAP 合规扫描](0604_Security_OpenSCAP.md)、[lynis
安全审计](0603_Security_lynis.md)。

## Reference

  - [CISA
    KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
  - [FIRST EPSS](https://www.first.org/epss/)
