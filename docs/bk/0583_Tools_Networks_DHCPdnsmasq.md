-----

| Title     | Tools Networks DHCPdnsmasq                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:11:33Z`                               |
| Updated @ | `2026-12-07T04:04:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/583) |

-----

# DHCP 与 dnsmasq

**DHCP** 自动给主机分配 IP、网关、DNS。**dnsmasq** 是轻量的 DHCP + DNS 转发（缓存）+ TFTP
服务，用于小型网络、家庭网关、虚拟机网络（libvirt）、PXE 启动。

## DHCP 流程（DORA）

``` mermaid
sequenceDiagram
    participant C as 客户端
    participant S as DHCP 服务器
    C->>S: Discover 广播 找服务器
    S->>C: Offer 提供 IP 与参数
    C->>S: Request 选择并请求
    S->>C: Ack 确认 租约
```

图中：四步合称 DORA；Request/Ack 后客户端获得带**租期**的地址，租期过半时发起续租。

## dnsmasq 配置

``` bash
sudo apt install dnsmasq
```

``` text
# /etc/dnsmasq.d/lan.conf
interface=eth1
bind-interfaces
domain=lan
local=/lan/
expand-hosts

# DHCP：地址池与租期
dhcp-range=192.168.50.100,192.168.50.200,255.255.255.0,12h
dhcp-option=option:router,192.168.50.1
dhcp-option=option:dns-server,192.168.50.1
# 固定 IP（按 MAC）
dhcp-host=aa:bb:cc:dd:ee:ff,printer,192.168.50.20
# DNS
server=1.1.1.1
server=8.8.8.8
address=/internal.lan/192.168.50.30       # 自定义解析
cache-size=1000
no-resolv
log-dhcp
```

``` bash
sudo dnsmasq --test
sudo systemctl enable --now dnsmasq
cat /var/lib/misc/dnsmasq.leases          # 租约：到期时间 MAC IP 主机名
journalctl -u dnsmasq -f
dig @192.168.50.1 printer.lan
sudo tcpdump -ni eth1 port 67 or port 68    # 抓 DHCP 包
```

## 常见用途

| 用途        | 配置要点                                                                                            |
| --------- | ----------------------------------------------------------------------------------------------- |
| 家庭/实验网关   | DHCP + DNS 缓存 + NAT，见 [路由与 NAT](0272_Tools_Networks_NAT.md)                                     |
| 广告拦截/内网域名 | `address=/ads.example.com/0.0.0.0`                                                              |
| PXE 网络启动  | `dhcp-boot=pxelinux.0`，`enable-tftp`，`tftp-root=/srv/tftp`，见 [PXE 网络启动](0708_Linux_Boot_PXE.md) |
| 虚拟机网络     | libvirt 默认网络内部就是 dnsmasq，见 [libvirt](0299_Linux_Virtualization_libvirt.md)                      |
| Wi-Fi 热点  | 配合 hostapd，见 [Wi-Fi iw 与 wpa\_supplicant](0580_Tools_Networks_WiFi.md)                          |

## 与 systemd-resolved 的端口冲突

Ubuntu 上 `systemd-resolved` 占用 `127.0.0.53:53`，dnsmasq 同样监听 53：

  - 用 `bind-interfaces` 并指定 `listen-address`/`interface`，避免绑定 `0.0.0.0`。
  - 或设置 `DNSStubListener=no`，见 [systemd-networkd 与
    resolved](0566_Linux_systemd_Networkd.md)。

## 其他 DHCP 服务

`isc-dhcp-server`（已停止维护）、`Kea`（ISC 新一代，适合大规模）、`systemd-networkd` 内置 DHCP
server。排错时用 `dhclient -v eth0` 或 `nmcli` 查看客户端行为，见 [DNS 配置与
dig](0269_Tools_Networks_DNS.md)。

## Reference

  - [dnsmasq
    手册](https://thekelleys.org.uk/dnsmasq/docs/dnsmasq-man.html)
