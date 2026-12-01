-----

| Title     | Tools Networks Firewall                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:41:11Z`                               |
| Updated @ | `2026-12-01T12:18:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/271) |

-----

# 防火墙 ufw iptables nftables

防火墙按规则决定哪些网络数据包允许进出本机：只开放必要的端口，是服务器安全的第一道防线。Linux 的包过滤由内核的 **netfilter**
完成；用户通过不同的前端工具来配置：`iptables`（经典）、`nftables`（新一代）、`ufw`（Ubuntu
的简化前端）、`firewalld`（RedHat 系的前端）。

## 工具关系

``` mermaid
flowchart TD
    U["ufw（Ubuntu）"] --> I["iptables / nftables"]
    F["firewalld（RHEL/Fedora）"] --> N[nftables]
    I --> NF["内核 netfilter 框架"]
    N --> NF
    NF --> PK[数据包过滤、NAT、连接跟踪]
```

图中：

  - ufw、firewalld 是**易用的前端**，把简单命令翻译成底层规则；iptables、nftables
    是**规则管理工具**；netfilter 是内核里真正执行过滤的框架，见 [netfilter 与
    iptables](0400_Linux_Kernel_Network_netfilter.md)。
  - 现代发行版（Debian 10+、Ubuntu 20.10+、RHEL 8+）的 `iptables` 命令常是
    `iptables-nft`：语法是 iptables，底层实际用 nftables。
  - 关键结论：**同一台机器只用一个前端管理规则**，否则会互相覆盖。

| 工具        | 层级   | 特点                    | 适用                   |
| --------- | ---- | --------------------- | -------------------- |
| ufw       | 前端   | 命令简单，如 `ufw allow 22` | Ubuntu 桌面/服务器，单机基本防护 |
| firewalld | 前端   | 区域（zone）概念，动态更新       | RHEL、Fedora、CentOS   |
| iptables  | 规则工具 | 成熟，教程多，规则表 + 链        | 老系统，已有脚本             |
| nftables  | 规则工具 | 统一语法，性能与可维护性更好，集合/映射  | 新项目、复杂规则             |

## 数据包路径（概念）

``` mermaid
flowchart LR
    IN["网卡收到包"] --> PRE["PREROUTING nat: DNAT"]
    PRE --> R{目的是本机}
    R -->|是| INP["INPUT filter"]
    INP --> LP[本机进程]
    R -->|否 转发| FWD["FORWARD filter"]
    FWD --> POST["POSTROUTING nat: SNAT / MASQUERADE"]
    LP --> OUT["OUTPUT filter"] --> POST
    POST --> OUTIF[网卡发出]
```

图中：

  - 收到的包先过 PREROUTING，再判断目的地；去本机的走 INPUT，需要转发的走 FORWARD，本机产生的走
    OUTPUT，最后都经过 POSTROUTING 发出。
  - 过滤（filter 表）主要在 INPUT、FORWARD、OUTPUT 三条链；地址转换（nat 表）在 PREROUTING 与
    POSTROUTING，见 [路由与 NAT](0272_Tools_Networks_NAT.md)。
  - 规则按**从上到下**的顺序匹配，第一条命中的决定结果；没有命中则执行链的默认策略。

## ufw（Ubuntu）

``` bash
sudo ufw status verbose            # 状态
sudo ufw default deny incoming     # 默认拒绝入站
sudo ufw default allow outgoing    # 默认允许出站
sudo ufw allow 22/tcp              # 允许 SSH（先开放再启用，避免把自己锁在外面）
sudo ufw allow from 192.168.1.0/24 to any port 3306 proto tcp   # 只允许某网段访问 MySQL
sudo ufw allow 80,443/tcp
sudo ufw limit ssh                 # 限制连接频率，缓解暴力破解
sudo ufw deny 23
sudo ufw delete allow 80/tcp       # 删除规则
sudo ufw enable                    # 启用（并开机自启）
sudo ufw disable
sudo ufw reset                     # 清空所有规则
```

应用配置：`ufw app list`（`/etc/ufw/applications.d/`），例如 `sudo ufw allow
"Nginx Full"`。

**通过 ssh 远程操作时，务必先 `allow 22`（或实际的 ssh 端口）再 `enable`。**

## firewalld（RHEL 系）

``` bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=http --permanent         # 永久规则
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --reload                                # 使永久规则生效
sudo firewall-cmd --add-rich-rule='rule family=ipv4 source address=10.0.0.0/8 port port=3306 protocol=tcp accept' --permanent
```

不加 `--permanent` 的修改只在运行期间有效，重启或 reload 后丢失。

## iptables

规则格式：`iptables -t 表 -A/-I 链 条件 -j 动作`

``` bash
sudo iptables -L -n -v --line-numbers          # 查看规则（-n 不解析名称）
sudo iptables -t nat -L -n -v

sudo iptables -A INPUT -i lo -j ACCEPT                                 # 放行回环
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # 放行已建立连接的回包
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -p tcp -m multiport --dports 80,443 -j ACCEPT
sudo iptables -A INPUT -s 10.0.0.0/8 -p tcp --dport 3306 -j ACCEPT
sudo iptables -P INPUT DROP                                            # 默认策略：丢弃（放在最后设置）
sudo iptables -D INPUT 3                                               # 删除第 3 条
sudo iptables -I INPUT 1 -s 1.2.3.4 -j DROP                            # 插到最前面
```

