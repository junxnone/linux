-----

| Title     | Tools Networks                                      |
| --------- | --------------------------------------------------- |
| Created @ | `2022-08-23T03:45:03Z`                              |
| Updated @ | `2026-12-01T07:54:46Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/linux/issues/60) |

-----

# Networks

Linux 下和**网络**相关的工具、配置与协议文章的入口。完整的知识路线见 xwiki 的 [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap)，这里按"配置
→ 排查 → 抓包 → 性能 → 代理"的顺序列出本库已有的文章。

## 基础

  - IP：[ip](/0190_Tools_Networks_ip)（地址、路由、链路配置）
  - DNS：[DNS](/0269_Tools_Networks_DNS)、[hosts](/0270_Tools_Networks_hosts)
  - Proxy：[代理总览](/0080_Tools_Networks_Proxy)

## 配置与管理

  - 网络配置：[NetworkManager](/0268_Tools_Networks_NetworkManager)
  - 地址转换与防火墙：[NAT](/0272_Tools_Networks_NAT)、[防火墙](/0271_Tools_Networks_Firewall)
  - 端口：[查看端口](/0056_Tools_Networks_Port)

## 查看与排查

  - 连接与套接字：[ss](/0266_Tools_Networks_ss)、[ss
    详解](/0328_Tools_Networks_ss_Detail)
  - 连通性：[ping](/0267_Tools_Networks_ping)

## 抓包

  - [tcpdump](/0273_Tools_Networks_tcpdump)、[tcpdump
    排错](/0331_Tools_Networks_tcpdump_Troubleshooting)
  - [Wireshark](/0274_Tools_Networks_Wireshark)

## 性能

  - [iperf](/0330_Tools_Networks_iperf)、[网络性能工具](/0106_Tools_Networks_PerformanceTools)
  - [sar](/0048_Tools_Networks_sar)、[sar
    网络指标](/0329_Tools_Networks_sar_Network)

## 常用命令速查

| 目的         | 命令                             |
| ---------- | ------------------------------ |
| 查看接口与地址    | `ip addr`                      |
| 查看路由       | `ip route`                     |
| 查看监听端口与进程  | `sudo ss -tlnp`                |
| 查看当前连接     | `ss -tan`                      |
| 测试连通性      | `ping -c 4 <host>`             |
| 测试某个端口是否可达 | `nc -zv <host> <port>`         |
| 解析域名       | `dig <domain>`                 |
| 抓包         | `sudo tcpdump -i eth0 port 80` |
| 看网卡吞吐      | `sar -n DEV 1`                 |

表中两列：「目的」是常见的排查需求，「命令」是对应的最常用写法；各工具的细节见上面的文章。

## 内核网络栈与协议

  - 内核收发路径：[SKB](/0398_Linux_Kernel_Network_SKB)、[Socket](/0399_Linux_Kernel_Network_Socket)、[NAPI](/0403_Linux_Kernel_Network_NAPI)、[netfilter](/0400_Linux_Kernel_Network_netfilter)
  - IO
    模型：[epoll](/0401_Linux_Kernel_Network_epoll)、[io\_uring](/0402_Linux_Kernel_Network_iouring)
  - 远程登录：[ssh](/0011_Tools_Remote_ssh)
  - 代理协议与传输：[协议总览](/0182_Tools_Networks_Proxy_Protocol)、[传输总览](/0181_Tools_Networks_Proxy_Transport)
  - 网卡与高性能网络：[网卡
    NIC](https://junxnone.github.io/xwiki/#/0442_Hardware_Network_NIC)、[RDMA](https://junxnone.github.io/xwiki/#/0443_Hardware_Network_RDMA)
