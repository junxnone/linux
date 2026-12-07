-----

| Title     | Tools Networks Nginx                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:41Z`                               |
| Updated @ | `2026-12-07T04:04:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/584) |

-----

# Nginx 反向代理

Nginx 是高性能的 Web
服务器与**反向代理**：位于客户端与后端服务之间，接收请求并转发给后端，再把响应返回。用途：统一入口、HTTPS
终结、静态文件、缓存、限流、负载均衡。代理的概念可对照 [代理总览](0080_Tools_Networks_Proxy.md)。

## 反向代理架构

``` mermaid
flowchart LR
    C["客户端 浏览器"] -->|HTTPS 443| N["Nginx 反向代理"]
    N -->|HTTP 127.0.0.1:8000| A["应用服务 A"]
    N -->|HTTP 127.0.0.1:9000| B["应用服务 B"]
    N --> S["静态文件 /var/www"]
```

图中：客户端只与 Nginx 通信；Nginx 按域名或路径把请求分发给不同后端，并负责 TLS、压缩、缓存、访问日志。后端不暴露公网。

## 安装与基本命令

``` bash
sudo apt install nginx
sudo nginx -t                    # 检查配置语法
sudo systemctl reload nginx      # 平滑重载
sudo systemctl enable --now nginx
sudo tail -f /var/log/nginx/access.log /var/log/nginx/error.log
```

配置位置：`/etc/nginx/nginx.conf`、`/etc/nginx/conf.d/*.conf`、`/etc/nginx/sites-enabled/*`。

## 站点配置示例

``` nginx
server {
    listen 80;
    server_name app.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    location /static/ {
        alias /var/www/app/static/;
        expires 7d;
    }

    location /ws/ {                              # WebSocket
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

证书可用 [Let's Encrypt 与 certbot](0601_Security_LetsEncrypt.md) 获取。

## 常用指令

| 指令                         | 作用                                  |
| -------------------------- | ----------------------------------- |
| `proxy_pass`               | 转发目标                                |
| `proxy_set_header`         | 向后端传递原始信息（Host、客户端 IP）              |
| `proxy_buffering`          | 响应缓冲（流式 SSE 需 off）                  |
| `client_max_body_size`     | 请求体大小（上传）                           |
| `proxy_cache*`             | 缓存                                  |
| `limit_req` / `limit_conn` | 限流                                  |
| `gzip`                     | 压缩                                  |
| `location` 匹配              | 精确 `=` \> 前缀 `^~` \> 正则 `~` \> 普通前缀 |

## 常见问题

  - **502 Bad Gateway**：后端没启动、地址端口错、SELinux 禁止（`setsebool -P
    httpd_can_network_connect 1`）。
  - **504 Gateway Timeout**：后端慢，调 `proxy_read_timeout`。
  - **后端拿到的是 127.0.0.1**：没设置 `X-Forwarded-For`/`X-Real-IP`，应用需要读取该头。
  - `proxy_pass` 带不带末尾 `/` 会影响 URI 改写：`proxy_pass http://b/;` 会去掉
    location 前缀。

多后端和高可用见 [Nginx
负载均衡](0904_Linux_Cloud_Nginx_LB.md)、[HAProxy](0585_Tools_Networks_HAProxy.md)。

## Reference

  - [Nginx 文档](https://nginx.org/en/docs/)
