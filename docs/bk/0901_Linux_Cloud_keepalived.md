-----

| Title     | Linux Cloud keepalived                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:02Z`                               |
| Updated @ | `2026-12-07T03:42:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/901) |

-----

# keepalived

**keepalived** 用 **VRRP** 协议实现 **IP 地址的高可用漂移（VIP）**，并内置**健康检查**与 **IPVS
负载均衡管理**。典型用途：给 **Nginx/HAProxy/数据库代理**做**双机热备**，避免单点故障，见 [HAProxy
高可用](0903_Linux_Cloud_HAProxyHA.md)、[Nginx
负载均衡](0904_Linux_Cloud_Nginx_LB.md)。

## VRRP 原理

``` mermaid
flowchart LR
    C["客户端 访问 VIP 10.0.0.100"] --> M["MASTER 优先级 100 持有 VIP 周期发送 VRRP 通告 组播 224.0.0.18"]
    M -. 通告 .-> B["BACKUP 优先级 90 监听通告"]
    M -->|宕机 停止通告| B
    B -->|超时 未收到 通告 升为 MASTER 添加 VIP 发免费 ARP| C
```

图中：同一 `virtual_router_id` 的多台机器选举**优先级最高者**为 MASTER 持有 VIP
并定期通告；**BACKUP 超时未收到通告**即接管 VIP 并发送\*\*免费
ARP（GARP）\*\*更新交换机/客户端的 MAC 表，**切换通常在 1–3 秒内**。

## 配置示例（Nginx 双机）

``` text
# /etc/keepalived/keepalived.conf（主）
global_defs { router_id LB1  enable_script_security  script_user keepalived_script }
vrrp_script chk_nginx {
    script "/usr/bin/pgrep -x nginx"        # 或 curl 本地健康检查；退出码非 0 判定失败
    interval 2  weight -30  fall 2  rise 2  # 失败扣 30 优先级，连续 2 次失败/成功才生效
}
vrrp_instance VI_1 {
    state MASTER                            # 备机写 BACKUP（推荐两边都 BACKUP + 不同 priority + nopreempt）
    interface eth0
    virtual_router_id 51                    # 同一 VRRP 组相同，同网段内唯一
    priority 100                            # 备机 90
    advert_int 1
    authentication { auth_type PASS  auth_pass S3cr3t }
    virtual_ipaddress { 10.0.0.100/24 dev eth0 label eth0:vip }
    track_script { chk_nginx }
    notify_master "/etc/keepalived/notify.sh MASTER"
    notify_backup "/etc/keepalived/notify.sh BACKUP"
    notify_fault  "/etc/keepalived/notify.sh FAULT"
}
```

``` bash
sudo apt install keepalived ; sudo systemctl enable --now keepalived
ip -br a show eth0 ; ip a | grep 10.0.0.100              # 谁持有 VIP
sudo journalctl -u keepalived -f ; sudo tcpdump -ni eth0 vrrp          # 观察 VRRP 通告，见 [tcpdump](0273_Tools_Networks_tcpdump.md)
sudo keepalived -t -f /etc/keepalived/keepalived.conf   # 配置检查
```

## 关键参数

| 参数                                        | 说明                                             |
| ----------------------------------------- | ---------------------------------------------- |
| `virtual_router_id`                       | VRRP 组 ID（1–255），同网段多组需不同                      |
| `priority`                                | 越大越优先；`track_script` 的 `weight` 失败时调整          |
| `nopreempt`                               | 原 MASTER 恢复后**不抢回**，避免二次抖动（需双方 `state BACKUP`） |
| `advert_int`                              | 通告间隔（秒）                                        |
| `unicast_src_ip / unicast_peer`           | **单播 VRRP**（云环境不支持组播时必用）                       |
| `garp_master_delay`、`garp_master_refresh` | GARP 发送，保证切换后 ARP 缓存刷新                         |
| `track_interface`                         | 网卡 down 时降级                                    |
| `vrrp_sync_group`                         | 多个实例同进退（如内外网 VIP）                              |

## 与 LVS 配合（负载均衡 + 高可用）

keepalived 能直接配置 **IPVS** 虚拟服务与后端健康检查，见 [LVS](0902_Linux_Cloud_LVS.md)：

``` text
virtual_server 10.0.0.100 80 {
    delay_loop 6  lb_algo wlc  lb_kind DR  protocol TCP
    real_server 10.0.1.11 80 { weight 1  HTTP_GET { url { path /healthz  status_code 200 }  connect_timeout 3 } }
    real_server 10.0.1.12 80 { weight 1  HTTP_GET { url { path /healthz  status_code 200 }  connect_timeout 3 } }
}
```

## 常见问题

| 现象                | 原因                                                                                                                      |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **脑裂（两台都持有 VIP）** | VRRP 通告被防火墙拦截（放行协议 112 与 224.0.0.18）、网络分区、`virtual_router_id` 冲突、云环境不支持组播（改单播）；见 [防火墙](0271_Tools_Networks_Firewall.md) |
| VIP 无法 ping/访问    | `net.ipv4.ip_nonlocal_bind=1`（监听未持有的 IP）、`rp_filter`、ARP 刷新慢，见 [IP 层与路由查找](0750_Linux_Kernel_IPRoute.md)                |
| 云上无法使用            | 公有云通常不允许自定义 VIP 漂移（需用云 LB 或**浮动 IP API**：keepalived notify 脚本调用云 API 绑定）                                                |
| 频繁切换              | 健康检查太敏感、`advert_int` 太小、网络抖动，用 `fall/rise`、`nopreempt`                                                                  |
| 切换后连接中断           | 有状态服务需会话同步（`conntrackd`）或接受重连                                                                                           |
| 脚本权限警告            | `enable_script_security` 与 `script_user`                                                                                |

## 替代与适用

| 场景              | 方案                                                  |
| --------------- | --------------------------------------------------- |
| 物理机/自建机房 L3 同网段 | **keepalived**（简单可靠）                                |
| 云               | 云厂商 LB / 弹性 IP                                      |
| Kubernetes 裸金属  | MetalLB（L2 模式即 ARP 漂移）、kube-vip（VRRP/BGP）           |
| 数据库主从切换         | Patroni、Orchestrator、MHA（keepalived 仅漂移 IP 不管数据一致性） |

## Reference

  - [keepalived](https://www.keepalived.org/manpage.html)
  - RFC 5798（VRRPv3）
