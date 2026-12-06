-----

| Title     | Linux Cloud Nginx LB                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:24Z`                               |
| Updated @ | `2026-12-06T04:56:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/904) |

-----

# Nginx 负载均衡

在 [Nginx 反向代理](0584_Tools_Networks_Nginx.md) 基础上，用 **`upstream`
块**把请求分发到多个后端，并提供**健康检查（被动）、会话保持、长连接复用、限流、缓存**。四层转发用
**`stream` 模块**。

## upstream 配置

``` nginx
upstream app {
    least_conn;                                   # 算法：默认轮询；least_conn / ip_hash / hash $request_uri consistent / random two least_conn
    server 10.0.1.11:8080 weight=3 max_fails=3 fail_timeout=10s;   # 被动健康检查：10s 内失败 3 次则摘除 10s
    server 10.0.1.12:8080 weight=1;
    server 10.0.1.13:8080 backup;                 # 备用：其他都挂了才用
    server 10.0.1.14:8080 down;                   # 手动下线
    keepalive 64;                                 # 到上游的长连接池，减少握手
}
server {
    listen 443 ssl http2;
    location / {
        proxy_pass http://app;
        proxy_http_version 1.1;
        proxy_set_header Connection "";            # 与 keepalive 配合
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_next_upstream error timeout http_502 http_503 http_504;     # 失败重试到下一个后端
        proxy_next_upstream_tries 2;
        proxy_connect_timeout 3s; proxy_read_timeout 30s;
    }
}
```

## 调度算法

| 指令                                      | 说明                                                           |
| --------------------------------------- | ------------------------------------------------------------ |
| （默认）round-robin                         | 加权轮询                                                         |
| `least_conn`                            | 最少连接，长连接/请求时长不均时好                                            |
| `ip_hash`                               | 按客户端 IP 哈希（简单会话保持；NAT 后失衡）                                   |
| `hash $key [consistent]`                | 按任意键哈希（`$cookie_uid`、`$request_uri` 缓存友好），`consistent` 一致性哈希 |
| `random [two [least_conn\|least_time]]` | 随机 / 二选一最优（"power of two choices"）                           |
| `least_time`（Plus）                      | 最短响应时间                                                       |

## 健康检查

| 类型                               | 开源版                                             | Nginx Plus |
| -------------------------------- | ----------------------------------------------- | ---------- |
| **被动**（`max_fails/fail_timeout`） | ✓                                               | ✓          |
| **主动**（`health_check` 周期探测）      | ✗（需第三方 `nginx_upstream_check_module` / Tengine） | ✓          |

被动检查只有**真实请求失败**才发现，会让部分用户碰到错误（`proxy_next_upstream` 重试缓解）。需要主动检查时可：改用
[HAProxy](0585_Tools_Networks_HAProxy.md)、OpenResty、或 Kubernetes
Ingress。

## 会话保持

| 方式                                                            | 说明                |
| ------------------------------------------------------------- | ----------------- |
| `ip_hash`                                                     | 无状态、简单            |
| `hash $cookie_JSESSIONID consistent`                          | 基于应用会话 Cookie     |
| `sticky cookie`（Plus/第三方 `nginx-sticky-module`）               | 由 Nginx 插入 Cookie |
| **推荐：应用无状态化**，会话放 Redis，见 [Redis](0622_Linux_Deploy_Redis.md) | 最可靠，便于弹性扩缩        |

## 四层（stream）

``` nginx
stream {
    upstream mysql { server 10.0.2.1:3306; server 10.0.2.2:3306 backup; }
    server { listen 3306; proxy_pass mysql; proxy_connect_timeout 3s; }
    upstream dns { server 10.0.3.1:53; } server { listen 53 udp reuseport; proxy_pass dns; }
}
```

用于 TCP/UDP（数据库、DNS、TLS 透传 `ssl_preread`）。

## 限流与保护

``` nginx
limit_req_zone $binary_remote_addr zone=req:10m rate=20r/s;
limit_conn_zone $binary_remote_addr zone=conn:10m;
location /api/ { limit_req zone=req burst=40 nodelay; limit_conn conn 20; proxy_pass http://app; }
proxy_cache_path /var/cache/nginx keys_zone=cache:100m max_size=5g inactive=10m;
```

## 高可用与扩展

``` mermaid
flowchart LR
    C["客户端"] --> V["VIP keepalived 或 云 LB"]
    V --> N1["Nginx 1"]
    V --> N2["Nginx 2"]
    N1 --> U["upstream 后端池"]
    N2 --> U
```

图中：Nginx 本身要做双机，见 [keepalived](0901_Linux_Cloud_keepalived.md)、[HAProxy
高可用](0903_Linux_Cloud_HAProxyHA.md)（思路相同）。

## 调优

| 项                                                                                                                      | 建议                                                                                 |
| ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `worker_processes auto; worker_rlimit_nofile 100000; events { worker_connections 20000; use epoll; multi_accept on; }` | 并发，见 [epoll](0401_Linux_Kernel_Network_epoll.md)、[ulimit](0041_Tools_OS_ulimit.md) |
| `keepalive` 到上游 + `proxy_http_version 1.1`                                                                             | 避免每请求新建连接与 TIME\_WAIT，见 [TCP 状态机](0751_Linux_Kernel_TCPState.md)                   |
| 内核                                                                                                                     | `somaxconn`、端口范围、`tcp_tw_reuse`，见 [TCP 调优与 BBR](0662_Linux_Perf_TCPBBR.md)         |
| 日志                                                                                                                     | `$upstream_addr $upstream_response_time` 记录，定位慢后端                                  |
| 动态上游                                                                                                                   | 域名变更用 `resolver` + 变量，或 Consul-template / Ingress                                  |

## 排错

| 现象                  | 原因                                                                             |
| ------------------- | ------------------------------------------------------------------------------ |
| 502 Bad Gateway     | 后端挂、端口错、SELinux，`error.log` 的 `connect() failed`/`upstream prematurely closed` |
| 504                 | 后端慢，`proxy_read_timeout`                                                       |
| 负载不均                | 长连接+轮询、`ip_hash` 经 NAT、权重                                                      |
| 某后端 `max_fails` 后全挂 | 都被摘除时 Nginx 重新尝试所有，需 `backup`、`proxy_next_upstream`                            |
| 客户端 IP 丢失           | `X-Forwarded-For`/`real_ip_module`（`set_real_ip_from`）、PROXY protocol          |

压测用 [wrk 与 HTTP 压测](0670_Linux_Perf_wrk.md)。

## Reference

  - [ngx\_http\_upstream\_module](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
