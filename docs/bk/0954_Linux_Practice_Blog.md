-----

| Title     | Linux Practice Blog                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:36:14Z`                               |
| Updated @ | `2026-12-07T03:36:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/954) |

-----

# 搭建博客与反向代理

在 VPS 或家庭服务器上搭建个人博客：**静态站点生成器**（Hugo、Hexo、MkDocs）+ **Nginx/Caddy** 反向代理
+ **HTTPS**。

## 架构

``` text
浏览器 → 80/443 → Nginx(TLS, 缓存) → 静态文件目录
                           └─ /api → 127.0.0.1:8080 (动态服务，可选)
```

## 步骤

``` bash
# 1. 生成站点
hugo new site blog && cd blog && hugo --minify          # 输出 public/
rsync -avz public/ user@server:/var/www/blog/
# 2. Nginx 站点配置 /etc/nginx/conf.d/blog.conf
```

``` nginx
server {
    listen 80;
    server_name blog.example.com;
    root /var/www/blog;
    index index.html;
    location / { try_files $uri $uri/ =404; }
    location /api/ { proxy_pass http://127.0.0.1:8080; proxy_set_header Host $host; proxy_set_header X-Real-IP $remote_addr; }
    location ~* \.(css|js|png|jpg|svg)$ { expires 30d; }
}
```

``` bash
sudo nginx -t && sudo systemctl reload nginx
# 3. HTTPS：Let's Encrypt
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d blog.example.com               # 自动改写配置并续期
sudo systemctl list-timers | grep certbot
```

## 要点

| 项          | 做法                                                                  |
| ---------- | ------------------------------------------------------------------- |
| 域名与 DNS    | A/AAAA 记录指向服务器 IP                                                   |
| 防火墙        | 只开 80/443、SSH，见 [服务器初始化清单](0951_Linux_Practice_ServerInit.md)       |
| 自动部署       | Git push 触发 CI 构建并同步，见 [自建 CI 服务器](0953_Linux_Practice_CIServer.md) |
| 安全头        | HSTS、`X-Content-Type-Options`；隐藏版本 `server_tokens off`              |
| 负载与高可用     | 见 [Nginx 负载均衡](0904_Linux_Cloud_Nginx_LB.md)                        |
| 家庭宽带无公网 IP | 用 Cloudflare Tunnel 或 frp 穿透                                        |

Nginx 基础配置见 [Nginx](0584_Tools_Networks_Nginx.md)。

## Reference

  - Nginx、Hugo、certbot 官方文档
