-----

| Title     | Security SSH Hardening                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:18Z`                               |
| Updated @ | `2026-12-06T03:14:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/599) |

-----

# SSH 安全加固

SSH 是服务器最常被攻击的入口。加固目标：**禁用弱认证、缩小暴露面、限制可登录用户、增加监控**。密钥基础见 [ssh
密钥与免密登录](0188_Tools_Remote_ssh_Key.md)，服务问题见 [sshd
问题](0132_Ubuntu_Issues_sshd.md)。

## 关键配置

`/etc/ssh/sshd_config`（或 `/etc/ssh/sshd_config.d/99-hardening.conf`）：

``` text
Port 22                          # 改端口只能减少噪音，不是安全措施
PermitRootLogin no
PasswordAuthentication no        # 仅密钥登录
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
AllowUsers alice bob             # 或 AllowGroups ssh-users
MaxAuthTries 3
LoginGraceTime 20
ClientAliveInterval 300
ClientAliveCountMax 2
X11Forwarding no
AllowTcpForwarding no            # 不需要时关闭；跳板机需 yes
AllowAgentForwarding no
PermitEmptyPasswords no
PermitUserEnvironment no
Protocol 2
LogLevel VERBOSE                 # 记录公钥指纹
Banner /etc/issue.net
```

``` bash
sudo sshd -t                     # 语法检查
sudo systemctl reload ssh        # 保持现有会话，另开窗口测试后再退出
sudo sshd -T | grep -Ei 'permitroot|passwordauth|allowusers'    # 查看生效配置
```

**先保留一个已登录的会话，再测试新配置**，避免把自己锁在门外。

## 密码学加固

``` text
KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org
Ciphers chacha20-poly1305@openssh.com,aes256-gcm@openssh.com
MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com
HostKeyAlgorithms ssh-ed25519,rsa-sha2-512
```

使用 Ed25519 密钥：`ssh-keygen -t ed25519`；删除过短的 RSA 主机密钥与 DSA/ECDSA 旧密钥，可用
`ssh-audit` 扫描评分。

## 防暴力破解与访问控制

``` mermaid
flowchart TD
    A["互联网连接 22 端口"] --> B["防火墙 只允许受信任网段 或 VPN"]
    B --> C["fail2ban 封禁多次失败的 IP"]
    C --> D["sshd 仅密钥 + 限定用户"]
    D --> E["二次验证 TOTP 或 FIDO2 密钥"]
    D --> F["审计日志 集中收集"]
```

图中：纵深防御——网络层限制来源、fail2ban 自动封禁、sshd 强认证、可选二因素，最后用日志审计，见 [防火墙与
fail2ban](0289_Security_fail2ban.md)。

``` bash
sudo ufw limit OpenSSH                 # 速率限制
sudo apt install fail2ban              # jail.local: [sshd] enabled = true, maxretry = 3
```

## 更高阶

| 措施   | 说明                                                                                     |
| ---- | -------------------------------------------------------------------------------------- |
| 硬件密钥 | `ssh-keygen -t ed25519-sk`（FIDO2/YubiKey）                                              |
| 证书认证 | 集中签发短期证书，见 [ssh 证书认证](0541_Tools_Remote_ssh_Cert.md)                                   |
| 2FA  | `libpam-google-authenticator` + `AuthenticationMethods publickey,keyboard-interactive` |
| 跳板机  | 所有 ssh 先经堡垒机，`ProxyJump`，见 [ssh config 与跳板机](0235_Tools_Remote_ssh_Config.md)          |
| 限制命令 | `authorized_keys` 中 `command="..."`、`from="10.0.0.0/8"`、`no-port-forwarding`           |
| 目录权限 | `~/.ssh` 700，`authorized_keys` 600；StrictModes yes                                     |

## 检查清单

1.  `PermitRootLogin no`、`PasswordAuthentication no`。
2.  白名单用户组。
3.  弱算法清理，`ssh-audit` 通过。
4.  防火墙与 fail2ban。
5.  日志集中，关注 `Failed password`、`Accepted publickey`。
6.  定期轮换密钥，离职立即删除公钥。

## Reference

  - [Mozilla OpenSSH 指南](https://infosec.mozilla.org/guidelines/openssh)
  - [ssh-audit](https://github.com/jtesta/ssh-audit)
