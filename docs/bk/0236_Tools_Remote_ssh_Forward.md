-----

| Title     | Tools Remote ssh Forward                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:17Z`                               |
| Updated @ | `2026-12-01T08:16:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/236) |

-----

# ssh 端口转发

ssh 不仅能登录，还能建立**加密隧道**，把一个端口的流量通过 ssh
连接转发到另一处。常见用途：访问内网服务、安全地暴露本地服务、临时翻越防火墙限制。主要有三种：本地转发（`-L`）、远程转发（`-R`）、动态转发（`-D`）。

## 三种转发对比

| 类型   | 选项   | 方向                          | 典型场景                |
| ---- | ---- | --------------------------- | ------------------- |
| 本地转发 | `-L` | 本机端口 → 经 ssh → 远端可访问的目标     | 在本机访问内网的数据库、Web     |
| 远程转发 | `-R` | 远端端口 → 经 ssh → 本机可访问的目标     | 让外网服务器访问你本地的服务      |
| 动态转发 | `-D` | 本机 SOCKS5 代理 → 经 ssh → 任意目标 | 把 ssh 当作 SOCKS 代理上网 |

## 本地转发 -L

语法：`ssh -L [bind:]本地端口:目标主机:目标端口 ssh服务器`

``` bash
ssh -L 8080:intranet.web:80 user@jump
# 之后访问 http://localhost:8080 ，实际由 jump 去访问 intranet.web:80

ssh -L 5433:db.internal:5432 user@bastion -N
psql -h 127.0.0.1 -p 5433 mydb
```

``` mermaid
flowchart LR
    A["浏览器 localhost:8080"] --> B["本机 ssh 客户端"]
    B -- 加密隧道 --> C["ssh 服务器 jump"]
    C --> D["intranet.web:80"]
```

图中：

  - 本机监听 8080，收到连接后把数据经 ssh 隧道交给 jump，再由 jump 连接 `intranet.web:80`。
  - 目标地址是**从 jump 的视角**解析和访问的，所以 `intranet.web` 可以是只有 jump
    能访问的内网地址，`localhost` 则指 jump 自己。
  - 隧道内加密，隧道之外（jump 到目标）是否加密取决于具体协议。

## 远程转发 -R

语法：`ssh -R [bind:]远端端口:目标主机:目标端口 ssh服务器`

``` bash
ssh -R 9000:localhost:3000 user@public-server
# 在 public-server 上访问 localhost:9000 → 经隧道到达你本机的 3000 端口
```

``` mermaid
flowchart LR
    A["外部用户 访问 public:9000"] --> B["public-server 的 sshd"]
    B -- 加密隧道 --> C["本机 ssh 客户端"]
    C --> D["本机 localhost:3000"]
```

图中：

  - 这是"反向"的：监听发生在**远端服务器**上，流量回到本机。
  - 用途：在没有公网 IP 的机器上临时对外暴露一个服务（演示、调试 Webhook）、从外部访问 NAT 后的机器的
    ssh（`-R 2222:localhost:22`）。
  - 默认远端只监听 127.0.0.1；要对外开放，服务端需设置 `GatewayPorts yes`，并注意安全风险。

## 动态转发 -D（SOCKS 代理）

``` bash
ssh -D 1080 -N user@server
```

  - 本机 1080 端口成为 SOCKS5 代理，应用选择 SOCKS 代理指向 `127.0.0.1:1080`，所有流量经 server
    出去。
  - 浏览器、`curl --socks5-hostname 127.0.0.1:1080
    https://example.com`、[proxychains](0140_Tools_Networks_Proxy_proxychains.md)
    都可使用。
  - 更多代理方案见 [代理总览](0080_Tools_Networks_Proxy.md)。

## 常用辅助选项

| 选项                            | 含义                               |
| ----------------------------- | -------------------------------- |
| `-N`                          | 只转发，不执行远程命令（不打开 Shell）           |
| `-f`                          | 认证后转入后台运行                        |
| `-T`                          | 不分配终端                            |
| `-g`                          | 允许其他机器连接本机的转发端口（默认只监听 127.0.0.1） |
| `-o ExitOnForwardFailure=yes` | 转发端口绑定失败时退出，便于脚本检测               |
| `-o ServerAliveInterval=30`   | 保活，防止隧道被断开                       |
| `-L 0.0.0.0:8080:...`         | 显式指定监听地址                         |

``` bash
ssh -fN -L 8080:intranet.web:80 jump                 # 后台持续运行
ss -ltnp | grep 8080                                  # 检查监听，见 ss 文章
pkill -f 'ssh -fN -L 8080'                            # 关闭
```

写入配置文件，随 `ssh jump` 自动建立，见 [ssh config
与跳板机](0235_Tools_Remote_ssh_Config.md)：

``` text
Host jump
    HostName jump.example.com
    LocalForward 8080 intranet.web:80
    RemoteForward 9000 localhost:3000
    DynamicForward 1080
```

## 服务端限制

`/etc/ssh/sshd_config` 中的相关设置：

| 设置                                       | 作用            |
| ---------------------------------------- | ------------- |
| `AllowTcpForwarding yes/no/local/remote` | 是否允许转发        |
| `GatewayPorts no/yes/clientspecified`    | 远程转发是否绑定到所有接口 |
| `PermitOpen host:port`                   | 限定允许转发的目标     |

禁用转发可能导致 `channel open failed: administratively prohibited`。

## 安全注意

1.  转发的端口谁能访问？默认只有本机；用 `-g`/`GatewayPorts` 开放前评估风险。
2.  远程转发会在服务器上开一个入口，可能被他人利用，使用后及时关闭。
3.  企业环境中端口转发常受策略约束，使用前确认合规。

## 常见问题

1.  **`bind: Address already in use`**：本地端口被占用，换端口或 `ss -ltnp` 查占用进程。
2.  **转发后访问失败**：目标主机名从 ssh 服务器视角解析，确认 jump 能访问目标，可在 jump 上 `curl`/`nc`
    测试。
3.  **隧道自行断开**：开启保活，或使用 `autossh` 自动重连，见 [ssh
    连接不稳定](0100_Tools_Remote_ssh_WorkUnStable.md)。
4.  **远程端口只能本机访问**：服务端未开 `GatewayPorts`。
5.  **想转发 UDP**：ssh 只转发 TCP，UDP 需借助 `socat` 等转换。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议（SSH 与远程）」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [ssh](0011_Tools_Remote_ssh.md)
  - [端口](0133_Tools_OS_Port.md)
  - [ssh config 与跳板机](0235_Tools_Remote_ssh_Config.md)
