-----

| Title     | Security 2FA                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:28:27Z`                               |
| Updated @ | `2026-12-07T03:28:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/926) |

-----

# 双因子认证

**多因素认证（MFA/2FA）**
要求**至少两类**凭据：**你知道的**（密码）、**你拥有的**（手机/硬件密钥/令牌）、**你是什么**（指纹）。即使密码泄露，攻击者仍无法登录。Linux
通过 **PAM** 集成 TOTP、FIDO2/U2F、YubiKey。PAM 见 [PAM
认证](0065_Security_PAM.md)。

## 方案对比

| 方案                                         | 抗钓鱼         | 说明                                         |
| ------------------------------------------ | ----------- | ------------------------------------------ |
| **TOTP**（Google Authenticator、`oathtool`）  | 弱（可被实时钓鱼）   | 基于时间的 6 位码，30 秒轮换（RFC 6238）                |
| **FIDO2/WebAuthn/U2F 硬件密钥**（YubiKey、Titan） | **强**（绑定来源） | 私钥不出设备，触摸确认                                |
| 短信/语音                                      | 差           | SIM 劫持，**不推荐**                             |
| 推送确认                                       | 中           | 疲劳攻击（MFA fatigue）                          |
| 智能卡/PIV、TPM                                | 强           | 企业，见 [TPM 与度量启动](0777_Linux_Kernel_TPM.md) |

## SSH + TOTP（Google Authenticator PAM）

``` bash
sudo apt install libpam-google-authenticator
google-authenticator                        # 用户运行：生成密钥、二维码、备用码，保存到 ~/.google_authenticator
# /etc/pam.d/sshd 顶部加：
#   auth required pam_google_authenticator.so nullok       # nullok：未配置用户暂免（迁移期），之后去掉
# /etc/ssh/sshd_config：
#   KbdInteractiveAuthentication yes
#   UsePAM yes
#   AuthenticationMethods publickey,keyboard-interactive   # 先密钥再 TOTP（推荐）
sudo systemctl reload ssh                    # 先保持一个已登录会话再测试，防锁死
```

`AuthenticationMethods publickey,keyboard-interactive` 表示**公钥 +
OTP**两步；仅 `password` + `OTP` 也可。配置要点见 [SSH
安全加固](0599_Security_SSH_Hardening.md)。

## FIDO2 硬件密钥

**SSH 原生支持**（OpenSSH 8.2+）：

``` bash
ssh-keygen -t ed25519-sk -O resident -O verify-required -C "alice@yubikey"      # -sk：安全密钥；-O verify-required 需 PIN
ssh-keygen -K                                                                    # 从密钥取回 resident 密钥
ssh-copy-id -i ~/.ssh/id_ed25519_sk.pub user@host                                # 登录时需触摸密钥
```

**本地登录/sudo**：`pam_u2f`：

``` bash
sudo apt install libpam-u2f ; mkdir -p ~/.config/Yubico ; pamu2fcfg > ~/.config/Yubico/u2f_keys      # 注册（触摸）
# /etc/pam.d/sudo：   auth required pam_u2f.so cue
# 登录管理器：/etc/pam.d/gdm-password 同理（可设 sufficient 作为替代密码，或 required 作为第二因素）
```

## 流程

``` mermaid
sequenceDiagram
    participant U as 用户
    participant S as sshd 与 PAM
    U->>S: 1 公钥认证 或 密码
    S->>U: 2 请求 第二因素 Verification code
    U->>S: 3 输入 TOTP 或 触摸 FIDO2 密钥
    S->>S: 4 pam 模块 验证 时间窗口 内 一次性码 或 签名挑战
    S->>U: 5 登录成功
```

图中：第二因素由 **PAM 模块**校验；TOTP 需要**服务器与手机时间同步**（偏差超过窗口失败），见 [NTP 与
chrony](0280_Tools_OS_chrony.md)。

## 集中式 MFA 与企业

| 方案                                               | 说明                                                                                            |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| **FreeIPA / AD + Kerberos + OTP**                | 集中管理 OTP/智能卡，见 [Kerberos](0911_Security_Kerberos.md)、[LDAP 与 SSSD](0912_Security_LDAPSSSD.md) |
| **Duo、Okta、Authelia、privacyIDEA、FreeRADIUS+OTP** | 统一认证网关/RADIUS，`pam_radius`                                                                    |
| **ssh 证书 + OIDC**（Teleport、Smallstep、Boundary）   | 登录时通过 SSO+MFA 换**短期 SSH 证书**，见 [ssh 证书认证](0541_Tools_Remote_ssh_Cert.md)                      |
| Web 应用                                           | Authelia/Keycloak 前置 [Nginx 反向代理](0584_Tools_Networks_Nginx.md)                               |
| sudo 二次验证                                        | `pam_google_authenticator`/`pam_u2f` 加到 `/etc/pam.d/sudo`                                     |

## 注意事项

  - **先保证恢复手段**：备用码、第二把硬件密钥、带外管理口（IPMI/串口），见 [ipmitool 与
    BMC](0840_Tools_OS_ipmitool.md)；改 PAM 前开着 root 会话。
  - **TOTP 密钥文件**权限 400，属用户；备份在安全位置。
  - 不要对**自动化账号**（CI、监控）强制交互 MFA：用受限密钥 + 命令限制 + 来源 IP 限制。
  - 日志：`pam_unix`/`pam_google_authenticator` 失败记录进入 auth.log，配合 [防火墙与
    fail2ban](0289_Security_fail2ban.md)。
  - 抗钓鱼首选 **FIDO2**；TOTP 作为备用；避免短信。

## Reference

  - [pam\_u2f](https://developers.yubico.com/pam-u2f/)
  - [OpenSSH FIDO](https://www.openssh.com/txt/release-8.2)
