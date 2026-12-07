-----

| Title     | Linux Cloud eBPFObs                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:26Z`                               |
| Updated @ | `2026-12-07T03:41:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/896) |

-----

# eBPF 可观测 Cilium 与 Pixie

传统观测需要**修改应用/注入 sidecar**。**eBPF**
在内核层**无侵入**采集网络与系统行为，代表项目：**Cilium/Hubble**（网络与安全可观测）、**Pixie**（K8s
应用观测，自动抓协议与调用栈）、**Parca/Pyroscope**（持续剖析）、**Beyla**（HTTP/gRPC
自动追踪）、**Tetragon**（运行时安全）。eBPF 基础见 [eBPF
原理](0421_Linux_Kernel_Trace_eBPF.md)。

## 为何用 eBPF

``` mermaid
flowchart LR
    A["应用 无需改代码 无 sidecar"] --> B["内核 eBPF 程序 挂在 kprobe uprobe tracepoint XDP tc socket"]
    B --> C["BPF map ring buffer 聚合 事件"]
    C --> D["用户态 agent 解析协议 HTTP gRPC DNS MySQL 关联 K8s 元数据 Pod Service"]
    D --> E["指标 链路 日志 流量图 Grafana Prometheus OTLP"]
```

图中：内核里**拦截 socket/系统调用/包**，用户态 agent 解析并**补充
Pod/命名空间/服务标签**，因此**对应用透明**、开销低、覆盖全节点；代价是需要较新内核、BTF，见
[BTF 与 CO-RE](0778_Linux_Kernel_BTFCORE.md)。

## Cilium 与 Hubble

**Cilium** 是 eBPF CNI（见 [容器网络模型 CNI](0771_Linux_Cloud_CNI.md)）：数据面替代
kube-proxy/iptables，实现 **L3–L7
NetworkPolicy**、负载均衡、加密（WireGuard/IPsec）；**Hubble**
是其可观测层。

``` bash
cilium status ; cilium connectivity test
cilium hubble enable --ui ; cilium hubble ui                          # 服务依赖图
hubble observe --pod default/web --follow                              # 实时流：谁访问谁、判决（FORWARDED/DROPPED）
hubble observe --verdict DROPPED --protocol http                       # 被策略拒绝的流量，定位 NetworkPolicy 问题
hubble observe --http-status 500 -o json | jq .
cilium monitor --type drop ; cilium bpf ct list global ; cilium endpoint list
```

| 能力              | 说明                                                                                                             |
| --------------- | -------------------------------------------------------------------------------------------------------------- |
| L3/L4 流日志       | 源/目的 Pod、端口、判决、DNS、HTTP 方法/路径/状态（L7 需策略启用解析）                                                                   |
| 指标              | `hubble_flows_processed_total`、HTTP 延迟直方图，对接 Prometheus，见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md) |
| 服务图             | Hubble UI 自动生成拓扑                                                                                               |
| 网络策略审计          | 可视化被拒流量，调策略                                                                                                    |
| 与 kube-proxy 替代 | `kubeProxyReplacement=true`（eBPF Service 负载均衡，规避 [conntrack 排查](0666_Linux_Perf_Conntrack.md) 的问题）             |

## Pixie

``` bash
px deploy                                                              # 部署到 K8s（需较新内核 ≥4.14）
px run px/cluster ; px run px/http_data ; px live px/service_stats     # 内置脚本（PxL，Python 风格）
```

  - 自动抓取 **HTTP/gRPC/MySQL/PostgreSQL/Redis/Kafka/DNS** 请求体（含 TLS
    明文：uprobe 挂 OpenSSL/Go TLS 库），无需代码改动。
  - **火焰图（持续剖析）**、服务拓扑、请求延迟分位。
  - 数据留在**集群边缘**（短期保留于内存），查询时汇总。

## 其他项目

| 项目                         | 用途                                                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Beyla**（Grafana）         | 零代码生成 OTel Trace/Metric（HTTP/gRPC），Go/Java/Python/Node 等，见 [OpenTelemetry](0894_Linux_Cloud_OTel.md)          |
| **Tetragon**               | 运行时安全：进程执行、文件、网络、系统调用审计与**阻断**，见 [Tracee 与 Falco](0684_Security_Falco.md)、[eBPF 安全](0920_Security_eBPFSec.md) |
| **Parca / Pyroscope eBPF** | 全系统持续剖析，见 [Pyroscope 持续剖析](0678_Linux_Perf_Pyroscope.md)                                                      |
| **Inspektor Gadget**       | 把 BCC/bpftrace 工具做成 kubectl 插件：`kubectl gadget trace tcp`，见 [BCC 工具集](0348_Tools_Trace_BCC.md)                |
| **Retina**、**Coroot**      | 网络/服务观测                                                                                                       |
| bpftrace/BCC               | 临时排查，见 [bpftrace 剖析实战](0679_Linux_Perf_bpftraceCases.md)                                                      |

## 限制与风险

| 点       | 说明                                                                                                  |
| ------- | --------------------------------------------------------------------------------------------------- |
| 内核要求    | 5.x+，BTF；托管 K8s 节点镜像版本不一                                                                            |
| 特权      | 需要 `CAP_BPF/SYS_ADMIN`，**agent 是高权限 DaemonSet**，要审计供应链，见 [Trivy 镜像扫描](0916_Linux_Security_Trivy.md) |
| 加密流量    | 通过 uprobe 钩 TLS 库（静态链接/新库版本可能失效）                                                                    |
| 协议解析    | 采样/截断，部分协议不支持；有隐私问题（请求体），需脱敏                                                                        |
| 开销      | 通常 1–5% CPU，热点探针（`tcp_sendmsg`、`read/write`）需控制                                                     |
| 版本兼容    | verifier 变化，见 [eBPF verifier](0782_Linux_Kernel_BPFVerifier.md)                                     |
| 不替代 APM | 业务语义（订单号、业务错误）仍需 SDK 埋点                                                                             |

## 选用建议

网络策略与流量可视化 → **Cilium/Hubble**；无侵入应用观测与排障 → **Pixie/Beyla**；性能剖析 →
**Parca/Pyroscope**；安全运行时 → **Tetragon/Falco**；整体仍以 **OTel + Prometheus
+ Loki/Tempo** 为统一出口。

## Reference

  - [Cilium](https://docs.cilium.io/)
  - [Pixie](https://docs.px.dev/)
  - [eBPF](https://ebpf.io/)
