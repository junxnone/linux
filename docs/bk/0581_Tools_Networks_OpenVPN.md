-----

| Title     | Tools Networks OpenVPN                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:19Z`                               |
| Updated @ | `2026-12-07T04:05:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/581) |

-----

# OpenVPN

OpenVPN 是成熟的开源 **SSL/TLS VPN**：基于 OpenSSL，可运行在 UDP 或 TCP
上，支持证书、用户名密码、多因素认证，能穿越 NAT
与防火墙，跨平台客户端齐全。现代轻量替代见 [WireGuard
配置](0582_Tools_Networks_WireGuard.md)。

## 工作模式

| 模式      | 设备        | 说明              |
| ------- | --------- | --------------- |
| 路由（tun） | `tun0`，三层 | 最常用，点对点 IP 隧道   |
| 桥接（tap） | `tap0`，二层 | 需要广播/非 IP 协议时使用 |

## 架构

``` mermaid
flowchart LR
    C["客户端 tun0 10.8.0.2"] -->|"加密隧道 UDP 1194"| S["服务端 tun0 10.8.0.1"]
    S --> N["内网 192.168.1.0/24"]
    S -->|"NAT 转发"| I["Internet"]
```

图中：客户端与服务端之间建立 TLS 控制通道和加密数据通道；服务端可推送路由，使客户端访问内网或把全部流量走
VPN（redirect-gateway）。

## 服务端快速部署

使用 easy-rsa 建 CA 与证书：

``` bash
sudo apt install openvpn easy-rsa
make-cadir ~/ca && cd ~/ca
./easyrsa init-pki && ./easyrsa build-ca nopass
./easyrsa build-server-full server nopass
./easyrsa build-client-full alice nopass
./easyrsa gen-dh && openvpn --genkey secret ta.key
```

``` text
# /etc/openvpn/server/server.conf
port 1194
proto udp
dev tun
ca ca.crt
cert server.crt
key server.key
dh dh.pem
tls-crypt ta.key
server 10.8.0.0 255.255.255.0
push "route 192.168.1.0 255.255.255.0"
push "dhcp-option DNS 192.168.1.1"
keepalive 10 120
cipher AES-256-GCM
user nobody
group nogroup
persist-key
persist-tun
status /var/log/openvpn-status.log
```

``` bash
echo 'net.ipv4.ip_forward=1' | sudo tee /etc/sysctl.d/99-vpn.conf && sudo sysctl --system
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
sudo systemctl enable --now openvpn-server@server
```

NAT 与转发见 [路由与
NAT](0272_Tools_Networks_NAT.md)、[防火墙](0271_Tools_Networks_Firewall.md)。

## 客户端

``` text
# alice.ovpn
client
dev tun
proto udp
remote vpn.example.com 1194
resolv-retry infinite
nobind
remote-cert-tls server
cipher AES-256-GCM
<ca>...</ca>
<cert>...</cert>
<key>...</key>
<tls-crypt>...</tls-crypt>
```

``` bash
sudo openvpn --config alice.ovpn
sudo systemctl enable --now openvpn-client@alice
```

## 排错

``` bash
sudo journalctl -u openvpn-server@server -f
ip addr show tun0 ; ip route
sudo tcpdump -ni eth0 udp port 1194
```

  - 连上了但不通内网：检查 `ip_forward`、NAT、`push route`、内网机器的回程路由。
  - 速度慢：UDP 优于 TCP；调 `tun-mtu`/`mssfix`；对比 WireGuard。

## 安全要点

使用 `tls-crypt`（隐藏 TLS 握手，抗扫描）、`remote-cert-tls`、禁用弱算法；证书吊销用
`crl-verify`；服务以 `nobody` 运行。

## Reference

  - [OpenVPN 文档](https://openvpn.net/community-resources/)
