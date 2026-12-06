-----

| Title     | Tools Networks WireGuard                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:26Z`                               |
| Updated @ | `2026-12-06T03:11:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/582) |

-----

# WireGuard 配置

WireGuard 是内核内置（Linux 5.6+）的现代 VPN：代码仅数千行、使用
Curve25519/ChaCha20-Poly1305 等固定的现代算法、配置极简、性能高、漫游无缝。协议在代理场景里的使用见
[WireGuard 协议](0152_Tools_Networks_Proxy_Protocol_WireGuard.md)。

## 概念

  - 每个节点一对密钥（私钥 + 公钥），**互相交换公钥**即建立信任。
  - 接口 `wg0` 是一个普通网络设备；**AllowedIPs** 既是路由表也是访问控制（"这个对端可以使用哪些源
    IP，也只有这些目标走它"）。
  - 基于 UDP，无连接状态，没有数据时不发包，对端可以更换 IP（漫游）。

## 配置示例

生成密钥：

``` bash
wg genkey | tee privatekey | wg pubkey > publickey
umask 077
```

服务端 `/etc/wireguard/wg0.conf`：

``` ini
[Interface]
Address = 10.0.0.1/24
ListenPort = 51820
PrivateKey = <服务端私钥>
PostUp   = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
# alice
PublicKey = <alice 公钥>
AllowedIPs = 10.0.0.2/32
```

客户端：

``` ini
[Interface]
Address = 10.0.0.2/24
PrivateKey = <alice 私钥>
DNS = 10.0.0.1

[Peer]
PublicKey = <服务端公钥>
Endpoint = vpn.example.com:51820
AllowedIPs = 0.0.0.0/0, ::/0        # 全部流量走 VPN；仅内网用 10.0.0.0/24,192.168.1.0/24
PersistentKeepalive = 25            # NAT 后保持映射
```

``` bash
sudo apt install wireguard
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-wg.conf && sudo sysctl --system
sudo wg-quick up wg0
sudo systemctl enable --now wg-quick@wg0
sudo wg show                        # 握手时间、流量
sudo wg-quick down wg0
```

## 拓扑

``` mermaid
flowchart LR
    A["alice 10.0.0.2"] -->|UDP 51820| S["服务端 wg0 10.0.0.1"]
    B["bob 10.0.0.3"] -->|UDP 51820| S
    S --> L["内网 192.168.1.0/24"]
    A -. 通过服务端 .-> B
```

图中：星形拓扑，服务端为中心；对端之间通过 AllowedIPs 路由互通。也可以做成网状（每对节点互相配置 Peer）。

## AllowedIPs 作用

| 方向 | 含义                                        |
| -- | ----------------------------------------- |
| 发送 | 目标 IP 匹配某 Peer 的 AllowedIPs 就发给它（相当于路由）   |
| 接收 | 解密后的源 IP 必须在该 Peer 的 AllowedIPs，否则丢弃（防伪造） |

## 排错

  - `wg show` 无 `latest handshake`：UDP 端口未放行、Endpoint 错、公钥填反。
  - 握手成功但不通：`ip_forward`、NAT、防火墙、`AllowedIPs`、回程路由。
  - MTU 问题：默认 1420，`MTU = 1380` 试试。
  - 用 NetworkManager：`nmcli connection import type wireguard file
    wg0.conf`，见 [nmcli](0579_Tools_Networks_nmcli.md)。

## 与 OpenVPN 对比

| 项目     | WireGuard  | OpenVPN             |
| ------ | ---------- | ------------------- |
| 代码量    | 约 4k 行（内核） | 数十万行                |
| 性能     | 高（内核态）     | 较低（用户态）             |
| 配置     | 简单         | 复杂（PKI）             |
| 算法     | 固定现代算法     | 可协商                 |
| 传输     | UDP 仅有     | UDP/TCP，可穿透 HTTP 代理 |
| 动态地址分配 | 无（静态）      | 有                   |

见 [OpenVPN](0581_Tools_Networks_OpenVPN.md)。

## Reference

  - [WireGuard](https://www.wireguard.com/quickstart/)
