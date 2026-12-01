-----

| Title     | Tools Networks Proxy Security XTLS                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-26T10:17:46Z`                               |
| Updated @ | `2026-12-01T08:04:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/162) |

-----

# XTLS

XTLS 是 Xray 提出的一项针对 **"TLS 内再跑 TLS"** 的优化。常见的用法是 `VLESS + TLS`：用户访问的
HTTPS 网站本身就是 TLS 加密的数据，再被代理的 TLS 包一层，等于同样的数据加密了**两次**——既浪费 CPU，又因为"外层
TLS 里面的内容也是 TLS"而留下可被分析的特征。XTLS 的做法是：对已经是 TLS
的内层数据，**不再重复加密**，而是把它直接拷贝到外层连接上。目前使用的方案叫
**XTLS Vision**，对应 VLESS 的 `flow: "xtls-rprx-vision"`。它只与
[VLESS](0143_Tools_Networks_Proxy_Protocol_VLESS) 配合使用。整体介绍见
[Proxy](0080_Tools_Networks_Proxy)。

## 工作方式

下图对比"普通 TLS 代理"和"XTLS Vision"对内层 TLS 数据的处理：

``` mermaid
flowchart LR
    subgraph normal["普通: VLESS + TLS"]
        A1["应用 TLS 数据 (已加密)"] --> E1["外层 TLS 再加密一次"] --> W1["网络"]
    end
    subgraph vision["XTLS Vision"]
        A2["应用 TLS 数据 (已加密)"] --> D2["握手阶段加随机填充<br/>握手后直接拷贝 (不再加密)"] --> W2["网络"]
    end
```

图中：

  - **左边（普通方式）**：内层的 TLS 数据到达代理后，又被外层 TLS 整体加密，等于"加密 × 2"；
  - **右边（Vision）**：对**内层 TLS 握手阶段**的数据包加入**随机填充**，抹平握手包的长度特征；握手完成后，内层
    TLS 1.3 数据本身已经加密，**直接拷贝**到连接上，不再做第二次加密；
  - 关键结论：既减少了加密开销（官方称在合适的搭配下性能明显提升），又针对"TLS in TLS"的握手特征做了处理。

## 使用条件

XTLS 只在以下搭配下可用：

  - **TCP（RAW）+ TLS 或 REALITY**：此时如果内层传输的是 TLS 1.3，就会在底层直接拷贝加密后的数据；
  - **VLESS Encryption**：没有底层传输限制，若底层不支持直接拷贝则只"穿透 Encryption"。

另外：

  - 流控取值 `xtls-rprx-vision` 是目前的推荐写法，早期的
    `xtls-rprx-direct`、`xtls-rprx-splice` 等已经不再使用；
  - 只在**内层是 TLS 1.3** 的流量上才会直接拷贝（普通 HTTPS 访问大多满足）；内层不是 TLS 的流量（如明文
    HTTP）仍按正常方式处理；
  - 与 mKCP、WebSocket、gRPC 等传输**不能**搭配 `flow`，且**不能与 Mux 同用**（服务端和客户端都要开启
    `flow` 并保持一致）。

## 配置

服务端和客户端分别在 VLESS 用户处设置 `flow`：

``` json
{
  "inbounds": [{
    "protocol": "vless",
    "settings": {
      "clients": [{ "id": "5783a3e7-e373-51cd-8642-c83782b807c5", "flow": "xtls-rprx-vision" }],
      "decryption": "none"
    },
    "streamSettings": { "network": "tcp", "security": "reality" }
  }]
}
```

其中：

  - `flow`：流控模式；留空或不写表示普通 TLS 代理，`xtls-rprx-vision` 表示启用
    Vision；客户端的出站用户也要写同样的 `flow`；
  - `security`：可以是 `tls` 或 `reality`；
  - 其余字段见 VLESS、TLS、REALITY 文章。

## 优缺点

