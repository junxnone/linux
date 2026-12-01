-----

| Title     | Tools Networks Proxy Protocol Blackhole              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-26T10:13:42Z`                               |
| Updated @ | `2026-12-01T08:03:40Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/150) |

-----

# Blackhole

Blackhole（黑洞）是 V2Ray/Xray
的**出站协议**，作用是**阻止所有数据出站**：收到要转发的数据后直接丢弃并关闭连接。它和路由配合，用来"禁止访问某些站点"，最典型的用途是**屏蔽广告和跟踪域名**。和
Freedom 一样，它是内置的出站处理器，不是网络协议。总览见 [Proxy](0080_Tools_Networks_Proxy)。

## 工作方式

下图展示 Blackhole 如何配合路由屏蔽广告域名：

``` mermaid
flowchart LR
    I["inbound: socks / http"] --> R{"routing"}
    R -->|"广告域名 (tag: adblock)"| B["outbound: blackhole<br/>丢弃并关闭连接"]
    R -->|"国内域名 / 私有 IP"| F["outbound: freedom (direct)"]
    R -->|"其他"| V["outbound: vmess / vless"]
```

图中：

  - 路由根据规则把请求分流到三类出口；命中广告域名规则的连接被送进 Blackhole，数据被丢弃，连接关闭，应用会立刻得到连接失败的结果；
  - 因此浏览器加载页面时，这些广告资源会"秒失败"，不会拖慢页面，也不会真正访问广告服务器；
  - 关键结论：Blackhole 只负责"丢"，要不要丢由路由规则决定。

## 配置

``` json
{
  "protocol": "blackhole",
  "tag": "adblock",
  "settings": {
    "response": { "type": "none" }
  }
}
```

配置项含义：

| `response.type` | 行为                        |
| --------------- | ------------------------- |
| `none`（默认）      | 直接关闭连接，不返回任何数据            |
| `http`          | 先回一个简单的 HTTP 403 响应，再关闭连接 |

表中第一列是取值，第二列是行为。不配置 `response` 时与 `none` 相同。用 `http`
对浏览器更友好，会立刻显示错误而不是等待超时。

配合的路由规则示例：

``` json
{
  "type": "field",
  "domain": ["geosite:category-ads-all"],
  "outboundTag": "adblock"
}
```

其中 `outboundTag` 与上面出站的 `tag` 对应。`geosite:category-ads-all`
是预定义的广告域名列表（来自 geosite
数据文件，列表名以所用的数据文件为准）。路由规则**按顺序匹配**，所以屏蔽规则要放在直连、代理规则前面，否则会被先匹配的规则放行。

## 优缺点

| 优点                          | 缺点                                                                                |
| --------------------------- | --------------------------------------------------------------------------------- |
| 零成本屏蔽，不需要额外软件               | 只能按域名/IP/端口等维度屏蔽，无法按页面内容过滤（对比 [Privoxy](0139_Tools_Networks_Proxy_Privoxy) 的内容过滤） |
| 与路由规则配合灵活                   | 对 HTTPS 只能按域名屏蔽，无法区分同一域名下的不同路径                                                    |
| `response: http` 能给出明确的失败反馈 | 屏蔽列表需要维护，误屏蔽会导致站点异常（如同域名的正常资源）                                                    |

表中左边是优点，右边是缺点。

## 典型用途与配置

Blackhole 需要和**路由**配合：路由规则把"要拦截的流量"指向 Blackhole 出站。

``` json
{
  "outbounds": [
    { "protocol": "freedom", "tag": "direct" },
    { "protocol": "blackhole", "tag": "block" }
  ],
  "routing": {
    "rules": [
      { "type": "field", "domain": ["geosite:category-ads-all"], "outboundTag": "block" },
      { "type": "field", "ip": ["geoip:private"], "outboundTag": "block" },
      { "type": "field", "protocol": ["bittorrent"], "outboundTag": "block" }
    ]
  }
}
```

三条规则分别是：屏蔽广告域名、禁止访问私有地址段（防止被利用访问内网）、禁止 BT 流量。要使用 `protocol` 匹配需要在入站开启
`sniffing`。

| 用途              | 做法                                      |
| --------------- | --------------------------------------- |
| 屏蔽广告和追踪域名       | `domain` 规则指向 block                     |
| 禁止访问内网 / 保留地址   | `ip: geoip:private` 指向 block（保护服务器所在内网） |
| 禁止 BT / 特定协议    | 入站 sniffing + `protocol: bittorrent`    |
| 禁用某个端口或目标       | `port` / `ip` 规则指向 block                |
| 让"不应该出现的流量"明确失败 | 作为兜底规则，避免被默认出站放行                        |

表中第一列是用途，第二列是做法。

## 响应方式

`settings.response.type` 决定被拦截的连接怎么收场：

  - `none`（默认）：**直接关闭连接**，客户端通常看到连接被重置或超时；
  - `http`：返回一个 HTTP 403 响应后关闭，浏览器能看到明确的"被拒绝"页面而不是转圈等待。

对网页访问，用 `http` 能让广告请求更快失败，页面加载更快；对其他协议，`none` 即可。

## 验证规则是否生效

``` bash
curl -x socks5://127.0.0.1:1080 https://ads.example.com -v   # 被拦截的域名：应立即失败或收到 403
journalctl -u v2ray -f                                         # 访问日志中该请求的出站 tag 应为 block
```

排错要点：

  - 规则**按顺序匹配**，靠前的规则先生效，把 block 规则放在放行规则之前；
  - 域名没匹配上时，检查是否需要 `sniffing` 才能拿到域名（出站前客户端只给了 IP）；
  - 看日志里每条请求的 **outboundTag**，确认走的是 block 而不是 direct。

路由规则的整体写法见 [V2Ray 路由](/0164_Tools_Networks_Proxy_V2Ray_Routing)，DNS 与嗅探见
[DNS 配置](/0165_Tools_Networks_Proxy_V2Ray_DNS) 与
[Sniffing](/0166_Tools_Networks_Proxy_V2Ray_Sniffing)。

## Reference

  - [Blackhole - V2Fly
    配置文档](https://github.com/v2fly/v2fly-github-io/blob/master/docs/en_US/config/protocols/blackhole.md)
  - [Routing - V2Fly
    配置文档](https://github.com/v2fly/v2fly-github-io/blob/master/docs/en_US/config/routing.md)
