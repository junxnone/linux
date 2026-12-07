-----

| Title     | Tools Networks HAProxy                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:48Z`                               |
| Updated @ | `2026-12-07T04:04:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/585) |

-----

# HAProxy

HAProxy 是高性能的 **TCP/HTTP
负载均衡器与反向代理**，以稳定、低延迟、丰富的健康检查与可观测性著称，常见于大流量入口、数据库代理（MySQL/Redis）、Kubernetes
Ingress 之外的传统架构。Web 反向代理基础见 [Nginx 反向代理](0584_Tools_Networks_Nginx.md)。

## 两种模式

| 模式          | 工作层 | 用途                    |
| ----------- | --- | --------------------- |
| `mode tcp`  | L4  | 数据库、SSH、任意 TCP，TLS 透传 |
| `mode http` | L7  | 按域名/路径/头路由，改写头，重定向    |

## 配置结构

``` mermaid
flowchart LR
    A["frontend 监听 端口 与 规则 ACL"] --> B["use_backend 选择"]
    B --> C["backend 服务器组 balance 算法 健康检查"]
    C --> D["server web1"]
    C --> E["server web2"]
```

图中：`frontend` 接收连接并用 ACL 判断，`backend` 定义后端服务器和调度算法，`defaults`
提供公共参数，`listen` 是 frontend+backend 的合并写法。

## 示例

``` text
# /etc/haproxy/haproxy.cfg
global
    log /dev/log local0
    maxconn 20000
    user haproxy
    group haproxy

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5s
    timeout client  30s
    timeout server  30s

frontend fe_web
    bind *:80
    bind *:443 ssl crt /etc/haproxy/certs/site.pem
    http-request redirect scheme https unless { ssl_fc }
    acl is_api path_beg /api
    use_backend be_api if is_api
    default_backend be_web

backend be_web
    balance roundrobin
    option httpchk GET /healthz
    http-check expect status 200
    server web1 10.0.0.11:8080 check inter 2s rise 2 fall 3
    server web2 10.0.0.12:8080 check inter 2s rise 2 fall 3 backup

backend be_api
    balance leastconn
    cookie SRV insert indirect nocache
    server api1 10.0.0.21:9000 check cookie a1
    server api2 10.0.0.22:9000 check cookie a2

listen mysql
    bind *:3306
    mode tcp
    balance leastconn
    option mysql-check user haproxy
    server db1 10.0.0.31:3306 check
    server db2 10.0.0.32:3306 check backup

listen stats
    bind *:8404
    stats enable
    stats uri /stats
    stats auth admin:StrongPass
```

``` bash
sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl reload haproxy
echo "show stat" | sudo socat stdio /run/haproxy/admin.sock
```

## 调度算法

| 算法              | 说明              |
| --------------- | --------------- |
| `roundrobin`    | 轮询，可加权          |
| `leastconn`     | 最少连接，长连接场景      |
| `source`        | 按源 IP 哈希（会话保持）  |
| `uri` / `hdr()` | 按 URI/头哈希（缓存友好） |
| `random`        | 随机              |

## 健康检查

主动检查 `check`（TCP 连接或 `httpchk`）、`inter` 间隔、`rise`/`fall`
连续成功/失败次数；失败的服务器自动摘除、恢复后自动加入；`backup`
仅在其他服务器全挂时使用。

## 高可用

HAProxy 本身是单点，需配合 **keepalived**（VRRP 虚拟 IP）做双机热备，见 [HAProxy
高可用](0903_Linux_Cloud_HAProxyHA.md)。

## 与 Nginx 的选择

| 需求                                 | 倾向      |
| ---------------------------------- | ------- |
| Web 站点 + 静态文件 + 缓存                 | Nginx   |
| 高级 L4/L7 负载均衡、健康检查、TCP 代理          | HAProxy |
| 动态配置 API、可观测性（stats、Prometheus 导出） | HAProxy |

## Reference

  - [HAProxy 文档](https://docs.haproxy.org/)
