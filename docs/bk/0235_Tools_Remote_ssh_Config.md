-----

| Title     | Tools Remote ssh Config                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:11Z`                               |
| Updated @ | `2026-12-01T08:16:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/235) |

-----

# ssh config 与跳板机

每次登录都敲 `ssh -p 2222 -i ~/.ssh/id_work alice@build.example.com` 很烦。把这些写进
`~/.ssh/config`，以后只需 `ssh build`。配置文件还支持跳板机（ProxyJump）、连接复用和保活。密钥相关见
[ssh 密钥](0188_Tools_Remote_ssh_Key.md)。

## 配置文件位置

| 文件                     | 作用                                                    |
| ---------------------- | ----------------------------------------------------- |
| `~/.ssh/config`        | 用户配置，权限应为 `600`                                       |
| `/etc/ssh/ssh_config`  | 系统全局客户端配置                                             |
| `/etc/ssh/sshd_config` | 服务端配置（不同于客户端），见 [sshd 问题](0132_Ubuntu_Issues_sshd.md) |

## 基本写法

``` text
Host build
    HostName build.example.com
    User alice
    Port 2222
    IdentityFile ~/.ssh/id_work
    IdentitiesOnly yes

Host *
    ServerAliveInterval 30
    ServerAliveCountMax 3
    AddKeysToAgent yes
```

之后：

``` bash
ssh build                  # 等价于 ssh -p 2222 -i ~/.ssh/id_work alice@build.example.com
scp file build:/tmp/       # scp、rsync、git 同样适用，见 scp 与 rsync 文章
rsync -av dir/ build:dir/
```

常用配置项：

| 配置项                              | 含义                                                                       |
| -------------------------------- | ------------------------------------------------------------------------ |
| `Host`                           | 别名或匹配模式（支持 `*`、`?`、`!`）                                                  |
| `HostName`                       | 真实主机名或 IP                                                                |
| `User` / `Port`                  | 用户名 / 端口                                                                 |
| `IdentityFile`                   | 使用的私钥                                                                    |
| `IdentitiesOnly yes`             | 只使用上面指定的密钥，避免 agent 里密钥太多导致被拒绝                                           |
| `ServerAliveInterval`            | 每隔 N 秒发送保活包，缓解连接不稳定，见 [ssh 连接不稳定](0100_Tools_Remote_ssh_WorkUnStable.md) |
| `ForwardAgent`                   | 转发 ssh-agent（仅对可信主机开启）                                                   |
| `StrictHostKeyChecking`          | 主机密钥检查策略                                                                 |
| `ProxyJump`                      | 通过跳板机连接                                                                  |
| `LocalForward` / `RemoteForward` | 端口转发，见 [ssh 端口转发](0236_Tools_Remote_ssh_Forward.md)                      |

**匹配规则：按文件顺序，先匹配到的值生效**。所以把具体的 `Host` 放在前面，`Host *` 的通用配置放最后。

## 跳板机（Bastion / Jump Host）

内网服务器常不能直接访问，需要先登录跳板机再跳到目标。

``` mermaid
flowchart LR
    A[本机] -->|ssh| J[跳板机 jump.example.com]
    J -->|内网| T[目标服务器 10.0.0.5]
```

图中：

  - 本机只能访问跳板机；跳板机能访问内网的目标服务器。
  - 使用 `ProxyJump` 后，ssh 会通过跳板机建立到目标的连接，**私钥始终留在本机**，不需要把密钥放到跳板机上。

<!-- end list -->

``` bash
ssh -J alice@jump.example.com bob@10.0.0.5        # 命令行一次性使用
ssh -J jump1,jump2 target                          # 多级跳板
```

配置文件写法：

``` text
Host jump
    HostName jump.example.com
    User alice

Host internal
    HostName 10.0.0.5
    User bob
    ProxyJump jump
```

然后 `ssh internal` 即可；`scp`、`rsync -e ssh` 同样会走跳板机。

旧写法 `ProxyCommand ssh -W %h:%p jump` 也可用，但 `ProxyJump`（OpenSSH 7.3+）更简洁。

## 连接复用

频繁连接同一台主机时，复用已建立的 TCP 连接，后续连接瞬间完成：

``` text
Host *
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
```

其中：

  - `ControlMaster auto`：第一次连接建立主连接，后续自动复用。
  - `ControlPath`：控制套接字路径，`%r`（用户）`%h`（主机）`%p`（端口）。
  - `ControlPersist 10m`：最后一个会话关闭后主连接再保持 10 分钟。

查看/关闭：`ssh -O check build`、`ssh -O exit build`。

## 其他实用配置

``` text
Host github.com
    User git
    IdentityFile ~/.ssh/id_github

Host *.example.com
    User alice
    IdentityFile ~/.ssh/id_work

Match host 10.0.* user bob
    ProxyJump jump
```

``` bash
ssh -F /path/to/config host      # 使用指定配置文件
ssh -G build                     # 打印对 build 最终生效的全部配置（调试利器）
ssh -v build                     # 查看连接细节
```

## 安全建议

1.  `~/.ssh/config` 权限设为 `600`，`~/.ssh` 为 `700`，见
    [权限](0184_Linux_Permission.md)。
2.  `ForwardAgent` 只对可信主机开启；跳板机优先用 `ProxyJump`，而不是转发 agent。
3.  不要在配置里关闭 `StrictHostKeyChecking`，除非是一次性的实验环境。
4.  为不同用途使用不同密钥，用 `IdentitiesOnly yes` 防止密钥串用。

## 常见问题

1.  **`Bad owner or permissions on ~/.ssh/config`**：权限过宽，`chmod 600`。
2.  **配置没生效**：用 `ssh -G host` 检查；是否被前面更早匹配的 `Host` 段覆盖。
3.  **`Too many authentication failures`**：agent 里密钥过多，设置
    `IdentitiesOnly yes`。
4.  **跳板机上无 Shell 权限**：`ProxyJump` 只需要它允许 TCP 转发，不需要 Shell。
5.  **主机密钥变更警告**：确认确实是服务器重装后，再 `ssh-keygen -R host`。

## 所属系列

本文属于 xwiki [网络
RoadMap](https://junxnone.github.io/xwiki/#/0569_Network_RoadMap) 的「5
应用层协议（SSH 与远程）」章节，同系列的其他文章和规划见该 RoadMap。

## 相关文章

  - [ssh](0011_Tools_Remote_ssh.md)、[ssh
    密钥](0188_Tools_Remote_ssh_Key.md)
  - [scp](0010_Tools_Remote_scp.md)、[rsync](0044_Tools_Remote_rsync.md)
  - [ssh 端口转发](0236_Tools_Remote_ssh_Forward.md)
