-----

| Title     | Linux systemd Socket                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:32Z`                               |
| Updated @ | `2026-12-06T03:07:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/562) |

-----

# systemd socket 激活

**Socket 激活**：由 systemd 先监听端口（或 Unix socket），当第一个连接到来时才启动对应的服务，并把已打开的监听
socket
传给它。好处是**按需启动、并行启动、服务重启期间连接不丢**。`sshd.socket`、`cups.socket`、`docker.socket`
都使用它。基础见 [systemd 概念](0187_Linux_systemd.md)。

## 工作流程

``` mermaid
flowchart LR
    A["systemd 监听 .socket 定义的端口"] --> B["客户端连接到达"]
    B --> C["systemd 启动 .service 并传递 socket fd"]
    C --> D["服务从 fd 3 接管并 accept"]
    D --> E["之后的连接由服务直接处理"]
```

图中：监听和处理分离——systemd 持有 socket，因此服务崩溃或重启时，端口依旧在监听，新连接排队而不是被拒绝。

## 示例：一个 echo 服务

``` ini
# /etc/systemd/system/echo.socket
[Unit]
Description=Echo socket

[Socket]
ListenStream=127.0.0.1:7777
Accept=yes

[Install]
WantedBy=sockets.target
```

``` ini
# /etc/systemd/system/echo@.service
[Unit]
Description=Echo service per connection

[Service]
ExecStart=/bin/cat
StandardInput=socket
```

``` bash
sudo systemctl daemon-reload
sudo systemctl enable --now echo.socket
echo hi | nc 127.0.0.1 7777
systemctl list-sockets
```

## Accept 模式

| 设置              | 含义                                            | 服务 unit        |
| --------------- | --------------------------------------------- | -------------- |
| `Accept=no`（默认） | 把监听 socket 交给**一个**服务进程，由它自己 `accept`         | `foo.service`  |
| `Accept=yes`    | systemd `accept` 后为**每个连接**启动一个服务实例（类似 inetd） | `foo@.service` |

## 常用 \[Socket\] 指令

| 指令                          | 含义                  |
| --------------------------- | ------------------- |
| `ListenStream=`             | TCP 或 Unix 流 socket |
| `ListenDatagram=`           | UDP                 |
| `ListenFIFO=`               | 命名管道                |
| `SocketMode=` `SocketUser=` | Unix socket 权限      |
| `Backlog=`                  | 连接队列长度              |
| `MaxConnections=`           | Accept=yes 时最大并发    |
| `FreeBind=`                 | 允许绑定尚未配置的 IP        |

## 程序如何获取 socket

systemd 通过环境变量 `LISTEN_FDS`、`LISTEN_PID` 传递，从 fd **3** 开始：

``` python
import os, socket
assert os.environ.get("LISTEN_PID") == str(os.getpid())
n = int(os.environ["LISTEN_FDS"])
sock = socket.socket(fileno=3)       # SD_LISTEN_FDS_START
```

库函数：`sd_listen_fds()`（libsystemd）。

## 典型应用

  - **SSH**：`ssh.socket` 按需启动 sshd，节省资源。
  - **零停机重启**：重启服务时 socket 保持，连接排队，见
    [systemctl](0186_Tools_OS_systemctl.md)。
  - **加速开机**：不需要等服务启动完成，依赖它的服务先连 socket 即可。
  - 对应 Docker 的 `docker.socket`，见 [Docker
    基础](0295_Linux_Container_Docker.md)。

## 排错

``` bash
systemctl status echo.socket echo@*.service
journalctl -u echo.socket -u 'echo@*'
ss -lntp | grep 7777
```

注意：启用了 socket 激活后，需要 `systemctl stop xxx.socket` 才能真正停止服务，否则下一次连接会再次拉起。

## Reference

  - `man systemd.socket`
  - [systemd 官方 socket
    激活介绍](https://0pointer.de/blog/projects/socket-activation.html)
