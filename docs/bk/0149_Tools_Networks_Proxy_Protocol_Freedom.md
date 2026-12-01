-----

| Title     | Tools Networks Proxy Protocol Freedom                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-26T10:13:40Z`                               |
| Updated @ | `2026-12-01T08:03:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/149) |

-----

# Freedom

Freedom 是 V2Ray/Xray
里最基础的**出站协议**：它不经过任何代理，**直接把数据发往目标**，也就是"直连"。在分流场景里，它扮演"国内流量直连"的出口；在服务端，它是代理请求最终到达目标网站的出口。严格来说它不是一个网络协议，而是一个内置的出站处理器。总览见
[Proxy](0080_Tools_Networks_Proxy)，所在位置见
[V2Ray](0066_Tools_Networks_Proxy_V2Ray)。

## 工作方式

下图展示 Freedom 在"服务端"和"客户端分流"两种位置的作用：

``` mermaid
flowchart LR
    subgraph server["服务端"]
        I1["inbound: vmess / vless"] --> F1["outbound: freedom"] --> T1["目标网站"]
    end
    subgraph client["客户端分流"]
        I2["inbound: socks / http"] --> R{"routing"}
        R -->|"命中直连规则"| F2["outbound: freedom (tag: direct)"] --> T2["目标站点"]
        R -->|"其他"| V["outbound: vmess/vless"]
    end
```

图中：

  - **服务端**：入站收到客户端的 VMess/VLESS 请求，解出目标地址后，用 Freedom
    出站直接去访问目标，这里的"直连"是**服务端自己的网络**。
  - **客户端分流**：路由把命中的流量（如国内域名、私有地址）交给带 `direct` 标签的 Freedom
    出站，不走代理；没命中的走代理出站。
  - 关键结论：Freedom 就是"不绕路"的出口，是否使用它由路由规则决定。

## 配置

``` json
{
  "protocol": "freedom",
  "tag": "direct",
  "settings": {
    "domainStrategy": "AsIs",
    "redirect": "127.0.0.1:3366"
  }
}
```

字段含义：

| 字段               | 含义                                                                                      |
| ---------------- | --------------------------------------------------------------------------------------- |
| `domainStrategy` | 目标是域名时的处理方式：`AsIs` 直接用域名发起连接（默认）；`UseIP`、`UseIPv4`、`UseIPv6` 先用 V2Ray 内置 DNS 解析成 IP 再连接 |
| `redirect`       | 强制把所有数据发往指定地址（忽略入站给出的目标）；格式 `地址:端口`，地址省略（如 `:443`）则不改原目标地址，端口为 `0` 则不改原端口               |
| `userLevel`      | 用户等级，对应策略里的 `level`                                                                     |

表中第一列是字段，第二列是含义。`domainStrategy` 为 `UseIPv4`/`UseIPv6` 时只用对应版本的 IP，与
`sendThrough` 指定的本地地址不匹配时连接会失败。`UseIP` 系列依赖内置 DNS，参见 DNS 配置。

## 使用建议

  - 第一个 `outbound` 是默认出口，**服务端通常只需要一个 `freedom`**。
  - 客户端里给 Freedom 起个 `tag`（如 `direct`），再在路由规则里引用它。
  - 通常把 Freedom 放在出站列表**靠后**的位置，把代理出站放在第一个，让"未命中规则的流量默认走代理"。
  - `redirect` 常用来做端口转发，但更常用的是 `dokodemo-door`（见 DokodemoDoor 文章）。

## 优缺点

| 优点                            | 缺点                                     |
| ----------------------------- | -------------------------------------- |
| 最简单，零开销，不加密不转发                | 流量不受保护，目标能看到你的真实出口 IP                  |
| 内置的"直连"出口，与路由配合做分流            | 不是网络协议，无法单独使用，必须有入站和路由配合               |
| `domainStrategy` 可控制 DNS 解析行为 | 配置了 `UseIP` 时依赖 DNS 配置，错误的 DNS 会导致连接失败 |

表中左边是优点，右边是缺点。

## domainStrategy：怎么解析域名

Freedom 直连时，如果目标是域名，需要先解析成 IP；`settings.domainStrategy` 决定解析的方式：

| 取值         | 含义                                  |
| ---------- | ----------------------------------- |
| `AsIs`（默认） | 不在 V2Ray 里解析，直接让系统（`connect`）去解析    |
| `UseIP`    | 由 V2Ray 的内置 DNS 解析，IPv4 / IPv6 都可使用 |
| `UseIPv4`  | 由内置 DNS 解析，只用 IPv4                  |
| `UseIPv6`  | 由内置 DNS 解析，只用 IPv6                  |

表中第一列是取值，第二列是含义。**服务器没有 IPv6 出口时**，默认的 `AsIs` 可能解析到 AAAA 记录然后连不通；这时设置
`UseIPv4` 能避免"部分网站打不开"的问题。DNS 的配置见 [V2Ray
DNS](/0165_Tools_Networks_Proxy_V2Ray_DNS)。

## 其他常用字段

| 字段                          | 含义                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------- |
| `redirect`                  | 把所有出站数据重定向到固定的地址（`ip:port`），像一个端口转发                                                   |
| `userLevel`                 | 用户等级，对应 `policy` 里的超时与缓冲设置                                                            |
| `sendThrough`（出站项）          | 指定出站使用哪个本机 IP，多网卡 / 多 IP 的机器可以指定出口                                                    |
| `fragment`（Xray）            | 把握手包分片发送，用于对抗基于特征的干扰                                                                  |
| `sockopt`（`streamSettings`） | 底层 socket 选项（`mark`、`interface` 等），详见 [TCP](/0154_Tools_Networks_Proxy_Transport_TCP) |

表中第一列是字段，第二列是含义。`fragment` 等字段是 Xray 的扩展，V2Ray 版本不一定支持。

## 示例：多出口分流

``` json
{
  "outbounds": [
    { "tag": "direct", "protocol": "freedom", "settings": { "domainStrategy": "UseIPv4" } },
    { "tag": "out-eth1", "protocol": "freedom", "sendThrough": "192.168.10.2" },
    { "tag": "block", "protocol": "blackhole" }
  ]
}
```

`direct` 用 IPv4 直连，`out-eth1` 从指定的本机地址出去（比如走另一条线路），再用路由规则按域名或 IP
选择使用哪个出口，见 [V2Ray
路由](/0164_Tools_Networks_Proxy_V2Ray_Routing)。

## 排查

  - **直连不通**：先在服务器上直接 `curl` 目标，确认问题不在服务器网络；
  - **部分 IPv6 站点慢 / 不通**：设置 `domainStrategy: UseIPv4`；
  - **回环问题**：Freedom 出站的流量如果又被透明代理规则拦截，会形成回环，要给出站流量打 `mark` 并在规则里放行，见
    [透明代理](/0170_Tools_Networks_Proxy_V2Ray_Transparent)；
  - 日志里确认请求最终命中的出站 tag 是不是 `direct`。

## Reference

  - [Freedom - V2Fly
    配置文档](https://github.com/v2fly/v2fly-github-io/blob/master/docs/en_US/config/protocols/freedom.md)
  - [Routing - V2Fly
    配置文档](https://github.com/v2fly/v2fly-github-io/blob/master/docs/en_US/config/routing.md)
