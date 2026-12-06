-----

| Title     | Linux Deploy Postfix                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:06Z`                               |
| Updated @ | `2026-12-06T03:19:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/623) |

-----

# Postfix 邮件服务

**Postfix** 是 Linux 上最常用的
MTA（邮件传输代理）：负责**收发、转发、投递**邮件。完整邮件系统由多个组件组成：MTA（Postfix）+
MDA/IMAP（Dovecot）+ 反垃圾（Rspamd/SpamAssassin）+ DKIM/SPF/DMARC 验证。

## 邮件流转

``` mermaid
flowchart LR
    A["MUA 邮件客户端"] -->|SMTP 587 提交| B["Postfix 发送方 MTA"]
    B -->|SMTP 25 MX 查询| C["对方 MTA"]
    C --> D["MDA Dovecot LMTP 投递到 Maildir"]
    D --> E["MUA IMAP 993 收信"]
```

图中：客户端通过 587 提交邮件给 MTA，MTA 查询收件域的 **MX 记录**，用 25 端口投递到对方 MTA，最终由 MDA
写入邮箱，用户通过 IMAP/POP3 读取。

## 安装与配置

``` bash
sudo apt install postfix mailutils
sudo dpkg-reconfigure postfix            # 选 Internet Site
postconf -n                              # 当前非默认配置
sudo postfix check ; sudo systemctl reload postfix
```

`/etc/postfix/main.cf`：

``` text
myhostname = mail.example.com
mydomain = example.com
myorigin = $mydomain
inet_interfaces = all
mydestination = $myhostname, localhost.$mydomain, $mydomain
mynetworks = 127.0.0.0/8 [::1]/128
home_mailbox = Maildir/
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.example.com/fullchain.pem
smtpd_tls_key_file  = /etc/letsencrypt/live/mail.example.com/privkey.pem
smtpd_tls_security_level = may
smtp_tls_security_level = may
smtpd_relay_restrictions = permit_mynetworks permit_sasl_authenticated defer_unauth_destination
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
```

## 测试与队列

``` bash
echo "body" | mail -s "test" user@example.com
postqueue -p ; mailq                      # 邮件队列
sudo postqueue -f                         # 立即重试
sudo postsuper -d ALL deferred            # 删除延迟队列
sudo tail -f /var/log/mail.log            # 日志，见 [日志](0136_Logs.md)
postmap -q user@example.com hash:/etc/postfix/virtual
swaks --to a@example.com --server localhost       # SMTP 测试工具
```

## 发信可达性（避免进垃圾箱）

| 记录            | 作用                                             |
| ------------- | ---------------------------------------------- |
| **MX**        | 指向收信服务器                                        |
| **SPF**       | `v=spf1 ip4:1.2.3.4 -all`，声明哪些 IP 可发信          |
| **DKIM**      | 邮件签名，`opendkim`/`rspamd` 生成密钥并发布 DNS 公钥        |
| **DMARC**     | `v=DMARC1; p=quarantine; rua=mailto:...`，策略与报告 |
| **PTR（反向解析）** | 发信 IP 的反向域名需匹配主机名                              |
| 25 端口         | 云厂商常默认封禁，需申请                                   |

## 简易方案

只需要让服务器**发送告警邮件**时，不必自建完整邮件系统，用 `msmtp` 或 Postfix 作为 relay 转发到 SMTP
服务商（SES、企业邮箱）：`relayhost = [smtp.example.com]:587` + SASL。

``` bash
dig MX example.com +short ; dig TXT example.com +short       # 见 [DNS 配置与 dig](0269_Tools_Networks_DNS.md)
```

## 注意

  - **避免开放中继**：`smtpd_relay_restrictions` 配置错会被垃圾邮件滥用。
  - 强制 TLS、限制 SASL 认证来源，配合 [fail2ban](0289_Security_fail2ban.md)。
  - 证书见 [Let's Encrypt 与 certbot](0601_Security_LetsEncrypt.md)。

## Reference

  - [Postfix 文档](https://www.postfix.org/documentation.html)
