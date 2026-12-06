-----

| Title     | Security OpenSCAP                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:54Z`                               |
| Updated @ | `2026-12-06T03:14:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/604) |

-----

# OpenSCAP 合规扫描

**SCAP（Security Content Automation Protocol）** 是 NIST
的安全自动化标准；**OpenSCAP** 是其开源实现，用 **XCCDF/OVAL**
格式的基线内容扫描系统，输出 HTML 报告，并可生成修复脚本。内容来自 **SCAP Security
Guide（SSG）**，覆盖 CIS、PCI-DSS、DISA STIG、等保等。相比 [lynis
安全审计](0603_Security_lynis.md) 更偏向**标准化合规**。

## 概念

| 术语                  | 含义                                     |
| ------------------- | -------------------------------------- |
| Benchmark / Profile | 基线 / 其中的一组规则（如 `cis`、`pci-dss`、`stig`） |
| Rule                | 一条检查项                                  |
| OVAL                | 检测语言                                   |
| XCCDF               | 基线描述格式                                 |
| ARF                 | 结果报告格式                                 |

## 使用

``` bash
sudo apt install openscap-scanner ssg-base ssg-debderived ssg-applications   # Debian/Ubuntu
sudo dnf install openscap-scanner scap-security-guide                        # RHEL 系
ls /usr/share/xml/scap/ssg/content/ ; ls /usr/share/scap-security-guide/
oscap info /usr/share/scap-security-guide/ssg-rhel9-ds.xml          # 查看可用 Profile
# 扫描并生成 HTML 报告
sudo oscap xccdf eval --profile xccdf_org.ssgproject.content_profile_cis \
  --results results.xml --report report.html /usr/share/scap-security-guide/ssg-rhel9-ds.xml
# 生成修复脚本
sudo oscap xccdf generate fix --profile xccdf_org.ssgproject.content_profile_cis \
  --output fix.sh /usr/share/scap-security-guide/ssg-rhel9-ds.xml
# 直接修复（谨慎）
sudo oscap xccdf eval --remediate --profile ... ssg-rhel9-ds.xml
# 容器镜像与漏洞扫描
oscap-podman IMAGE xccdf eval ...
```

## 流程

``` mermaid
flowchart LR
    A["SCAP 基线内容 ssg-*-ds.xml"] --> B["oscap eval 检查系统配置"]
    B --> C["每条规则 pass fail notapplicable"]
    C --> D["HTML 报告 与 ARF 结果"]
    D --> E["generate fix 生成 Bash 或 Ansible 修复"]
    E --> F["测试环境验证后上生产"]
```

图中：报告按规则列出通过/失败及原因与修复方法；修复内容可导出为 Bash、Ansible 或 Puppet 脚本。

## 实践建议

1.  **先扫描，后修复**；修复脚本在测试环境验证，避免加固破坏业务（如禁用 USB、修改密码策略、挂载选项）。
2.  选与组织合规要求对应的 Profile，对不适用项记录"例外"。
3.  在图形桌面使用 **SCAP Workbench** 可视化定制 Profile（tailoring）。
4.  与配置管理（Ansible）结合：持续扫描，纳入 CI/CD。
5.  扫描结果定期保留，作为审计证据，见 [日志审计与留存策略](0589_Tools_OS_LogAudit.md)。

## 与相关工具对比

| 工具               | 定位                   |
| ---------------- | -------------------- |
| OpenSCAP         | 标准合规基线（CIS、STIG）     |
| Lynis            | 通用加固建议               |
| CIS-CAT          | CIS 官方评估工具           |
| Trivy/Grype      | 软件包与镜像漏洞             |
| Ansible Lockdown | 以 playbook 实施 CIS 加固 |

## Reference

  - [OpenSCAP](https://www.open-scap.org/)
  - [ComplianceAsCode](https://github.com/ComplianceAsCode/content)
