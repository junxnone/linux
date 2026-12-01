-----

| Title     | Tools Networks DNS                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:41:01Z`                               |
| Updated @ | `2026-12-01T12:17:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/269) |

-----

# DNS 配置与 dig

DNS（Domain Name System）把域名（`example.com`）翻译成 IP 地址。"能 ping 通 IP
却打不开网站"十有八九是 DNS 问题。本文介绍 Linux 上 DNS 解析的流程、配置方法，以及用
`dig` 排查的技巧。

## 解析流程

``` mermaid
flowchart TD
    A["应用调用 getaddrinfo example.com"] --> B["NSS 顺序 /etc/nsswitch.conf 的 hosts 行"]
    B --> C["files：查 /etc/hosts"]
    C -->|未命中| D["dns：交给 systemd-resolved 或 resolv.conf 里的 nameserver"]
    D --> E["递归解析器 本地缓存 或 公司/运营商/公共 DNS"]
    E --> F["根服务器 → .com 服务器 → 权威服务器"]
    F --> G[返回 IP 并缓存 TTL]
```

图中：

  - 应用并不直接查 DNS，而是经过 C 库的 NSS 机制：先查 `/etc/hosts`（见 [hosts 与
    resolv.conf](0270_Tools_Networks_hosts.md)），再查 DNS。
  - 递归解析器负责向根、顶级域、权威服务器逐级查询并**缓存**结果，缓存时间由记录的 TTL 决定。
  - 关键结论：排查时要分清是"本机配置"、"递归解析器"还是"权威服务器"出了问题。

## 查看当前 DNS 配置

``` bash
resolvectl status                       # systemd-resolved 的完整视图（每个网卡的 DNS）
resolvectl query example.com            # 通过 resolved 解析，显示结果来源
cat /etc/resolv.conf                    # 传统配置文件
nmcli device show eth0 | grep DNS       # NetworkManager 的设置
```

在使用 systemd-resolved 的系统上，`/etc/resolv.conf` 常是指向 `127.0.0.53`
的存根（stub）文件：应用先问本机的 resolved，由它转发给上游。

## 配置 DNS 服务器

不要直接改 `/etc/resolv.conf`（会被覆盖），应在网络管理工具中配置，见 [NetworkManager 与
netplan](0268_Tools_Networks_NetworkManager.md)：

``` bash
nmcli connection modify "Wired connection 1" ipv4.dns "1.1.1.1 8.8.8.8" ipv4.ignore-auto-dns yes
nmcli connection up "Wired connection 1"
```

或 netplan 中的 `nameservers.addresses`；全局设置 `/etc/systemd/resolved.conf`：

``` ini
[Resolve]
DNS=1.1.1.1 8.8.8.8
FallbackDNS=9.9.9.9
Domains=example.com
DNSOverTLS=opportunistic
```

``` bash
sudo systemctl restart systemd-resolved
resolvectl flush-caches                 # 清除缓存
```

## dig：DNS 查询利器

``` bash
sudo apt install dnsutils               # 提供 dig、nslookup（RedHat 系：bind-utils）
dig example.com                         # 默认查询 A 记录
dig example.com AAAA                    # IPv6
dig example.com MX                      # 邮件交换
dig example.com TXT                     # 文本记录（SPF、验证等）
dig example.com NS                      # 权威服务器
dig +short example.com                  # 只输出结果
dig @8.8.8.8 example.com                # 指定 DNS 服务器
dig -x 93.184.216.34                    # 反向解析（PTR）
dig +trace example.com                  # 从根开始逐级追踪解析过程
dig +noall +answer example.com          # 只显示答案段
dig example.com ANY                     # 部分服务器已不支持
```

输出重点（默认格式）：

``` text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 12345
;; ANSWER SECTION:
example.com.   300   IN   A   93.184.216.34
;; Query time: 12 msec
;; SERVER: 127.0.0.53#53(127.0.0.53)
```

| 字段             | 含义                                                           |
| -------------- | ------------------------------------------------------------ |
| `status`       | `NOERROR` 成功；`NXDOMAIN` 域名不存在；`SERVFAIL` 服务器出错；`REFUSED` 被拒绝 |
| ANSWER SECTION | 答案记录：名称、TTL（秒）、类、类型、值                                        |
| `Query time`   | 查询耗时                                                         |
| `SERVER`       | 实际回答的服务器，可用来确认是否走了预期的 DNS                                    |
| `flags` 中 `aa` | 权威回答（Authoritative Answer）                                   |

## 常见记录类型

| 类型       | 含义                  |
| -------- | ------------------- |
| A / AAAA | 域名 → IPv4 / IPv6 地址 |
| CNAME    | 别名，指向另一个域名          |
| MX       | 邮件服务器及优先级           |
| NS       | 该域的权威 DNS 服务器       |
| TXT      | 文本，如 SPF、DKIM、域名验证  |
| PTR      | 反向解析，IP → 域名        |
| SOA      | 区域起始授权，包含序列号和刷新参数   |
| SRV      | 服务位置（主机 + 端口）       |

## 排查流程

