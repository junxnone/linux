-----

| Title     | Linux Cloud HAProxyHA                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:16Z`                               |
| Updated @ | `2026-12-06T04:56:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/903) |

-----

# HAProxy 高可用

单台 [HAProxy](0585_Tools_Networks_HAProxy.md) 本身是单点。高可用方案：**VIP
漂移（[keepalived](0901_Linux_Cloud_keepalived.md)）**、**多活 +
DNS/ECMP**、**云 LB 前置**，同时保证**后端健康检查、配置一致、会话与状态不丢**。

## 方案一：keepalived + 双 HAProxy

``` mermaid
flowchart TD
    C["客户端 访问 VIP 10.0.0.100"] --> M["HAProxy A MASTER 持有 VIP keepalived"]
    C -.故障后 VIP 漂移.-> B["HAProxy B BACKUP"]
    M --> S1["后端 web1"]
    M --> S2["后端 web2"]
    B --> S1
    B --> S2
```

图中：两台 HAProxy 配置相同，**keepalived 监控 haproxy 进程**，故障时 VIP
漂到备机；后端服务器由两台共同健康检查。

``` text
# keepalived：监控 haproxy
vrrp_script chk_haproxy { script "/usr/bin/killall -0 haproxy" interval 2 weight -30 fall 2 rise 2 }
vrrp_instance VI_1 { state BACKUP interface eth0 virtual_router_id 52 priority 100 nopreempt advert_int 1
    virtual_ipaddress { 10.0.0.100/24 }  track_script { chk_haproxy } }
```

``` bash
echo 'net.ipv4.ip_nonlocal_bind=1' | sudo tee /etc/sysctl.d/90-haproxy.conf ; sudo sysctl --system      # 备机 haproxy 能绑定未持有的 VIP
```

## 方案二：多活（Active-Active）

| 方式                        | 说明                                                  |
| ------------------------- | --------------------------------------------------- |
| **DNS 轮询 / 多 A 记录**       | 简单，故障切换依赖 TTL 与健康检查（Route53/DNSPod 健康检查剔除）          |
| **ECMP + BGP/Anycast**    | 路由层多路径均摊；用 **BIRD/FRR/ExaBGP** 通告 VIP，故障时撤销路由；大规模常用 |
| **云 L4 LB 前置**            | 云 LB → 多台 HAProxy（L7）→ 应用，云厂商 LB 保证 VIP 高可用         |
| **两级：LVS/ECMP → HAProxy** | L4 分发到多台 HAProxy，见 [LVS](0902_Linux_Cloud_LVS.md)   |

## 保证一致性与平滑

| 事项           | 做法                                                                                                                                 |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| 配置一致         | Git + Ansible 分发，`haproxy -c -f` 检查，见 [Ansible](0627_Linux_Ops_Ansible.md)                                                         |
| **无损重载**     | `systemctl reload haproxy`（`-sf` 旧进程优雅退出）；Runtime API 动态启停 server                                                                  |
| **会话保持**     | 基于 Cookie（`cookie SRV insert indirect`）、`stick-table` 源 IP；故障切换后 stick-table 可通过 **peers** 同步                                      |
| **peers 同步** | `peers mypeers  peer lb1 10.0.0.1:1024  peer lb2 10.0.0.2:1024`，`stick-table ... peers mypeers`                                    |
| TLS 证书       | 两台同样证书（共享存储/自动化分发），见 [Let's Encrypt 与 certbot](0601_Security_LetsEncrypt.md)                                                       |
| 后端健康检查       | `option httpchk`、`check inter 2s fall 3 rise 2`、`backup` 服务器                                                                       |
| 状态页/监控       | `stats`、Prometheus exporter（`http-request use-service prometheus-exporter`），见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md) |

``` text
frontend fe
    bind :443 ssl crt /etc/haproxy/certs/
    default_backend be
backend be
    balance leastconn
    option httpchk GET /healthz
    cookie SRV insert indirect nocache
    stick-table type ip size 200k expire 30m peers mypeers
    server web1 10.0.1.11:8080 check cookie w1
    server web2 10.0.1.12:8080 check cookie w2
```

## 故障场景与演练

| 场景             | 预期                                                                   |
| -------------- | -------------------------------------------------------------------- |
| 主 HAProxy 进程崩溃 | keepalived 检测（2–4s）降级，VIP 漂移，新连接走备机，**已有连接中断**（TCP 状态不同步）            |
| 主机宕机/断网        | 备机 3s 内接管                                                            |
| 后端故障           | 健康检查摘除，请求转其他 server，`backup` 服务器启用                                   |
| VRRP 脑裂        | 双方持有 VIP：检查防火墙放行、单播配置，见 [keepalived](0901_Linux_Cloud_keepalived.md) |

定期**演练**：`systemctl stop haproxy`、断网、杀进程，观察切换时间与错误率，并用 [wrk 与 HTTP
压测](0670_Linux_Perf_wrk.md) 持续打流量。

## 容量与性能

  - HAProxy 单机可达数十万并发连接、数 Gbps：调 `maxconn`、`nbthread`、`cpu-map` 绑核（见
    [isolcpus 与 CPU 隔离](0645_Linux_Perf_isolcpus.md)）、内核参数（见 [TCP 调优与
    BBR](0662_Linux_Perf_TCPBBR.md)）。
  - 两台互备，**单台要能承载 100% 流量**（N+1），否则切换即过载。
  - TLS 终止 CPU 成本高，评估卸载。

## 备选

| 方案                                                | 说明                                                          |
| ------------------------------------------------- | ----------------------------------------------------------- |
| Kubernetes Ingress（HAProxy Ingress、Nginx Ingress） | 云原生入口，见 [Kubernetes 入门](0617_Linux_Container_Kubernetes.md) |
| **Envoy / Traefik / Caddy**                       | 动态配置（xDS/服务发现）                                              |
| 云 ALB/NLB                                         | 免运维                                                         |

## Reference

  - [HAProxy 文档](https://docs.haproxy.org/)
