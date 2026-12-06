-----

| Title     | Linux Deploy Apache                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:38Z`                               |
| Updated @ | `2026-12-06T03:18:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/619) |

-----

# Apache

Apache HTTP Server（httpd）是历史最久的 Web 服务器：**模块化、`.htaccess` 目录级配置、MPM
多处理模型**，与 PHP（mod\_php）配合广泛。现代场景常与 Nginx 对比或配合使用，见 [Nginx
反向代理](0584_Tools_Networks_Nginx.md)。

## 安装与管理

``` bash
sudo apt install apache2            # RHEL 系为 httpd
sudo systemctl enable --now apache2
apache2ctl configtest ; sudo systemctl reload apache2
sudo a2enmod rewrite ssl proxy proxy_http headers      # 启用模块
sudo a2ensite example.conf ; sudo a2dissite 000-default.conf
sudo a2enconf security
apache2ctl -S                       # 虚拟主机概览
apache2ctl -M                       # 已加载模块
```

目录：`/etc/apache2/{apache2.conf,sites-available/,sites-enabled/,mods-enabled/}`，日志
`/var/log/apache2/`。

## 虚拟主机

``` apache
<VirtualHost *:443>
    ServerName example.com
    DocumentRoot /var/www/example
    SSLEngine on
    SSLCertificateFile    /etc/letsencrypt/live/example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/example.com/privkey.pem

    <Directory /var/www/example>
        Options -Indexes +FollowSymLinks
        AllowOverride All              # 允许 .htaccess
        Require all granted
    </Directory>

    ProxyPass        /api/ http://127.0.0.1:8000/
    ProxyPassReverse /api/ http://127.0.0.1:8000/
    ErrorLog  ${APACHE_LOG_DIR}/example-error.log
    CustomLog ${APACHE_LOG_DIR}/example-access.log combined
</VirtualHost>
```

## MPM 处理模型

| MPM       | 模型                     | 特点                 |
| --------- | ---------------------- | ------------------ |
| `prefork` | 多进程，每连接一进程             | 兼容 mod\_php，内存占用大  |
| `worker`  | 多进程 × 多线程              | 省内存                |
| `event`   | 线程 + 事件循环处理 keep-alive | **默认推荐**，需 PHP-FPM |

``` mermaid
flowchart LR
    A["请求"] --> B["Apache event MPM"]
    B --> C["静态文件直接返回"]
    B --> D["mod_proxy_fcgi 转发给 PHP-FPM"]
    B --> E["mod_proxy 反向代理 后端应用"]
```

图中：现代部署让 Apache 只做 HTTP 与 TLS，动态内容交给 PHP-FPM 或后端服务，进程模型用 event，兼顾性能与兼容性。

## 常用能力

| 功能     | 模块/指令                                                  |
| ------ | ------------------------------------------------------ |
| URL 重写 | `mod_rewrite`，`RewriteRule`                            |
| 认证     | `AuthType Basic`、`htpasswd`、`mod_auth_openidc`         |
| 压缩缓存   | `mod_deflate`、`mod_expires`、`mod_cache`                |
| 安全头    | `mod_headers`，`Header always set X-Frame-Options DENY` |
| WAF    | `mod_security2`                                        |
| 状态页    | `mod_status`，`/server-status`                          |

## 与 Nginx 对比

| 项目          | Apache       | Nginx      |
| ----------- | ------------ | ---------- |
| 并发模型        | 进程/线程/事件     | 事件驱动       |
| `.htaccess` | 支持（方便但有性能代价） | 不支持        |
| 静态与高并发      | 好            | 更好         |
| 动态模块        | 运行时加载        | 编译期/动态模块   |
| 常见配合        | PHP、传统 LAMP  | 反向代理、静态、LB |

## 排错

``` bash
sudo tail -f /var/log/apache2/error.log
sudo ss -ltnp | grep -E ':80|:443'
curl -I http://localhost
```

  - 403：目录权限与 `Require`；SELinux 上下文（`restorecon`）。
  - `AH00558 Could not reliably determine the server's fully qualified
    domain name`：设置 `ServerName`。

## Reference

  - [Apache HTTP Server 文档](https://httpd.apache.org/docs/2.4/)
