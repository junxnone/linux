-----

| Title     | Security Kali                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:28:34Z`                               |
| Updated @ | `2026-12-07T03:28:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/927) |

-----

# 渗透测试环境 Kali

**Kali Linux**（Offensive Security）是预装数百个**安全测试工具**的 Debian
系发行版。**只能在获得明确授权的目标上使用**（自己的实验室、授权的渗透测试合同、CTF）；未授权测试属违法。本文说明**如何搭建合法、隔离的测试环境**与基本工作流。

## 搭建隔离实验室

``` mermaid
flowchart TD
    A["宿主机 虚拟化 KVM VirtualBox VMware"] --> B["Kali 攻击机 VM"]
    A --> C["靶机 VM DVWA Metasploitable VulnHub HackTheBox 自建"]
    B --- N["host-only 或 内部网络 与互联网隔离"]
    C --- N
    A --> D["快照 随时回滚"]
```

图中：把 Kali 与**靶机放在隔离的虚拟网络**（host-only/内部网络），不连生产网络和互联网；**快照**保证可重复，见 [KVM
与
QEMU](0298_Linux_Virtualization_KVM.md)、[libvirt](0299_Linux_Virtualization_libvirt.md)、[Vagrant](0616_Linux_Virtualization_Vagrant.md)。

``` bash
# 安装方式：官方 ISO/虚拟机镜像、WSL2（kali-linux）、Docker：docker run -it kalilinux/kali-rolling
sudo apt update ; sudo apt install -y kali-linux-headless          # 元包：default / large / headless / everything
sudo virsh net-define hostonly.xml                                  # 创建隔离网络
```

## 常见工具与用途

| 阶段      | 工具                                                  | 用途                                                                      |
| ------- | --------------------------------------------------- | ----------------------------------------------------------------------- |
| 信息收集    | `nmap`、`masscan`、`amass`、`theHarvester`、`whatweb`   | 端口/服务/子域名，见 [nmap](0062_Tools_nmap.md)                                  |
| 漏洞扫描    | `nikto`、`nuclei`、`OpenVAS/GVM`、`wpscan`             | 已知漏洞/配置                                                                 |
| Web 测试  | **Burp Suite**、`sqlmap`、`ffuf`/`gobuster`、`zaproxy` | 代理、注入、目录爆破                                                              |
| 漏洞利用    | **Metasploit**（`msfconsole`）、`searchsploit`         | 验证漏洞（授权内）                                                               |
| 口令      | `hydra`、`john`、`hashcat`                            | 口令强度审计                                                                  |
| 网络/嗅探   | `wireshark`、`tcpdump`、`bettercap`、`responder`       | 见 [Wireshark](0274_Tools_Networks_Wireshark.md)                         |
| 无线      | `aircrack-ng`、`kismet`、`wifite`                     | 仅限自己的网络，见 [Wi-Fi iw 与 wpa\_supplicant](0580_Tools_Networks_WiFi.md)     |
| 后渗透/AD  | `impacket`、`BloodHound`、`crackmapexec`、`evil-winrm` | 域环境评估，见 [Kerberos](0911_Security_Kerberos.md)                           |
| 逆向/取证   | `ghidra`、`radare2`、`gdb`、`binwalk`、`volatility`     | 见 [取证 Volatility](0924_Security_Volatility.md)、[gdb](0243_Tools_gdb.md) |
| 社工/钓鱼演练 | `gophish`、`setoolkit`                               | 授权的意识测试                                                                 |

## 基本工作流（授权测试）

1.  **范围与授权**：书面授权、测试窗口、范围（IP/域名）、禁止项、联系人。
2.  侦察 → 枚举 → 漏洞分析 → 利用（限范围）→ 后渗透（证明影响）→ **清理** → **报告**（风险、复现、修复建议，CVSS
    评分，见 [CVE 与补丁管理](0913_Security_CVEPatch.md)）。

<!-- end list -->

``` bash
nmap -sC -sV -p- --min-rate 1000 -oA scan 10.10.10.5                # 全端口 + 默认脚本 + 版本
nikto -h http://10.10.10.5 ; ffuf -u http://10.10.10.5/FUZZ -w /usr/share/wordlists/dirb/common.txt
searchsploit apache 2.4 ; msfconsole -q -x "search type:exploit name:vsftpd"
hashcat -m 0 hashes.txt /usr/share/wordlists/rockyou.txt            # 仅限授权的口令审计
```

## 练习靶场

| 靶场                                                                | 说明                   |
| ----------------------------------------------------------------- | -------------------- |
| **Metasploitable 2/3、DVWA、OWASP Juice Shop、WebGoat**              | 自己部署的漏洞应用（Docker 一键） |
| **HackTheBox、TryHackMe、VulnHub、PortSwigger Web Security Academy** | 合法在线/离线靶场，含教程        |
| CTF（picoCTF 等）                                                    | 比赛                   |
| 自建 AD 实验室（GOAD）                                                   | 域环境练习                |

``` bash
docker run -d -p 8080:80 vulnerables/web-dvwa ; docker run -d -p 3000:3000 bkimminich/juice-shop     # 本地靶机
```

## 防守视角的用法

渗透工具也服务**防守**：自测暴露面、验证
[防火墙](0271_Tools_Networks_Firewall.md)/WAF/[Suricata](0915_Security_Suricata.md)
能否检测、复现告警，验证 [SSH
安全加固](0599_Security_SSH_Hardening.md)、[系统加固](0290_Security_Hardening.md)
效果，并做**紫队**演练。

## 注意与合规

  - **绝不攻击未授权目标**；云环境遵守厂商**渗透测试政策**（AWS/Azure 有明确规则）。
  - Kali 默认**不是日常桌面**：旧版默认 root，新版普通用户；不要在其中保存敏感个人数据，更新工具链定期。
  - 实验室网络要隔离，防止**恶意样本/漏洞靶机**外泄。
  - 记录一切操作，便于报告与复盘；敏感发现（口令、数据）按约定保护与销毁。
  - 学习路径：先掌握 [Linux 基础](0476_Linux_Basic_LearningPath.md)、网络协议、[TCP
    状态机](0751_Linux_Kernel_TCPState.md)，再学工具。

## Reference

  - [Kali 文档](https://www.kali.org/docs/)
  - [OWASP Testing
    Guide](https://owasp.org/www-project-web-security-testing-guide/)
