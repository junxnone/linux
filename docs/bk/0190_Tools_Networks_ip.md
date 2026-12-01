-----

| Title     | Tools Networks ip                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:24Z`                               |
| Updated @ | `2026-12-01T08:14:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/190) |

-----

# ip

`ip` 是 iproute2 软件包提供的网络配置与查看工具，用来取代已弃用的 `ifconfig`、`route`、`arp` 等
net-tools 命令。

## 基本格式

``` bash
ip [OPTIONS] OBJECT COMMAND
# OBJECT：link / addr / route / neigh / rule / netns ...
# 常用 OPTIONS：-c 彩色，-br 简洁表格，-4 / -6 仅 IPv4/IPv6，-s 统计信息，-j JSON
```

对象名可缩写，如 `ip a` 等价于 `ip addr`，`ip r` 等价于 `ip route`。

## 对照 net-tools

| 目的     | 新命令（ip）      | 旧命令                        |
| ------ | ------------ | -------------------------- |
| 查看地址   | `ip addr`    | `ifconfig`                 |
| 查看接口状态 | `ip link`    | `ifconfig -a`              |
| 路由表    | `ip route`   | `route -n` / `netstat -rn` |
| ARP 邻居 | `ip neigh`   | `arp -a`                   |
| 统计     | `ip -s link` | `ifconfig` 的计数             |

## 接口与地址

``` bash
ip -br addr                               # 一行一个接口，快速浏览
ip addr show dev eth0
sudo ip addr add 192.168.1.10/24 dev eth0     # 添加地址
sudo ip addr del 192.168.1.10/24 dev eth0     # 删除地址
sudo ip link set eth0 up                      # 启用接口
sudo ip link set eth0 down
sudo ip link set eth0 mtu 9000
sudo ip link set eth0 address aa:bb:cc:dd:ee:ff   # 修改 MAC（需先 down）
ip -s link show eth0                          # 收发包、错误、丢包计数
```

`ip addr` 输出中的关键字段：

| 字段                       | 含义                         |
| ------------------------ | -------------------------- |
| `state UP`               | 链路层状态；`LOWER_UP` 表示物理链路有载波 |
| `inet 192.168.1.10/24`   | IPv4 地址和前缀长度               |
| `brd`                    | 广播地址                       |
| `scope global/link/host` | 地址作用范围                     |
| `dynamic` / `valid_lft`  | DHCP 动态地址及剩余租期             |

用 `ip addr add` 做的修改**重启后丢失**，永久配置见 NetworkManager 或 netplan。

## 路由

``` bash
ip route                                      # 路由表
ip route get 8.8.8.8                          # 访问某地址将走哪条路由、用哪个源地址
sudo ip route add 10.0.0.0/8 via 192.168.1.1 dev eth0
sudo ip route add default via 192.168.1.1     # 默认网关
sudo ip route del 10.0.0.0/8
sudo ip route replace default via 192.168.1.254
```

`ip route get`
是排查"为什么走了这个出口"最有用的命令。路由选择遵循**最长前缀匹配**：目的地址落在多条路由内时，掩码最长的那条优先。

## ARP / 邻居表

``` bash
ip neigh                       # 查看
sudo ip neigh flush dev eth0   # 清除缓存
```

状态 `REACHABLE`（可达）、`STALE`（过期待验证）、`FAILED`（无法解析，常说明对端不通）。

## 策略路由与 netns（进阶）

``` bash
ip rule                                         # 策略路由规则
sudo ip netns add ns1                           # 创建网络命名空间
sudo ip netns exec ns1 ip addr                  # 在命名空间内执行命令
ip -j addr | jq '.[].ifname'                    # JSON 输出便于脚本处理，jq 见 json 文章
```

## 常用组合

``` bash
ip -br a; ip r                  # 快速看地址与路由
ip -4 -o addr | awk '{print $2, $4}'
ip route get 1.1.1.1 | head -1  # 出口网卡和源 IP
```

结合 [json](0042_Tools_Text_json.md)、[awk](0052_Tools_Text_awk.md)
可将结果用于脚本。

## 常见坑

1.  **修改不持久**：`ip` 命令只改运行态，重启或 NetworkManager 重新应用后丢失。
2.  **远程操作网卡有风险**：通过 ssh 执行 `ip link set eth0 down` 会断开自己，先确认带外手段。
3.  **多个默认路由**：存在多条 default 时按 metric 小者优先，`ip route` 中看 `metric`。
4.  **IPv6 与 IPv4 分开查看**：用 `-4` / `-6` 区分。
5.  **容器/虚拟网卡较多**：用 `ip -br link` 或 `ip -br addr` 配合 grep 过滤。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「7
Linux 网络工具」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [网络工具总览](0060_Tools_Networks.md)
  - [端口](0133_Tools_OS_Port.md)、[端口工具](0056_Tools_Networks_Port.md)
  - [nmap](0062_Tools_nmap.md)
  - [sar](0048_Tools_Networks_sar.md)
