-----

| Title     | Tools Networks NetworkManager                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:56Z`                               |
| Updated @ | `2026-12-01T08:16:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/268) |

-----

# NetworkManager 与 netplan

Linux 上"谁来管理网络配置"取决于发行版：桌面版通常用 **NetworkManager**，服务器版 Ubuntu 用
**netplan** 描述配置并交给 `systemd-networkd` 或 NetworkManager 执行，RedHat 系默认
NetworkManager。`ip` 命令只做临时修改，重启即失效，持久配置要靠这些工具。

## 概览

``` mermaid
flowchart TD
    subgraph 配置层
      N["netplan YAML /etc/netplan/*.yaml"]
      NM["NetworkManager 配置 nmcli nmtui GUI"]
      SN["systemd-networkd .network 文件"]
    end
    N -->|renderer| R1[systemd-networkd]
    N -->|renderer| R2[NetworkManager]
    NM --> K[(内核网络栈 ip addr route)]
    R1 --> K
    R2 --> K
    SN --> K
```

图中：

  - 配置层有三条路径：netplan 是**前端**，只是把 YAML 翻译成后端的配置；NetworkManager 和
    systemd-networkd 是真正的**后端守护进程**，把配置应用到内核。
  - 最终都是调用内核接口设置 IP、路由，因此 `ip addr` 能看到结果，参见
    [ip](0190_Tools_Networks_ip.md)。
  - 关键结论：同一台机器上一个网卡只应由一个后端管理，混用会互相覆盖。

| 工具                                  | 常见环境                | 特点                                             |
| ----------------------------------- | ------------------- | ---------------------------------------------- |
| NetworkManager                      | 桌面、笔记本、RHEL/Fedora  | 支持 Wi-Fi、VPN、移动宽带，动态切换网络，有 `nmcli`/`nmtui`/GUI |
| netplan                             | Ubuntu Server/Cloud | 声明式 YAML，简单一致，后端可选                             |
| systemd-networkd                    | 服务器、容器、嵌入式          | 轻量，适合静态配置                                      |
| ifupdown（`/etc/network/interfaces`） | Debian 传统           | 简单脚本式，逐渐被取代                                    |

## 判断当前由谁管理

``` bash
systemctl is-active NetworkManager systemd-networkd
nmcli device status                       # 若 NetworkManager 在运行，显示 managed/unmanaged
networkctl list                           # systemd-networkd 的视图
ls /etc/netplan/                          # Ubuntu 的 netplan 配置
```

## NetworkManager：nmcli

``` bash
nmcli device status                       # 网卡状态
nmcli connection show                     # 已保存的连接
nmcli device wifi list                    # 扫描 Wi-Fi
nmcli device wifi connect "SSID" password "pass"
nmcli connection up|down "Wired connection 1"
nmcli connection add type ethernet ifname eth0 con-name office \
      ipv4.method manual ipv4.addresses 192.168.1.10/24 \
      ipv4.gateway 192.168.1.1 ipv4.dns "1.1.1.1 8.8.8.8"
nmcli connection modify office ipv4.dns "1.1.1.1"
nmcli connection modify office +ipv4.routes "10.0.0.0/8 192.168.1.254"
nmcli connection up office                # 修改后重新应用
nmcli connection delete office
nmtui                                     # 文本界面，适合不熟悉命令的人
```

配置文件保存在 `/etc/NetworkManager/system-connections/`，权限 `600`。

## netplan：YAML 配置

文件位于 `/etc/netplan/*.yaml`，按文件名顺序读取。

DHCP：

``` yaml
network:
  version: 2
  renderer: networkd          # 或 NetworkManager
  ethernets:
    eth0:
      dhcp4: true
```

静态 IP：

``` yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.1.10/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 8.8.8.8]
        search: [example.com]
```

常见配置项：

| 配置项                                                   | 含义                                          |
| ----------------------------------------------------- | ------------------------------------------- |
| `renderer`                                            | 后端：`networkd` 或 `NetworkManager`            |
| `ethernets` / `wifis` / `bridges` / `bonds` / `vlans` | 设备类型                                        |
| `dhcp4` / `dhcp6`                                     | 是否使用 DHCP                                   |
| `addresses`                                           | 静态地址，`IP/前缀长度`                              |
| `routes`                                              | 路由，`to: default` 表示默认路由（旧写法 `gateway4` 已弃用） |
| `nameservers`                                         | DNS 服务器和搜索域                                 |
| `mtu`                                                 | 修改 MTU                                      |
| `optional: true`                                      | 该网卡没连也不阻塞开机等待网络                             |

应用与回滚：

``` bash
sudo netplan generate                     # 只检查并生成后端配置
sudo netplan try                          # 应用，120 秒内不确认则自动回滚（远程操作首选）
sudo netplan apply                        # 立即应用
sudo netplan get                          # 查看合并后的配置
sudo netplan status                       # 查看状态（新版本）
```

**YAML 用空格缩进，不能用 Tab**；文件权限应为 `600`（否则会警告）。**通过 ssh 修改网络配置时，使用 `netplan
try`**，避免配置错误导致失联。

## 常见任务

### 桥接（给虚拟机/容器用）

``` yaml
network:
  version: 2
  ethernets:
    eth0: {}
  bridges:
    br0:
      interfaces: [eth0]
      dhcp4: true
```

### 绑定 Wi-Fi

``` yaml
network:
  version: 2
  renderer: NetworkManager
  wifis:
    wlan0:
      dhcp4: true
      access-points:
        "MySSID":
          password: "secret"
```

### VLAN

``` yaml
  vlans:
    vlan100:
      id: 100
      link: eth0
      addresses: [10.100.0.2/24]
```

## 配置 DNS

DNS 通常由上述工具写入，再由 `systemd-resolved` 统一管理，详见 [DNS 配置与
dig](0269_Tools_Networks_DNS.md) 和 [hosts 与
resolv.conf](0270_Tools_Networks_hosts.md)：

``` bash
resolvectl status                         # 查看每个网卡使用的 DNS
nmcli device show eth0 | grep DNS
```

## 重启网络服务

``` bash
sudo systemctl restart NetworkManager
sudo systemctl restart systemd-networkd
sudo ip link set eth0 down && sudo ip link set eth0 up
```

服务管理见 [systemctl](0186_Tools_OS_systemctl.md)。

## 常见问题

1.  **配置后重启丢失或被覆盖**：同时有多个后端在管理同一网卡；统一为一个，并检查 `unmanaged` 设置。
2.  **开机等待网络超时 5 分钟**：`systemd-networkd-wait-online` 等待某个未连接的网卡，给该网卡加
    `optional: true`。
3.  **netplan YAML 报错**：缩进、冒号后空格、列表写法；`sudo netplan generate` 会指出行号。
4.  **Wi-Fi 密码明文**：netplan 文件保持 `600` 权限，见
    [权限](0184_Linux_Permission.md)。
5.  **云主机自动重置配置**：cloud-init 会重写 netplan，需要在 `/etc/cloud/cloud.cfg.d/`
    禁用网络配置。
6.  **容器/Docker 的网卡不要由 NetworkManager 管理**：设置为 unmanaged。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [ip](0190_Tools_Networks_ip.md)
  - [ss](0266_Tools_Networks_ss.md)
  - [安装桌面](0094_Ubuntu_InstallDesktop.md)