``` mermaid
flowchart TD
    A[域名解析失败] --> B["dig +short example.com 本机默认 DNS"]
    B -->|有结果| Z[DNS 正常 检查应用或网络]
    B -->|无结果 或 超时| C["dig @8.8.8.8 example.com 换公共 DNS"]
    C -->|有结果| D[本机配置的 DNS 服务器有问题 检查 resolv.conf 与网络配置]
    C -->|也失败| E["dig +trace example.com"]
    E --> F[定位到哪一级失败 域名过期 NS 配置错误]
```

图中：

  - 用同一域名分别问"默认 DNS"和"公共 DNS"，可以立刻判断是本地 DNS 问题还是域名本身的问题。
  - `+trace` 能显示是根、顶级域还是权威服务器出了问题，适合域名刚迁移或修改记录后验证。
  - 若 `dig` 能解析而 `curl` 不能，检查 `/etc/hosts`、代理变量（`http_proxy`）和 NSS 配置。

<!-- end list -->

``` bash
getent hosts example.com                # 通过 NSS 解析，和应用行为一致（包含 /etc/hosts）
nslookup example.com                    # 旧工具，交互式也可用
host example.com                        # 简洁输出
dig +short example.com | head -1 && curl -sI https://example.com | head -1
```

## 缓存与 TTL

  - 记录自带 TTL，缓存到期前不会重新查询；修改 DNS 记录后全球生效需要等待旧 TTL 过期。
  - 清除本机缓存：`resolvectl flush-caches`；NetworkManager+dnsmasq
    则重启对应服务；浏览器也有自己的 DNS 缓存。
  - `dig` 默认不使用本机缓存，会直接询问指定的解析器。

## 本地 DNS 服务

| 软件               | 用途                   |
| ---------------- | -------------------- |
| systemd-resolved | 桌面/服务器默认的本地缓存与转发     |
| dnsmasq          | 轻量 DNS + DHCP，适合小型网络 |
| unbound          | 本地递归解析器，支持 DNSSEC    |
| BIND（named）      | 功能完备的权威/递归服务器        |
| CoreDNS          | 云原生（Kubernetes）常用    |

代理场景中的 DNS 处理（防污染、分流）见 [V2Ray
DNS](0165_Tools_Networks_Proxy_V2Ray_DNS.md)。

## 常见问题

1.  **`resolv.conf` 里只有 127.0.0.53**：正常，是 systemd-resolved 存根，真实上游用
    `resolvectl status` 查看。
2.  **修改 resolv.conf 又被覆盖**：由 NetworkManager/resolved/DHCP 管理，改配置源。
3.  **内网域名解析不到**：需要搜索域或私有 DNS，检查 `Domains=` 或 DHCP 下发的 search。
4.  **解析很慢（5 秒）**：第一个 nameserver 不可达，超时后才用第二个；调整顺序，或同时有 IPv6 AAAA 查询问题。
5.  **`SERVFAIL`**：上游或权威服务器故障，或 DNSSEC 验证失败。
6.  **域名解析到错误的 IP**：可能被劫持/污染，换用 DoT/DoH，或与权威服务器直接比对。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议（DNS 与名称解析）」章节，同系列的其他文章和规划见该 RoadMap。

## UDP、TCP 与 EDNS

DNS 默认走 **UDP 53**，但在这些情况下会改用 **TCP 53**：

  - 响应太大放不进一个 UDP 包（传统限制 512 字节，使用 EDNS0 后协商为 1232 左右的建议值，避免 IP
    分片）：服务器设置 **TC（Truncated）** 标志，客户端收到后改用 TCP 重试；
  - 区域传送（AXFR/IXFR）；
  - DNS over TLS（853 端口）。

<!-- end list -->

``` bash
dig +tcp example.com                 # 强制 TCP，测试 TCP 53 是否被防火墙拦截
dig +bufsize=1232 +dnssec example.com    # 指定 EDNS 缓冲区大小，观察是否截断
dig example.com +noedns              # 关闭 EDNS，排查中间设备破坏 EDNS 的问题
```

防火墙只放行 UDP 53 而拦截 TCP 53，会让"大响应"（如 DNSSEC、TXT 很多的域名）偶发失败，这是比较隐蔽的一类问题。

## 加密 DNS：DoT 与 DoH

传统 DNS 明文传输，容易被窃听和篡改。

| 方式                  | 端口      | 说明                                                       |
| ------------------- | ------- | -------------------------------------------------------- |
| DoT（DNS over TLS）   | 853     | 把 DNS 放进 TLS，系统层面支持好（`systemd-resolved` 的 `DNSOverTLS=`） |
| DoH（DNS over HTTPS） | 443     | 作为 HTTPS 请求发出，和普通网页流量混在一起，浏览器常内置                         |
| DoQ（DNS over QUIC）  | 853/UDP | 基于 QUIC，较新                                               |

表中三列：方式、端口、说明。

``` bash
dig +tls @1.1.1.1 example.com                    # 较新的 dig 支持 DoT
curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=example.com&type=A'   # DoH 查询
resolvectl status | grep -i "DNSOverTLS"
```