常用匹配与动作：

| 项目                       | 含义                                   |
| ------------------------ | ------------------------------------ |
| `-p tcp/udp/icmp`        | 协议                                   |
| `-s` / `-d`              | 源 / 目的地址                             |
| `--dport` / `--sport`    | 目的 / 源端口                             |
| `-i` / `-o`              | 入 / 出网卡                              |
| `-m conntrack --ctstate` | 连接状态：NEW、ESTABLISHED、RELATED、INVALID |
| `-j ACCEPT`              | 允许                                   |
| `-j DROP`                | 丢弃，对方得不到回应（超时）                       |
| `-j REJECT`              | 拒绝，并回送错误（对方立刻知道被拒）                   |
| `-j LOG`                 | 记录日志，随后继续匹配                          |

持久化：

``` bash
sudo apt install iptables-persistent
sudo netfilter-persistent save                # 保存到 /etc/iptables/rules.v4
sudo iptables-save > rules.v4                 # 手动导出
sudo iptables-restore < rules.v4              # 恢复
```

## nftables

``` bash
sudo nft list ruleset                         # 查看全部规则
```

`/etc/nftables.conf` 示例：

``` text
#!/usr/sbin/nft -f
flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0; policy drop;
        iif lo accept
        ct state established,related accept
        ct state invalid drop
        tcp dport { 22, 80, 443 } accept
        ip saddr 10.0.0.0/8 tcp dport 3306 accept
        icmp type echo-request limit rate 5/second accept
    }
    chain forward { type filter hook forward priority 0; policy drop; }
    chain output  { type filter hook output priority 0; policy accept; }
}
```

``` bash
sudo nft -f /etc/nftables.conf               # 加载
sudo systemctl enable --now nftables         # 开机加载，见 systemctl 文章
sudo nft add rule inet filter input tcp dport 8080 accept
```

nftables 的优势：一套语法同时处理 IPv4/IPv6（`inet` 表）、集合 `{ 22, 80, 443 }`
与映射使规则更简洁、原子地加载整套规则。

## 规则设计的基本原则

1.  **默认拒绝入站，仅开放必要端口**。
2.  先放行 **回环** 与 **已建立/相关连接**（`ESTABLISHED,RELATED`），否则正常回包也会被挡。
3.  先放行 SSH 再设置默认 DROP，**防止把自己锁在门外**；远程调试时可用 `at` 或定时任务做回滚保险，见
    [at](0037_Tools_TaskSchedule_at.md)。
4.  规则尽量具体（限制来源地址），并用注释说明目的。
5.  日志适度，避免被扫描流量撑满，见 [rsyslog](0275_Tools_OS_rsyslog.md)。
6.  配合 [fail2ban](0289_Security_fail2ban.md) 封禁暴力破解来源。

## 检查端口是否放行

``` bash
sudo ss -tlnp                                # 服务是否在监听，见 ss 文章
nc -zv host 443                              # 从另一台机器测试连通
sudo nmap -p 22,80,443 host                  # 扫描开放端口，见 nmap 文章
sudo ufw status numbered
```

"服务在监听"与"防火墙放行"是两件事，两者都满足才可访问。

## 常见问题

1.  **规则加了但没生效**：规则顺序靠后（前面已有匹配）；表错误（nat 与 filter）；前端和底层混用被覆盖。
2.  **重启后规则丢失**：没有持久化，使用 `netfilter-persistent` 或启用 `nftables.service`。
3.  **ufw 与 Docker**：Docker 直接写 iptables，会绕过 ufw 对已发布端口的限制，需要用
    `DOCKER-USER` 链处理，见 [Docker
    网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)。
4.  **端口转发无效**：需要开启 `net.ipv4.ip_forward=1`，并设置 FORWARD 与 NAT 规则，见 [路由与
    NAT](0272_Tools_Networks_NAT.md)。
5.  **DROP 与 REJECT 的选择**：对外网用 DROP 增加扫描成本；对内网用 REJECT 便于排障。
6.  **误把自己锁在外面**：通过控制台/带外管理登录恢复。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「3
网络层（NAT 与防火墙）」章节，同系列的其他文章和规划见该 RoadMap。

## 有状态防火墙：conntrack 与连接状态

现代防火墙大多是**有状态**的：内核用连接跟踪（conntrack）记住每条连接，规则只需要放行"新建连接"，回包自动放行。常见状态：

| 状态            | 含义                                |
| ------------- | --------------------------------- |
| `NEW`         | 连接的第一个包（如 TCP SYN）                |
| `ESTABLISHED` | 已看到双向流量的连接                        |
| `RELATED`     | 与已有连接相关的新连接（如 FTP 数据连接、ICMP 错误报文） |
| `INVALID`     | 无法归入任何连接的异常包（序号错乱、没有握手的 ACK 等）    |
| `UNTRACKED`   | 被 `raw` 表标记为不跟踪的包                 |

