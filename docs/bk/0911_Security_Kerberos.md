-----

| Title     | Security Kerberos                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:26:41Z`                               |
| Updated @ | `2026-12-07T04:02:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/911) |

-----

# Kerberos

**Kerberos** 是基于**票据（ticket）**的网络认证协议：用户**只用口令向 KDC
认证一次**，之后凭**票据**访问各服务，口令**不在网络上传输**，支持**单点登录（SSO）与双向认证**。Active
Directory、FreeIPA、NFSv4、SSH（GSSAPI）、Hadoop 都用它。

## 流程

``` mermaid
sequenceDiagram
    participant U as 用户
    participant AS as KDC 认证服务 AS
    participant TGS as KDC 票据授予服务 TGS
    participant S as 服务 如 ssh nfs
    U->>AS: 请求 TGT 用户名
    AS->>U: TGT 加密 加 会话密钥 用用户密钥加密
    U->>TGS: TGT 加 请求访问 服务 S
    TGS->>U: 服务票据 ST 用服务密钥加密
    U->>S: ST 加 认证符
    S->>U: 双向认证应答 建立会话
```

图中：KDC（Key Distribution Center）由 **AS 与 TGS** 组成；用户先拿
**TGT（票据授予票据）**，再用它换各服务的**服务票据**；服务用自己的密钥（keytab）解密验证。

## 概念

| 术语        | 说明                                                                    |
| --------- | --------------------------------------------------------------------- |
| Realm     | 管理域，大写 `EXAMPLE.COM`                                                  |
| Principal | 身份：`alice@EXAMPLE.COM`、`host/web01.example.com@EXAMPLE.COM`、`nfs/...` |
| KDC       | 密钥分发中心                                                                |
| keytab    | 服务的密钥文件（`/etc/krb5.keytab`），保护好                                       |
| 票据缓存      | `klist` 查看，`kdestroy` 销毁                                              |

## 使用

``` bash
sudo apt install krb5-user                                # 客户端，配置 /etc/krb5.conf：default_realm、[realms] kdc=...
kinit alice@EXAMPLE.COM ; klist ; kdestroy
ssh -K alice@host                                          # GSSAPI 委派，免密登录；sshd 需 GSSAPIAuthentication yes
sudo kadmin.local -q "addprinc -randkey host/web01.example.com" ; sudo kadmin.local -q "ktadd -k /etc/krb5.keytab host/web01.example.com"
kvno host/web01.example.com ; klist -ket /etc/krb5.keytab
```

最小 KDC（MIT）：`apt install krb5-kdc
krb5-admin-server`，`krb5_newrealm`。生产更常用 **FreeIPA/AD**，见
[OpenLDAP](0624_Linux_Deploy_OpenLDAP.md)、[LDAP 与
SSSD](0912_Security_LDAPSSSD.md)。

## 要点与排错

| 点           | 说明                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------- |
| **时间同步**    | 时钟偏差默认 \> 5 分钟认证失败，见 [NTP 与 chrony](0280_Tools_OS_chrony.md)                                                        |
| **DNS 正反解** | 主机名必须一致，FQDN；`rdns=false` 可放宽                                                                                       |
| 加密类型        | 优先 AES（`aes256-cts`），禁用 DES/RC4                                                                                     |
| 常见错误        | `Clock skew too great`、`Server not found in Kerberos database`（SPN/DNS）、`Preauthentication failed`、`Ticket expired` |
| 票据寿命        | 默认 10 小时可续期 7 天                                                                                                     |
| 与 PAM       | `pam_krb5`/SSSD 登录获取 TGT，见 [PAM 认证](0065_Security_PAM.md)                                                           |
| 安全          | keytab 权限 600；Kerberoasting、黄金票据（保护 krbtgt）；监控 4768/4769 事件                                                         |

## Reference

  - [MIT Kerberos](https://web.mit.edu/kerberos/krb5-latest/doc/)
