-----

| Title     | Tools Networks Proxy Transport gRPC                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-26T10:16:29Z`                               |
| Updated @ | `2026-12-01T08:03:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/157) |

-----

# gRPC

gRPC 是 Google 开源的 RPC 框架，它使用 **HTTP/2** 作为传输，调用双方之间有**双向流**。V2Ray/Xray 的
gRPC 传输（v4.36.0+）借用了 gRPC 的"流式调用"形式来承载代理数据：外观上是一个 gRPC
服务的调用，**自带多路复用**，并且因为本质是 HTTP/2，可以被
Nginx、Caddy 转发，也能经过支持 gRPC 的 CDN。实现参考了 Qv2ray/gun 项目。整体介绍见 Transport
总览。

## 工作方式

下图展示 gRPC 传输把代理数据装进 gRPC 流的结构：

``` mermaid
flowchart LR
    A["代理协议数据<br/>(VMess / VLESS ...)"] --> G["gRPC 流式调用<br/>路径 /serviceName/Tun"]
    G --> H["HTTP/2 + TLS (ALPN h2)"]
    H --> N["Nginx / Caddy / CDN (可选)"]
    N --> S["服务端 gRPC 入站"]
```

图中：

  - 代理数据被放进一个 **gRPC 双向流**，调用路径由 `serviceName` 决定，形如
    `/${serviceName}/Tun`；
  - gRPC 本身用 HTTP/2 传输，通常加 TLS；
  - 中间的 Nginx、Caddy 或 CDN 可以按这个路径转发（Nginx 用 `grpc_pass`）；
  - 关键结论：它与 HTTP/2 传输同源，但**多路复用是内置的**，并且更容易被 CDN 接受，因为 gRPC 是通用的服务调用方式。

## 配置

``` json
{
  "streamSettings": {
    "network": "grpc",
    "security": "tls",
    "grpcSettings": { "serviceName": "GunService" }
  }
}
```

字段含义：

| 字段            | 含义                                                  |
| ------------- | --------------------------------------------------- |
| `serviceName` | gRPC 服务的名称，作用类似 `path`，用来防止被探测是否部署了该传输；建议使用复杂的随机字符串 |

表中第一列是字段，第二列是含义。根据 gRPC 官方规范，该字段不建议使用英文字母、数字、下划线和点号之外的字符。如果用 Nginx、Caddy
等做分流，分流路径应为 `/${serviceName}/Tun`。

Nginx 分流示例思路：

``` nginx
location /GunService/Tun {
    grpc_pass grpc://127.0.0.1:10000;
}
```

其中 `grpc_pass` 把该路径的 gRPC 流量转发给本机的 V2Ray gRPC 入站（`grpc://` 表示明文 gRPC，TLS
已在 Nginx 终结）。

## 优缺点

| 优点                              | 缺点                                   |
| ------------------------------- | ------------------------------------ |
| 内置多路复用，连接复用度高                   | 比 WebSocket 复杂，部分 CDN/网关的 gRPC 支持有限制 |
| 基于 HTTP/2，可被 Nginx/Caddy/CDN 转发 | 仍是 TCP，丢包时有队头阻塞                      |
| `serviceName` 路径可抗简单探测          | 需要 TLS 和 HTTP/2 支持，部署要求高             |
| 外观是标准的 gRPC 调用                  | 长时间的双向流可能被中间设备按空闲时间中断                |

表中左边是优点，右边是缺点。

## Nginx 完整示例

``` nginx
server {
    listen 443 ssl http2;
    server_name example.com;
    ssl_certificate     /etc/ssl/example.com.crt;
    ssl_certificate_key /etc/ssl/example.com.key;

    location /GunService/Tun {                      # 路径 = /${serviceName}/Tun
        client_max_body_size 0;                     # 流式上传不限制大小
        client_body_timeout 1h;
        grpc_read_timeout 1h;                       # 长连接，避免被 Nginx 的默认超时（60s）掐断
        grpc_send_timeout 1h;
        grpc_pass grpc://127.0.0.1:10000;           # 后端 gRPC 入站（明文，TLS 在 Nginx 终结）
    }
}
```

要点：gRPC 流是**长时间不结束的双向流**，Nginx 的默认读写超时会把它当作"没数据"关掉，所以要调大
`grpc_read_timeout` / `grpc_send_timeout`；`location` 要和 `serviceName`
对应。

## 常用调优字段（Xray 的 `grpcSettings`，是否支持取决于内核版本）

| 字段                      | 含义                                     |
| ----------------------- | -------------------------------------- |
| `multiMode`             | 多路模式：一个 gRPC 流里承载多个数据块，性能更好；服务端和客户端需一致 |
| `idle_timeout`          | 连接空闲多少秒后发送保活探测                         |
| `health_check_timeout`  | 保活探测的超时时间                              |
| `permit_without_stream` | 没有活跃流时是否也发送保活探测                        |
| `initial_windows_size`  | HTTP/2 初始流控窗口大小，增大可提高高延迟链路的吞吐          |

表中第一列是字段，第二列是含义。保活相关的字段用于**对抗中间设备断开空闲连接**，具体取值请按对应内核版本的文档配置。

## 经过 CDN

  - CDN 必须**支持并开启 gRPC**（如 Cloudflare 需要在网络设置里打开 gRPC）；
  - 域名要走 CDN 的 HTTPS 回源，回源端口和证书要匹配；
  - 部分 CDN 会对长连接限速或限制单连接时长，表现为"用一段时间后变慢或断线"。

## 排查

``` bash
curl -v --http2 https://example.com/GunService/Tun        # 能协商到 h2，返回 gRPC 相关响应头
journalctl -u v2ray -f                                     # 服务端日志：是否有连接建立
sudo tcpdump -i eth0 port 443 -c 20                        # 抓包确认客户端有没有连上来
```

| 现象          | 常见原因                                 |
| ----------- | ------------------------------------ |
| 连接被拒绝 / 404 | `serviceName` 与 Nginx `location` 不一致 |
| 连一会儿就断      | Nginx 或 CDN 的超时过短，没有保活               |
| 很慢          | 没开 `multiMode`，或链路延迟高而窗口太小           |
| CDN 下不通     | CDN 未开启 gRPC 支持                      |

表中第一列是现象，第二列是常见原因。

## 和其他传输的对比

| 传输                                                          | 多路复用     | 是否可经 CDN      | 特点                   |
| ----------------------------------------------------------- | -------- | ------------- | -------------------- |
| [WebSocket](/0155_Tools_Networks_Proxy_Transport_WebSocket) | 无（靠 Mux） | 广泛支持          | 部署最简单，兼容性最好          |
| [HTTP/2](/0156_Tools_Networks_Proxy_Transport_HTTP2)        | 有        | 部分支持          | 需要 TLS，逐渐被 gRPC 取代   |
| gRPC                                                        | 有（内置）    | 需 CDN 支持 gRPC | 路径可防探测，外观是标准 gRPC 调用 |
| [QUIC](/0159_Tools_Networks_Proxy_Transport_QUIC)           | 有        | 一般不经 CDN      | 基于 UDP，抗丢包           |

表中四列：传输、是否多路复用、是否可经 CDN、特点。

## Reference

  - [gRPC over HTTP/2
    协议](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)
  - [gRPC - V2Fly
    配置文档](https://github.com/v2fly/v2fly-github-io/blob/master/docs/config/transport/grpc.md)
  - [Qv2ray/gun](https://github.com/Qv2ray/gun)
