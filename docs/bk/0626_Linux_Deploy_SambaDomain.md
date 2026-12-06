-----

| Title     | Linux Deploy SambaDomain                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:27Z`                               |
| Updated @ | `2026-12-06T03:19:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/626) |

-----

# Samba 域与共享

Samba 实现 SMB/CIFS 协议，让 Linux 与 Windows 互通：**文件/打印共享**、**加入 Windows
域**、甚至充当 **Active Directory 域控制器**。基础共享见
[Samba](0046_Tools_Remote_Samba.md)。

## 三种角色

| 角色      | 说明                                                 |
| ------- | -------------------------------------------------- |
| 独立文件服务器 | `security = user`，本地账号认证                           |
| 域成员服务器  | `security = ADS`，加入 AD，用域账号认证                      |
| AD 域控制器 | `samba-tool domain provision`，提供 LDAP、Kerberos、DNS |

## 独立共享（smb.conf）

``` ini
[global]
   workgroup = WORKGROUP
   server role = standalone server
   server min protocol = SMB2
   map to guest = never
   log file = /var/log/samba/log.%m

[share]
   path = /srv/share
   read only = no
   valid users = @staff
   create mask = 0660
   directory mask = 0770
   force group = staff
```

``` bash
sudo apt install samba
sudo useradd -M -s /usr/sbin/nologin alice ; sudo smbpasswd -a alice     # Samba 密码独立于系统密码
testparm                                  # 检查配置
sudo systemctl restart smbd nmbd
smbclient -L //localhost -U alice
sudo mount -t cifs //server/share /mnt -o username=alice,uid=1000
sudo smbstatus
```

## 加入 AD 域

``` bash
sudo apt install samba winbind libnss-winbind libpam-winbind krb5-user
```

``` ini
[global]
   workgroup = EXAMPLE
   realm = EXAMPLE.COM
   security = ADS
   idmap config * : backend = tdb
   idmap config * : range = 3000-7999
   idmap config EXAMPLE : backend = rid
   idmap config EXAMPLE : range = 10000-999999
   winbind use default domain = yes
   template shell = /bin/bash
```

``` bash
sudo net ads join -U Administrator
sudo systemctl restart winbind smbd
wbinfo -u ; wbinfo -g ; getent passwd 'EXAMPLE\alice'
```

## 认证流程

``` mermaid
flowchart LR
    A["Windows 或 Linux 客户端"] -->|SMB 445| B["Samba 服务器"]
    B --> C{"角色"}
    C -->|独立| D["本地 passdb"]
    C -->|域成员| E["winbind 向 AD 域控制器 Kerberos NTLM 验证"]
    E --> F["映射为 Linux UID GID idmap"]
```

图中：域成员服务器自己不保存密码，通过 winbind 向 AD 认证并将域用户**映射为本地
UID/GID**（idmap），文件权限因此一致。

## 权限与 ACL

Samba 共享的权限是 **SMB 共享权限 × 文件系统权限（含 POSIX ACL）** 的交集。需要 Windows 风格 ACL
时启用 `vfs objects = acl_xattr`，文件系统挂载带 `acl,user_xattr`，见
[ACL](0287_Security_ACL.md)。

## 排错

| 现象     | 处理                                                                                      |
| ------ | --------------------------------------------------------------------------------------- |
| 连不上    | 445/139 端口，防火墙，[防火墙](0271_Tools_Networks_Firewall.md)                                   |
| 拒绝访问   | 系统用户 + smbpasswd；目录权限；SELinux `samba_share_t`（`setsebool -P samba_enable_home_dirs on`） |
| 域账号无权限 | 时间不同步（Kerberos 要求 \< 5 分钟），见 [NTP 与 chrony](0280_Tools_OS_chrony.md)                    |
| 老设备不兼容 | SMB1 已不安全，尽量升级，避免 `server min protocol = NT1`                                           |

## Reference

  - [Samba Wiki](https://wiki.samba.org/)
