-----

| Title     | Security LetsEncrypt                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:32Z`                               |
| Updated @ | `2026-12-06T03:14:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/601) |

-----

# Let's Encrypt 与 certbot

**Let's Encrypt** 是免费、自动化的公共 CA，签发 90 天有效期的 DV 证书。**certbot** 是官方 ACME
客户端：证明你控制域名，自动获取并续期证书。证书原理见 [openssl 与证书](0600_Security_openssl.md)。

## ACME 验证方式

| 方式          | 说明                                             | 适用                    |
| ----------- | ---------------------------------------------- | --------------------- |
| HTTP-01     | 在 `http://域名/.well-known/acme-challenge/` 放置令牌 | 有公网 80 端口的网站          |
| DNS-01      | 添加 `_acme-challenge` TXT 记录                    | **泛域名**、内网/无公网 80 的服务 |
| TLS-ALPN-01 | 在 443 上用特殊 TLS 握手                              | 只开放 443               |

``` mermaid
sequenceDiagram
    participant C as certbot
    participant L as Let's Encrypt
    participant W as 你的服务器 或 DNS
    C->>L: 申请域名证书
    L->>C: 挑战令牌
    C->>W: 放置令牌 HTTP 文件 或 DNS TXT
    L->>W: 验证令牌
    L->>C: 签发证书 90 天
```

图中：CA 通过检查"令牌是否出现在你控制的位置"来确认域名所有权，全程无需人工参与。

## 使用

``` bash
sudo snap install --classic certbot       # 官方推荐，或 apt install certbot python3-certbot-nginx
# Nginx 插件：自动改配置并签发
sudo certbot --nginx -d example.com -d www.example.com
sudo certbot --apache -d example.com
# standalone：临时启动 80 端口验证
sudo certbot certonly --standalone -d example.com
# webroot：不中断现有服务
sudo certbot certonly --webroot -w /var/www/html -d example.com
# 泛域名（DNS-01，需要 DNS 插件或手动）
sudo certbot certonly --manual --preferred-challenges dns -d '*.example.com' -d example.com
sudo certbot certonly --dns-cloudflare --dns-cloudflare-credentials ~/.secrets/cf.ini -d '*.example.com'
```

证书位置：`/etc/letsencrypt/live/<域名>/`：`fullchain.pem`（服务器证书+中间）、`privkey.pem`（私钥）、`cert.pem`、`chain.pem`。

## 续期

``` bash
sudo certbot certificates                # 查看到期时间
sudo certbot renew --dry-run             # 演练续期
systemctl list-timers | grep certbot     # snap/apt 默认自带 timer 每天两次检查
sudo certbot renew --deploy-hook "systemctl reload nginx"
```

续期钩子在 `/etc/letsencrypt/renewal-hooks/{pre,deploy,post}/`。

## 与 Nginx 配合

``` nginx
ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;
```

见 [Nginx 反向代理](0584_Tools_Networks_Nginx.md)。

## 常见问题

| 问题                       | 原因                                                         |
| ------------------------ | ---------------------------------------------------------- |
| `Timeout during connect` | 80 端口未开放，防火墙或云安全组，见 [防火墙](0271_Tools_Networks_Firewall.md) |
| 域名解析错误                   | DNS 未生效或指向别的 IP，`dig example.com`                          |
| 速率限制                     | 同一域名每周限制 5 份重复证书，测试用 `--staging`                           |
| 内网服务                     | 用 DNS-01，或使用内部 CA / 自签名                                    |
| 续期失败                     | 80 端口被占、插件凭据过期                                             |

## 替代客户端

`acme.sh`（纯 Shell，DNS API 丰富）、`lego`（Go）、`Caddy`（自动 HTTPS
内置）、`traefik`（内置 ACME）。

## Reference

  - [Let's Encrypt 文档](https://letsencrypt.org/docs/)
  - [Certbot](https://certbot.eff.org/)