表中两列：状态名与含义。典型的"白名单"规则骨架：

``` bash
sudo iptables -P INPUT DROP                                                   # 默认拒绝
sudo iptables -A INPUT -i lo -j ACCEPT                                        # 本地回环
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT   # 回包放行
sudo iptables -A INPUT -m conntrack --ctstate INVALID -j DROP                 # 异常包丢弃
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -j ACCEPT # 只放行新建的 SSH
```

规则顺序很重要：**ESTABLISHED 放在最前**，大部分包在第一条就命中，能明显降低 CPU 开销。

## 限速与防暴力破解

``` bash
# 限制 SSH 新建连接：每分钟最多 6 次，超过的丢弃
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --set --name ssh
sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW -m recent --update --seconds 60 --hitcount 6 --name ssh -j DROP
# 限制 ICMP echo 的速率
sudo iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 5/second --limit-burst 10 -j ACCEPT
sudo iptables -A INPUT -p icmp --icmp-type echo-request -j DROP
```

`limit` 用令牌桶：`--limit` 是令牌产生速率，`--limit-burst`
是桶容量（允许的突发）。更完整的暴力破解防护可以配合
`fail2ban`，它读取日志后自动往防火墙里加封禁规则。

等价的 nftables 写法：

``` nft
table inet filter {
    set blocked { type ipv4_addr; flags timeout; }
    chain input {
        type filter hook input priority 0; policy drop;
        ct state established,related accept
        ct state invalid drop
        iif lo accept
        tcp dport 22 ct state new limit rate 6/minute accept
        ip saddr @blocked drop
    }
}
```

``` bash
sudo nft add element inet filter blocked '{ 203.0.113.7 timeout 1h }'   # 临时封禁一个地址，一小时后自动解除
```

`set` 是 nftables 相比 iptables 的优势之一：成千上万个地址放进集合后，匹配是哈希查找，不会像 iptables
逐条规则线性扫描。iptables 里对应的工具是 `ipset`。

## 日志与调试

``` bash
# 记录并丢弃（先 LOG 再 DROP；限速避免刷满日志）
sudo iptables -A INPUT -m limit --limit 5/min -j LOG --log-prefix "FW-DROP: " --log-level 4
sudo iptables -A INPUT -j DROP
journalctl -k | grep "FW-DROP"
# 查看每条规则命中的包数与字节数
sudo iptables -L -n -v --line-numbers
sudo nft list ruleset -a            # -a 显示规则句柄，便于 nft delete rule ... handle N
# 规则追踪（nftables）：看一个包经过了哪些链、命中了哪条规则
sudo nft add rule inet filter input meta nftrace set 1
sudo nft monitor trace
```

规则不生效时的排查顺序：`-v` 看计数是否在增长（没增长说明没匹配到）→ 检查规则顺序（前面是否有更宽的 ACCEPT / DROP）→
检查表和链的挂载点与优先级 → 用 `nft monitor trace` 或
[tcpdump](/0273_Tools_Networks_tcpdump) 确认包是否到达。

## 容器与防火墙的相互影响

  - Docker 会自己往 iptables 的 `nat` 表和 `DOCKER`
    链里写规则，发布端口（`-p 8080:80`）**会绕过 ufw 的
    INPUT 规则**，因为包走的是 FORWARD 链；要限制访问，需要把规则放在 `DOCKER-USER` 链；
  - Kubernetes 的 kube-proxy 在 iptables / IPVS
    模式下会生成大量规则，不要手动清空（`iptables
    -F`）；
  - 清空规则前一定先把默认策略改回 ACCEPT，否则远程会话会立刻断开；改规则时在远程机器上先用 `at` / `sleep &&
    iptables-restore` 设置一个**自动回滚**。

<!-- end list -->

``` bash
# 安全的远程改规则：先备份，再设 5 分钟后自动恢复，确认无误后取消回滚
sudo iptables-save > /root/rules.bak
echo 'iptables-restore < /root/rules.bak' | sudo at now + 5 minutes
# ... 修改规则并验证 ... 然后取消：atrm <job_id>
```

## 持久化

  - ufw：规则自动持久化；
  - iptables：`iptables-save > /etc/iptables/rules.v4`，配合
    `iptables-persistent` / `netfilter-persistent` 开机加载；
  - nftables：写到 `/etc/nftables.conf` 并 `systemctl enable nftables`；
  - firewalld：加 `--permanent` 后 `firewall-cmd --reload`。

不要混用多种前端管理同一台机器的规则：ufw、firewalld、手写 iptables/nft 会互相覆盖或叠加，排查时用 `nft list
ruleset` 看到的才是最终生效的完整规则。

## 相关文章

  - [Security 总览](0123_Security.md)
  - [nmap](0062_Tools_nmap.md)、[端口](0133_Tools_OS_Port.md)
  - [ss](0266_Tools_Networks_ss.md)
  - [系统加固](0290_Security_Hardening.md)
