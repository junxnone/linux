-----

| Title     | Tools Networks Proxy Protocol MTProto                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-26T10:13:38Z`                               |
| Updated @ | `2026-12-01T08:03:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/148) |

-----

# MTProto

MTProto 是 **Telegram 自己设计的通信协议**，Telegram 客户端和服务器之间用它传输消息；围绕它还有一个
**MTProxy（MTProto 代理）**，让客户端经由代理连接 Telegram 服务器。V2Ray 早期版本（v4
系列）里提供了一个名为 `mtproto` 的协议，用来实现这种代理，因此它出现在 V2Ray
的协议清单里。**需要注意：当前 V2Fly 和 Xray 的最新配置文档的协议列表里已经没有
`mtproto`，说明它在新版本里已被移除或不再维护**，使用前请先确认所用版本是否仍然支持。总览见
[Proxy](0080_Tools_Networks_Proxy)。

## 它是什么

  - **MTProto（协议）**：Telegram 的加密协议，包括应用层的消息格式和传输层的封装，具体细节见官方文档。
  - **MTProxy（代理）**：一个只为 Telegram 服务的代理，客户端（Telegram App）里可以直接填写代理地址、端口和
    **secret（密钥）** 使用，不需要额外的代理软件。
  - **V2Ray 的 mtproto 协议**：V2Ray v4 的入站/出站实现，需要配合路由规则，把来自 Telegram 的流量转到
    `mtproto` 出站再送到 Telegram 服务器。

## 工作方式

下图展示 MTProxy 的基本链路：

``` mermaid
flowchart LR
    A["Telegram 客户端<br/>填入代理地址 + secret"] -->|"混淆后的 MTProto 流"| P["MTProxy / V2Ray mtproto 入站"]
    P -->|"MTProto"| T["Telegram 服务器"]
```

图中：

  - 客户端把代理地址、端口和 secret 填入 Telegram 的代理设置；
  - 客户端与代理之间的流量是**混淆过的 MTProto 流**：传输层把数据用 AES-CTR 加密，密钥由握手载荷和 secret
    派生，使流量看起来像随机字节；
  - 代理再把流量转交给 Telegram 的服务器；
  - 关键结论：这个代理只服务 Telegram 一个应用，secret 相当于访问代理的密码。

secret 的常见形态（MTProxy 的约定，具体以官方实现为准）：

| secret 形式    | 含义                            |
| ------------ | ----------------------------- |
| 16 字节的十六进制   | 基本的混淆传输                       |
| `dd` 前缀      | 安全模式，带随机填充，更抗长度分析             |
| `ee` 前缀 + 域名 | "伪 TLS"模式，让握手看起来像连接到指定域名的 TLS |

表中第一列是 secret 的格式，第二列是含义。这些是 MTProxy 的实现约定，不是 V2Ray 协议文档的一部分。

## V2Ray 里的用法（旧版本）

旧版 V2Ray 的做法是：增加一个 `mtproto` 入站，给 Telegram 客户端使用；再增加一个 `mtproto`
出站，并用路由规则把该入站的流量转到该出站。入站里用 `users` 列表配置每个用户的
secret。因为新版本的文档里已经没有这个协议，**本文不提供可直接使用的新版配置**，如果确实需要 Telegram
代理，建议使用官方 MTProxy 实现，或者让 Telegram 使用 SOCKS5 代理（Telegram 客户端原生支持
SOCKS5）并通过 V2Ray/Xray 的其他协议转发。

## 优缺点

| 优点                      | 缺点                                     |
| ----------------------- | -------------------------------------- |
| Telegram 客户端原生支持，用户设置简单 | 只服务 Telegram，不能代理其他应用                  |
| secret 机制简单，无需额外账号体系    | V2Ray 新版本已不再支持，官方实现也要自行部署              |
| 传输层有混淆，伪 TLS 模式可以伪装握手   | 协议是 Telegram 私有的，文档和实现的演进由 Telegram 主导 |

表中左边是优点，右边是缺点。

## MTProxy 的部署方式

MTProxy 是 Telegram 官方开源的代理服务（C 实现），让客户端通过代理连接 Telegram。典型部署流程：

``` bash
# 获取 Telegram 的代理配置（服务器列表与密钥）
curl -s https://core.telegram.org/getProxySecret -o proxy-secret
curl -s https://core.telegram.org/getProxyConfig -o proxy-multi.conf
# 生成 16 字节（32 位十六进制）的用户密钥
head -c 16 /dev/urandom | xxd -ps
# 运行（-H 对外端口，-S 用户密钥，--aes-pwd 指定上面下载的 secret 文件）
./mtproto-proxy -u nobody -p 8888 -H 443 -S <secret> --aes-pwd proxy-secret proxy-multi.conf -M 1
```

客户端使用链接添加：`tg://proxy?server=<IP>&port=443&secret=<secret>`。官方还会提供推广频道的
`-P` 参数，具体参数以官方仓库说明为准。

## 密钥（secret）的三种形式

| 形式                     | 说明                                          |
| ---------------------- | ------------------------------------------- |
| 普通密钥（32 位十六进制）         | 经典 MTProto 混淆，流量特征较明显，较易被识别                 |
| `dd` 前缀 + 密钥           | **安全模式**（随机填充）：在包长度上加随机填充，抵抗基于包长的识别         |
| `ee` 前缀 + 密钥 + 域名的十六进制 | **FakeTLS**：伪装成对该域名的 TLS 握手，外观更像普通 HTTPS 流量 |

表中第一列是形式，第二列是说明。链接里的 `secret=` 要带上对应前缀；客户端也需要支持这种模式。

## 与通用代理的区别

  - MTProxy **只服务于 Telegram 客户端**，不能当作通用的 SOCKS/HTTP 代理；
  - 通用代理（VMess、VLESS、Trojan 等）+ 路由可以处理所有应用的流量，Telegram 只是其中之一；
  - 在 V2Ray / Xray 里，MTProto 协议是历史功能，**新版本中已被弱化或移除**，需要 Telegram
    代理时多使用独立的 MTProxy 或用通用代理承载 Telegram 流量；
  - 安全上，MTProto 的加密设计属于 Telegram 自己的体系，是否合适取决于你的使用场景，不要把它和通用的 TLS
    安全模型混为一谈。

## 排查

``` bash
sudo ss -tlnp | grep 443                    # 代理是否在监听
curl -s https://core.telegram.org/getProxyConfig | head      # 能不能拉到配置
```

  - **客户端显示连接中但不通**：检查服务器防火墙是否放行该端口、密钥格式（有没有加 `dd`/`ee`
    前缀）、服务器时间是否准确（MTProxy 对时间敏感，建议开启 NTP）；
  - **刚部署就被封**：普通密钥特征明显，换成 `ee` FakeTLS 并选择常见的真实域名；
  - 配置文件要定期更新（官方建议每天拉取一次 `getProxyConfig`）。

通用代理协议的对比见 [协议总览](/0182_Tools_Networks_Proxy_Protocol)。

## Reference

  - [MTProxy - Telegram
    官方实现](https://github.com/TelegramMessenger/MTProxy)
  - [MTProto 协议 - Telegram 官方文档](https://core.telegram.org/mtproto)
  - [V2Fly 配置文档 -
    协议列表](https://github.com/v2fly/v2fly-github-io/tree/master/docs/en_US/config/protocols)