加密只保护"你到解析器"这一段，解析器仍然能看到你查询了什么；也要注意企业网络里的内网域名解析可能因绕过内部 DNS 而失效。

## DNSSEC：校验答案真伪

DNSSEC 给 DNS 记录加上数字签名，递归解析器可以校验答案是否被篡改（它保证**真实性和完整性**，不提供保密性）。

``` bash
dig +dnssec example.com A              # 响应里带 RRSIG 记录；flags 里有 ad 表示解析器验证通过
dig +cd example.com                    # +cd：关闭校验，对比 SERVFAIL 是不是由 DNSSEC 校验失败引起
delv example.com                       # BIND 自带的校验工具，输出 "fully validated"
```

`SERVFAIL` 但 `dig +cd` 能解析成功，基本可以断定是 **DNSSEC 校验失败**（签名过期、DS
记录配置错误等），而不是服务器宕机。

## systemd-resolved 的分域解析（split DNS）

公司内网 + 公网 DNS 并存时，可以让不同域走不同服务器：

``` bash
# 内网域名 corp.example 走公司 DNS，其余走公共 DNS
sudo resolvectl dns eth0 10.0.0.53
sudo resolvectl domain eth0 '~corp.example'         # 带 ~ 的是"路由域"：只用于匹配，不当作搜索后缀
sudo resolvectl dns wlan0 1.1.1.1
sudo resolvectl domain wlan0 '~.'                   # ~. 表示默认路由，其余域名都走这个接口的 DNS
resolvectl status                                   # 每个接口的 DNS 与 Domains 一目了然
resolvectl query git.corp.example                   # 看这次查询走了哪个接口和服务器
```

VPN 场景经常需要它：VPN 只接管内网域名，不影响普通上网的解析。

## 超时、重试与 resolv.conf 选项

``` text
# /etc/resolv.conf（或 resolved 的等价配置）
nameserver 10.0.0.53
nameserver 10.0.0.54
search corp.example
options timeout:1 attempts:2 rotate ndots:2
```

| 选项           | 含义                                                                               |
| ------------ | -------------------------------------------------------------------------------- |
| `timeout:n`  | 每次查询等待多少秒（默认 5）                                                                  |
| `attempts:n` | 每个服务器重试次数（默认 2）                                                                  |
| `rotate`     | 在多个 nameserver 之间轮询，分摊负载                                                         |
| `ndots:n`    | 名字里至少含 n 个点才当作绝对域名先查；否则先依次拼接 `search` 域（容器 / Kubernetes 默认 `ndots:5`，容易造成大量多余查询） |

表中两列：选项和含义。第一个 nameserver 不可达时，每次解析都会先等 `timeout` 才试下一个，所以"解析慢 5 秒"往往是因为
`timeout` 默认值加上第一个服务器不通。

## 缓存、否定缓存与 TTL

  - **肯定缓存**：记录按 TTL 缓存；
  - **否定缓存**：`NXDOMAIN`（域名不存在）也会被缓存，时长由 SOA 记录的最后一个字段（minimum / negative
    TTL）决定，所以"刚建好的新域名短时间解析不到"可能是之前的失败结果还在缓存里；
  - `dig example.com +noall +answer +ttlunits` 能看到剩余 TTL，多次查询同一解析器时 TTL
    递减说明命中缓存；
  - 修改记录前先把 TTL 调小（如 60 秒）并等待旧 TTL 过期，再改记录，可以缩短切换时间。

## 抓包看 DNS

``` bash
sudo tcpdump -ni any -tttt 'udp port 53'          # 查询和响应的时间间隔就是解析耗时
sudo tcpdump -ni any -vv 'udp port 53' | head     # -vv 能看到 flags、TTL、答案内容
```

输出里 `A?` 表示查询 A 记录，`3/0/1` 这样的数字依次是 answer / authority / additional
记录数，`NXDomain` 表示域名不存在，`ServFail`
表示服务器失败。重复发出多次相同查询而没有响应，说明上游不可达或被拦截，详见
[tcpdump](/0273_Tools_Networks_tcpdump)。

## 安全与隐私注意

  - **DNS 劫持 / 污染**：返回错误的 IP；对比不同解析器的结果、使用 DoT/DoH 或 DNSSEC；
  - **DNS 泄漏**：使用 VPN / 代理时 DNS 请求仍然发往本地解析器，暴露访问的域名；检查代理的 DNS 配置，见
    [V2Ray DNS](/0165_Tools_Networks_Proxy_V2Ray_DNS)；
  - **放大攻击**：开放的递归解析器可能被用作 DDoS 反射源，对外服务的 DNS 服务器要限制递归范围（只对内网开放）；
  - 查询日志含有用户访问习惯，保存和使用要符合隐私要求。

## 相关文章

  - [hosts 与 resolv.conf](0270_Tools_Networks_hosts.md)
  - [网络工具总览](0060_Tools_Networks.md)
  - [ping traceroute mtr](0267_Tools_Networks_ping.md)
  - [代理总览](0080_Tools_Networks_Proxy.md)
