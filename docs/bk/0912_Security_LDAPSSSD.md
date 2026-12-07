-----

| Title     | Security LDAPSSSD                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:26:48Z`                               |
| Updated @ | `2026-12-07T03:26:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/912) |

-----

# LDAP 与 SSSD

Linux 要接入**集中账号体系**（OpenLDAP、FreeIPA、Active Directory），用 **SSSD**
作为客户端：缓存身份与认证，通过 **NSS（用户/组查询）+
PAM（认证）**，支持**离线登录**、Kerberos、sudo/ssh
密钥集成。目录服务器见
[OpenLDAP](0624_Linux_Deploy_OpenLDAP.md)。

## 结构

``` mermaid
flowchart LR
    A["login ssh sudo getent"] --> B["PAM pam_sss 与 NSS libnss_sss"]
    B --> C["sssd 守护进程 缓存 离线 多域"]
    C --> D["LDAP AD FreeIPA 服务器 389 636 Kerberos 88"]
```

图中：系统调用经 NSS/PAM 交给 SSSD，SSSD 查询后端并**缓存**，网络断开时可用缓存**离线认证**。

## 配置

``` bash
sudo apt install sssd sssd-ldap sssd-tools libnss-sss libpam-sss ldap-utils
sudo pam-auth-update --enable mkhomedir            # 首次登录自动创建家目录
```

``` ini
# /etc/sssd/sssd.conf（权限必须 600 root）
[sssd]
services = nss, pam, ssh, sudo
domains = example
[domain/example]
id_provider = ldap
auth_provider = ldap
ldap_uri = ldaps://ldap.example.com
ldap_search_base = dc=example,dc=com
ldap_tls_reqcert = demand
ldap_tls_cacert = /etc/ssl/certs/ca.pem
cache_credentials = true
enumerate = false
```

``` bash
sudo systemctl enable --now sssd ; getent passwd alice ; id alice ; su - alice
sudo sssctl domain-status example ; sudo sssctl user-checks alice ; sudo sss_cache -E       # 清缓存
sudo journalctl -u sssd ; sudo sssd -i -d 6                                                  # 调试日志 /var/log/sssd/
```

加入 AD：`realm join example.com`（`realmd` 自动配置
SSSD+Kerberos）；FreeIPA：`ipa-client-install`。

## 要点

| 点                                          | 说明                                                                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| 用 `ldaps://` 或 StartTLS                    | 不要明文 bind，证书见 [openssl 与证书](0600_Security_openssl.md)                                                                     |
| `ldap_search_base`、`ldap_user_search_base` | 限定范围，加速                                                                                                                   |
| `enumerate=false`                          | 大目录别全量枚举                                                                                                                  |
| 缓存                                         | `entry_cache_timeout`，改了账号后 `sss_cache`                                                                                   |
| ssh 公钥                                     | `ldap_user_ssh_public_key` + `AuthorizedKeysCommand sss_ssh_authorizedkeys`，见 [ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md) |
| sudo                                       | `sudoers: sss`（`nsswitch.conf`），见 [sudo 与 sudoers](0204_Tools_OS_sudo.md)                                                 |
| UID 范围                                     | `ldap_id_mapping`（AD SID→UID）或固定 uidNumber                                                                                |
| 访问控制                                       | `access_provider = simple/ldap`、`simple_allow_groups`、`ldap_access_filter`                                                |

## 排错

`id user`
无输出：网络/证书/search\_base；登录失败：`/var/log/sssd/sssd_pam.log`、`pam_sss`
在 `/etc/pam.d`；离线：`sssctl domain-status`；时钟与 DNS 见
[Kerberos](0911_Security_Kerberos.md)。

## Reference

  - [SSSD](https://sssd.io/docs/)
