-----

| Title     | Tools Remote autossh                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:22Z`                               |
| Updated @ | `2026-12-06T03:01:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/539) |

-----

# autossh

autossh 启动 ssh
并**监控连接状态**，一旦隧道断开就自动重连，常用于保持**反向隧道、端口转发、内网穿透**长期可用。端口转发原理见
[ssh 端口转发](0236_Tools_Remote_ssh_Forward.md)。

## 基本用法

``` bash
sudo apt install autossh
# 本地转发：本机 8080 → 远端 localhost:80，保持不断
autossh -M 0 -N -L 8080:localhost:80 user@host \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 -o ExitOnForwardFailure=yes
# 反向隧道：把内网机器 22 暴露到公网机器 2222 端口
autossh -M 0 -N -R 2222:localhost:22 user@public-host \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3
```

| 参数                     | 含义                                        |
| ---------------------- | ----------------------------------------- |
| `-M 0`                 | 关闭 autossh 自己的监控端口，改用 ssh 的 keepalive（推荐） |
| `-M port`              | 用 port 与 port+1 做回环探测                     |
| `-N`                   | 不执行远端命令，只做转发                              |
| `-f`                   | 后台运行                                      |
| `ServerAliveInterval`  | 每隔多少秒发心跳                                  |
| `ServerAliveCountMax`  | 连续几次无响应就断开（autossh 随后重启）                  |
| `ExitOnForwardFailure` | 转发端口建立失败就退出，避免"假在线"                       |

## 用 systemd 管理

``` ini
# /etc/systemd/system/reverse-ssh.service
[Unit]
Description=Reverse SSH tunnel
After=network-online.target
Wants=network-online.target

[Service]
User=tunnel
Environment=AUTOSSH_GATETIME=0
ExecStart=/usr/bin/autossh -M 0 -N -R 2222:localhost:22 \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -o ExitOnForwardFailure=yes -i /home/tunnel/.ssh/id_ed25519 relay@public-host
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

``` bash
sudo systemctl daemon-reload && sudo systemctl enable --now reverse-ssh
```

使用密钥登录是前提，见 [ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md)；unit 编写见 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## 工作原理

``` mermaid
flowchart TD
    A["autossh 启动 ssh 子进程"] --> B["ssh 保持隧道 并发送 keepalive"]
    B --> C{"心跳失败或 ssh 退出"}
    C -->|是| D["autossh 杀掉旧进程 等待后重启"]
    D --> B
    C -->|否| B
```

图中：autossh 本身是个"看门狗"，真正转发数据的仍然是 ssh；检测靠 `ServerAliveInterval`。

## 公网侧配置

反向隧道默认只监听公网机的 127.0.0.1。要让外部访问需在服务端 `sshd_config` 设置 `GatewayPorts
clientspecified`，并注意安全加固与防火墙。更稳定的替代：WireGuard，见
[WireGuard](0152_Tools_Networks_Proxy_Protocol_WireGuard.md)。

## Reference

  - `man autossh`