| 优点                       | 缺点                               |
| ------------------------ | -------------------------------- |
| 避免重复加密，CPU 占用和延迟更低       | 仅 Xray 支持，v2fly 的 v2ray-core 没有  |
| 针对"TLS in TLS"握手特征做了填充处理 | 只能配 VLESS，并且限于 TCP + TLS/REALITY |
| 与 REALITY 组合是目前主流的搭配之一   | 要求内层是 TLS 1.3 才能直接拷贝，收益取决于访问内容   |
| 配置只需一个 `flow` 字段         | 实现与文档演进快，需要两端版本匹配                |

表中左边是优点，右边是缺点。

## 为什么能省 CPU：Vision 流控

"TLS 内再跑 TLS"（访问 HTTPS 网站，再被代理的 TLS 包一层）会**重复加密**：内层 TLS 数据已经是密文，外层 TLS
又加密一次，浪费 CPU 且有明显的流量特征。XTLS 的做法是：**TLS 握手阶段正常进行，握手结束后识别出内层已经是 TLS
的应用数据，就让这部分数据"直通"，不再由外层重复加密**。

``` mermaid
flowchart LR
    A["内层 TLS 握手 (访问 HTTPS 站点)"] -->|"外层 TLS 正常加密<br/>(握手阶段需要伪装)"| B["握手完成"]
    B --> C["内层应用数据<br/>已是 TLS 密文"]
    C -->|"XTLS Vision：直接转发，不再套一层加密"| D["目标服务器"]
```

图中：

  - 握手阶段要经过外层 TLS，以便流量外观与普通 HTTPS 一致；
  - 握手结束后，内层数据本身就是密文，Vision 识别后跳过外层再加密，**CPU 开销下降**；
  - Vision 还会对握手阶段的包做**填充**，避免包长度形成独特特征。

## 使用方式

``` json
{
  "protocol": "vless",
  "settings": {
    "clients": [{ "id": "<UUID>", "flow": "xtls-rprx-vision" }]
  },
  "streamSettings": { "network": "tcp", "security": "tls" }
}
```

要点：

  - 目前推荐使用的是 **`xtls-rprx-vision`**；早期的
    `xtls-rprx-direct`、`xtls-rprx-splice` 等流控已不推荐；
  - **只能配合 VLESS + TCP**（外层是 TLS 或 REALITY）使用，不能用于 WebSocket、gRPC、mKCP
    等传输；
  - **客户端和服务端的 `flow` 必须一致**，否则连接建立后无法传输；
  - 与 **Mux** 不兼容，使用 Vision 时不要开 Mux；
  - 外层安全层可以是 `tls` 或
    [Reality](/0163_Tools_Networks_Proxy_Security_Reality)，两者的伪装方式不同。

## 常见问题

| 现象          | 常见原因                                    |
| ----------- | --------------------------------------- |
| 连接建立但没数据    | 两端 `flow` 不一致，或使用了不支持的传输（如 WebSocket）   |
| 报 flow 相关错误 | 外层不是 TLS / REALITY；使用了 Mux              |
| 速度没有明显提升    | 内层不是 TLS（如访问纯 HTTP），无从"直通"；瓶颈在网络而不在 CPU |
| 更新后不通       | 客户端和服务端的内核版本差异大，Vision 的实现细节有变化，两端同步升级  |

表中第一列是现象，第二列是常见原因。

## 安全上的取舍

XTLS 通过"直通"换取性能，但**内层数据的保护完全依赖内层 TLS**；如果内层是明文（HTTP），Vision
不能直通，仍走外层加密，所以可以放心使用。是否使用 Vision 取决于对 CPU
开销的敏感度；在服务器 CPU 较弱、带宽较高时收益最明显。TLS 本身的握手与加密细节见
[TLS](/0161_Tools_Networks_Proxy_Security_TLS) 和 [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的安全章节。

## Reference

  - [XTLS - Xray
    文档](https://github.com/XTLS/Xray-docs-next/blob/main/docs/config/features/xtls.md)
  - [VLESS 入站 - Xray
    文档](https://github.com/XTLS/Xray-docs-next/blob/main/docs/config/inbounds/vless.md)
  - [Xray-core](https://github.com/XTLS/Xray-core)
