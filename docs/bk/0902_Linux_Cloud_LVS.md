-----

| Title     | Linux Cloud LVS                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:09Z`                               |
| Updated @ | `2026-12-07T03:41:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/902) |

-----

# LVS

**LVS（Linux Virtual Server）** 是内核的**四层负载均衡**（IPVS 模块）：把到 **VIP:端口** 的
TCP/UDP 连接按算法分发到**后端 Real Server**，性能极高（可达百万连接/秒，内核态转发），是大型站点 L4
入口的传统基石。用户态管理工具 **ipvsadm**，高可用配合
[keepalived](0901_Linux_Cloud_keepalived.md)。

## 三种转发模式

``` mermaid
flowchart TD
    subgraph NAT["NAT 模式"]
        C1["客户端"] --> D1["Director 改写 目的 IP 为 RS 回包也经过 Director"]
        D1 --> R1["Real Server 网关指向 Director"]
    end
    subgraph DR["DR 直接路由 模式"]
        C2["客户端"] --> D2["Director 只改 目的 MAC 到 RS 同二层网络"]
        D2 --> R2["Real Server lo 上配置 VIP 回包 直接 发给客户端 不经 Director"]
    end
    subgraph TUN["TUN 隧道 模式"]
        C3["客户端"] --> D3["Director IPIP 封装 转发到 RS 可跨网段"]
        D3 --> R3["RS 解封装 直接回包"]
    end
```

图中：**DR** 回包不经 Director（性能最好，要求 RS 与 Director 同二层网络且 RS 要抑制 ARP）；**NAT**
最简单但 Director 成瓶颈；**TUN** 可跨机房；另有 **FULLNAT**（阿里发布，非主线）。

| 模式      | 转发           | 回包路径           | RS 要求               | 性能              |
| ------- | ------------ | -------------- | ------------------- | --------------- |
| **NAT** | 改写目的 IP/端口   | **经 Director** | 默认网关=Director       | 受 Director 带宽限制 |
| **DR**  | **改写目的 MAC** | **直接返回客户端**    | 同二层；lo 绑 VIP；ARP 抑制 | **最高**          |
| **TUN** | IPIP 封装      | 直接返回           | 支持 IPIP；lo 绑 VIP    | 高，可跨网段          |

## 调度算法

| 算法                  | 说明                |
| ------------------- | ----------------- |
| `rr` / `wrr`        | 轮询 / 加权轮询         |
| `lc` / `wlc`（默认）    | 最少连接 / 加权最少连接     |
| `sh`                | 源地址哈希（会话保持）       |
| `dh`                | 目的地址哈希（缓存服务）      |
| `lblc`              | 基于局部性的最少连接（缓存）    |
| `sed` / `nq`        | 最短期望延迟 / 永不排队     |
| `mh`（Maglev 哈希，5.x） | 一致性哈希，后端变化时连接影响最小 |

## ipvsadm 与 DR 示例

``` bash
sudo apt install ipvsadm ; sudo modprobe ip_vs ip_vs_rr ip_vs_wlc
# Director
sudo ip addr add 10.0.0.100/32 dev lo:0 2>/dev/null ; sudo ip addr add 10.0.0.100/24 dev eth0     # VIP
sudo ipvsadm -A -t 10.0.0.100:80 -s wlc                         # 创建虚拟服务（TCP）
sudo ipvsadm -a -t 10.0.0.100:80 -r 10.0.1.11:80 -g -w 1        # -g DR（-m NAT，-i TUN），权重 1
sudo ipvsadm -a -t 10.0.0.100:80 -r 10.0.1.12:80 -g -w 1
sudo ipvsadm -Ln ; sudo ipvsadm -Ln --stats --rate ; sudo ipvsadm -Lnc          # 规则、统计、连接表
sudo ipvsadm -S > /etc/ipvsadm.rules                             # 保存
# Real Server（DR）
sudo ip addr add 10.0.0.100/32 dev lo
sudo sysctl -w net.ipv4.conf.all.arp_ignore=1 net.ipv4.conf.all.arp_announce=2 net.ipv4.conf.lo.arp_ignore=1 net.ipv4.conf.lo.arp_announce=2    # 抑制 RS 对 VIP 的 ARP 应答
```

**RS 的 `arp_ignore/arp_announce` 是 DR 的关键**：否则 RS 会应答 VIP 的 ARP，导致流量绕过
Director。

## 内核机制

IPVS 在 netfilter 的 **`LOCAL_IN` / `FORWARD`** 钩子上拦截发往 VIP
的包，按\*\*连接表（`ip_vs_conn` 哈希表）\*\*记录会话，保证同一连接始终发往同一
RS；命中新连接时由调度算法选 RS。连接表大小 `ip_vs.conn_tab_bits`；超时 `ipvsadm --set
tcp tcpfin udp`。

``` bash
cat /proc/net/ip_vs ; cat /proc/net/ip_vs_conn | head ; cat /proc/net/ip_vs_stats
sysctl net.ipv4.vs.conntrack net.ipv4.vs.expire_nodest_conn net.ipv4.vs.sloppy_tcp
```

IPVS 也被 **Kubernetes kube-proxy `ipvs` 模式**使用（比 iptables 规则多时扩展性好），见
[Pod 与 Service](0890_Linux_Cloud_PodService.md)；与 conntrack 关系见
[conntrack 排查](0666_Linux_Perf_Conntrack.md)。

## 常见问题

| 现象               | 原因                                                                                |
| ---------------- | --------------------------------------------------------------------------------- |
| DR 模式连接超时        | RS 未配置 lo VIP / ARP 抑制、Director 与 RS 不同二层、RS 防火墙/`rp_filter`                      |
| NAT 模式回包不通       | RS 网关没指向 Director、Director `ip_forward=0`                                         |
| 健康检查失效，流量打到故障 RS | LVS 本身**不做健康检查**，需 keepalived/自写脚本；见 [keepalived](0901_Linux_Cloud_keepalived.md) |
| 会话保持             | `-p 300`（持久连接）或 `sh` 算法                                                           |
| 连接数上限            | conn 表、内存、Director 端口耗尽（NAT/FULLNAT）                                              |
| 客户端真实 IP         | DR/TUN 保留；NAT 保留；FULLNAT 需 TOA 模块                                                 |

## 对比

| 项目   | LVS（L4）                             | [HAProxy](0585_Tools_Networks_HAProxy.md)/[Nginx](0904_Linux_Cloud_Nginx_LB.md)（L4/L7） |
| ---- | ----------------------------------- | -------------------------------------------------------------------------------------- |
| 层    | 四层（内核）                              | 四/七层（用户态）                                                                              |
| 性能   | **极高**                              | 高（L7 解析开销）                                                                             |
| 功能   | 简单分发                                | 健康检查、TLS、路由、改写                                                                         |
| 常见架构 | **LVS(DR) → HAProxy/Nginx → 应用** 两级 |                                                                                        |

## Reference

  - [LVS 项目](http://www.linuxvirtualserver.org/)
  - [ipvsadm man](https://linux.die.net/man/8/ipvsadm)
