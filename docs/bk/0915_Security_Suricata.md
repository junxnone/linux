-----

| Title     | Security Suricata                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:09Z`                               |
| Updated @ | `2026-12-07T03:27:09Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/915) |

-----

# Suricata

**Suricata**
是高性能开源**网络入侵检测/防御系统（NIDS/NIPS）与网络安全监控（NSM）引擎**：**多线程**，规则匹配（兼容
Snort 规则）、**协议解析（HTTP/TLS/DNS/SMB…）**、**文件提取**、**JA3/JA4 指纹**、**EVE JSON
日志**。

## 模式

``` mermaid
flowchart LR
    A["网络流量 SPAN 镜像口 tap 或 inline"] --> B["捕获 AF_PACKET AF_XDP NFQUEUE PF_RING"]
    B --> C["解码 流跟踪 重组 应用层解析"]
    C --> D["检测引擎 规则 Aho-Corasick 多模匹配 IP 信誉"]
    D --> E["输出 eve.json fast.log 文件 PCAP"]
    D -->|IPS 模式| F["drop 丢弃 reject"]
```

图中：**IDS** 旁路镜像只告警；**IPS** 串接（NFQUEUE/AF\_PACKET inline）可丢包。捕获高速流量用 [XDP
入门](0665_Linux_Perf_XDP.md)/AF\_XDP、RSS 多队列，见 [网卡多队列 RSS RPS
RFS](0663_Linux_Perf_NICQueues.md)。

## 安装与运行

``` bash
sudo add-apt-repository ppa:oisf/suricata-stable ; sudo apt install suricata ; sudo suricata-update              # 拉取 ET Open 规则
sudo suricata -T -c /etc/suricata/suricata.yaml -v                                  # 配置测试
sudo suricata -c /etc/suricata/suricata.yaml -i eth0                                # IDS 实时
sudo suricata -r capture.pcap -l ./out                                              # 离线分析 pcap
tail -f /var/log/suricata/fast.log ; jq 'select(.event_type=="alert")' /var/log/suricata/eve.json
sudo suricata-update list-sources ; sudo suricata-update enable-source oisf/trafficid ; sudo kill -USR2 $(pidof suricata)    # 热重载规则
sudo iptables -I FORWARD -j NFQUEUE --queue-bypass ; sudo suricata -q 0                                                      # IPS（NFQUEUE）
```

## 规则

``` text
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"ET Possible curl download"; flow:established,to_server;
  http.user_agent; content:"curl/"; startswith; classtype:policy-violation; sid:1000001; rev:1;)
alert tls any any -> any any (msg:"Bad JA3"; ja3.hash; content:"e7d705a3286e19ea42f587b344ee6865"; sid:1000002;)
alert dns any any -> any any (msg:"Suspicious TLD"; dns.query; content:".xyz"; endswith; sid:1000003;)
```

规则结构：`动作 协议 源 端口 -> 目的 端口 (选项)`；动作 `alert/drop/reject/pass`；关键字
`content`、`pcre`、`flow`、`http.*`、`tls.*`、`threshold`。规则集：**ET
Open/Pro**、Snort Community、自定义。

## 配置要点

| 项                   | 说明                                                                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `HOME_NET`          | 内网网段，规则里的 `$HOME_NET`                                                                                                                                   |
| `af-packet`         | 多线程 + `cluster-type: cluster_flow`（同流同线程）、`tpacket-v3`、`threads: auto`                                                                                  |
| 网卡                  | 关闭 GRO/LRO/TSO（否则看到超大包破坏检测）：`ethtool -K eth0 gro off lro off`，见 [TSO GSO GRO 卸载](0664_Linux_Perf_Offload.md)                                            |
| `stream.reassembly` | 内存上限                                                                                                                                                    |
| EVE JSON            | `alert/http/dns/tls/flow/fileinfo/anomaly` 事件，送 ELK/Loki/Wazuh，见 [集中日志 Loki 与 ELK](0588_Tools_OS_LogCentral.md)、[OSSEC 与 Wazuh](0914_Security_Wazuh.md) |
| TLS 加密流量            | 只能看元数据（SNI、证书、JA3）；除非解密                                                                                                                                 |

## 实践

1.  先 **IDS 旁路**，观察误报，再考虑 IPS。
2.  定期 `suricata-update`；抑制噪声规则（`disable.conf`、`threshold.config`）。
3.  性能：CPU 绑核（见 [isolcpus 与 CPU
    隔离](0645_Linux_Perf_isolcpus.md)）、足够内存、规则裁剪。
4.  与 Zeek 互补（Zeek 偏协议日志与脚本），**Security Onion** 集成方案。
5.  对比主机侧 [OSSEC 与 Wazuh](0914_Security_Wazuh.md)：Suricata 看**网络**，Wazuh
    看**主机**。

## Reference

  - [Suricata 文档](https://docs.suricata.io/)
