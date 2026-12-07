-----

| Title     | Linux Deploy OpenLDAP                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:13Z`                               |
| Updated @ | `2026-12-07T03:44:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/624) |

-----

# OpenLDAP

**LDAP（Lightweight Directory Access Protocol）**
是目录服务协议，用树形结构存储用户、组、主机等信息，实现**集中身份认证**；**OpenLDAP**
是开源实现（`slapd`）。多台 Linux 服务器可通过 LDAP/SSSD 使用同一套账号，见 [LDAP 与
SSSD](0912_Security_LDAPSSSD.md)。

## 数据模型

``` mermaid
flowchart TD
    A["dc=example,dc=com 根 Base DN"] --> B["ou=people"]
    A --> C["ou=groups"]
    B --> D["uid=alice,ou=people,dc=example,dc=com"]
    C --> E["cn=dev,ou=groups,dc=example,dc=com"]
```

图中：条目（entry）以 **DN（识别名）** 唯一标识，如
`uid=alice,ou=people,dc=example,dc=com`；`dc` 域组件、`ou` 组织单元、`cn`
通用名、`uid` 用户 ID。

| 术语          | 说明                                          |
| ----------- | ------------------------------------------- |
| objectClass | 条目类型，决定可用属性（`inetOrgPerson`、`posixAccount`） |
| LDIF        | 条目的文本交换格式                                   |
| bind        | 认证操作                                        |
| schema      | 属性与类的定义                                     |

## 安装与初始化

``` bash
sudo apt install slapd ldap-utils
sudo dpkg-reconfigure slapd             # 设置域名、管理员密码
sudo ldapsearch -x -LLL -H ldap://localhost -b dc=example,dc=com
sudo ldapsearch -Y EXTERNAL -H ldapi:/// -b cn=config dn      # 配置库 cn=config
```

## 添加条目（LDIF）

``` text
# base.ldif
dn: ou=people,dc=example,dc=com
objectClass: organizationalUnit
ou: people

dn: uid=alice,ou=people,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
uid: alice
cn: Alice
sn: Wang
uidNumber: 10001
gidNumber: 10001
homeDirectory: /home/alice
loginShell: /bin/bash
userPassword: {SSHA}xxxx
```

``` bash
slappasswd -s 'password'                                  # 生成 {SSHA} 哈希
ldapadd -x -D cn=admin,dc=example,dc=com -W -f base.ldif
ldapsearch -x -LLL -b dc=example,dc=com '(uid=alice)' cn mail
ldapmodify -x -D cn=admin,dc=example,dc=com -W -f change.ldif
ldapdelete -x -D cn=admin,dc=example,dc=com -W 'uid=alice,ou=people,dc=example,dc=com'
ldappasswd -x -D ... -W -S 'uid=alice,ou=people,dc=example,dc=com'
```

## 安全

  - 启用 **LDAPS（636）或 StartTLS**，禁止明文简单 bind。
  - 设置 ACL（`olcAccess`）：用户只能改自己的密码，匿名不可读 `userPassword`。
  - 使用 `memberOf` overlay、密码策略 overlay（`ppolicy`）。

## 客户端接入

``` bash
sudo apt install sssd libnss-sss libpam-sss
# /etc/sssd/sssd.conf：id_provider = ldap, ldap_uri, ldap_search_base, ldap_tls_reqcert
sudo pam-auth-update --enable mkhomedir
getent passwd alice                     # 能查到说明 NSS 已生效
```

认证流程见 [PAM 认证](0065_Security_PAM.md)，复制与高可用可用 `syncrepl`（多主/主从）。

## 管理工具

| 工具                                  | 用途                                                                |
| ----------------------------------- | ----------------------------------------------------------------- |
| phpLDAPadmin / LDAP Account Manager | Web 管理                                                            |
| Apache Directory Studio             | 桌面客户端                                                             |
| FreeIPA / 389-ds                    | 带 Kerberos/DNS/CA 的完整身份系统，见 [Kerberos](0911_Security_Kerberos.md) |

## Reference

  - [OpenLDAP 管理员指南](https://www.openldap.org/doc/admin26/)
