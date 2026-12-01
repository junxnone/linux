-----

| Title     | Tools Remote ssh                                    |
| --------- | --------------------------------------------------- |
| Created @ | `2021-10-11T03:46:20Z`                              |
| Updated @ | `2026-12-01T07:54:57Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/linux/issues/11) |

-----

# ssh 远程管理工具

**SSH（Secure Shell）** 是在不安全网络上安全地**远程登录、执行命令、传输文件、转发端口**的协议，默认使用 TCP
**22** 端口。`ssh` 是客户端命令，`sshd` 是服务端守护进程，Linux 上常用的实现是 **OpenSSH**。

  - 一些 Linux OS 安装完后默认没有安装 `openssh-server`, 此时是不能通过 ssh 远程连接到机器的.

## 工作方式

``` mermaid
sequenceDiagram
    participant C as 客户端 ssh
    participant S as 服务端 sshd
    C->>S: TCP 连接 22 端口，交换协议版本
    S-->>C: 服务器主机公钥（首次连接需要确认指纹）
    C->>S: 密钥交换，协商会话密钥和加密算法
    Note over C,S: 此后通道全程加密
    C->>S: 用户认证（密码 或 公钥）
    S-->>C: 认证通过，打开会话（shell / 命令 / 文件传输 / 端口转发）
```

图中：

  - 先建立 TCP 连接并**协商加密参数**，之后的所有数据都在加密通道里传输；
  - 服务器向客户端出示**主机公钥**，客户端首次连接时会提示确认指纹，并记录到
    `~/.ssh/known_hosts`，之后若主机密钥变化会报警（防止中间人）；
  - 用户认证有**密码**和**公钥**两种主要方式，生产环境推荐只用公钥，见《[SSH
    Key](/0188_Tools_Remote_ssh_Key)》。

## Install `openssh-server`

    sudo apt install openssh-server

客户端（连接别的机器）一般自带 `openssh-client`；没有时：

``` bash
sudo apt install openssh-client
```

## UseCase

| Usecase | Cmd                         |
| ------- | --------------------------- |
| 查看状态    | `sudo systemctl status ssh` |
| 设置开机自启动 | `sudo systemctl enable ssh` |

补充命令：

| 用途           | 命令                                        |
| ------------ | ----------------------------------------- |
| 启动 / 停止 / 重启 | `sudo systemctl start\|stop\|restart ssh` |
| 修改配置后重载      | `sudo systemctl reload ssh`               |
| 登录           | `ssh user@host`、`ssh -p 2222 user@host`   |
| 执行单条命令       | `ssh user@host 'df -h'`                   |
| 查看服务端监听      | `sudo ss -tlnp \| grep :22`               |
| 放行防火墙        | `sudo ufw allow ssh`                      |

表中两列：「用途」，「命令」。服务名在 Ubuntu/Debian 上是 `ssh`，在 CentOS/RHEL 上是 `sshd`。

## 配置文件

| 文件                                    | 作用                                                           |
| ------------------------------------- | ------------------------------------------------------------ |
| `/etc/ssh/sshd_config`                | 服务端配置：端口、认证方式、允许的用户等                                         |
| `/etc/ssh/ssh_config`、`~/.ssh/config` | 客户端配置：别名、跳板机、默认用户，见《[SSH 配置](/0235_Tools_Remote_ssh_Config)》 |
| `~/.ssh/authorized_keys`              | 服务端允许登录的公钥列表                                                 |
| `~/.ssh/known_hosts`                  | 客户端记录的服务器主机公钥                                                |

表中两列：「文件」，「作用」。

## 常用功能

  - **密钥登录**：免密、更安全，见《[SSH Key](/0188_Tools_Remote_ssh_Key)》；
  - **配置别名与跳板机**：见《[SSH 配置](/0235_Tools_Remote_ssh_Config)》；
  - **端口转发 / 隧道**：本地、远程、动态转发，见《[SSH
    转发](/0236_Tools_Remote_ssh_Forward)》；
  - **文件传输**：`scp`、`sftp`、`rsync -e
    ssh`，见《[sftp](/0239_Tools_Remote_sftp)》。

## 安全加固建议

``` text
# /etc/ssh/sshd_config
PermitRootLogin no              # 禁止 root 直接登录
PasswordAuthentication no       # 只允许密钥登录（先确认密钥可用再关闭密码）
PubkeyAuthentication yes
AllowUsers alice bob            # 只允许指定用户
MaxAuthTries 3
```

改完用 `sudo sshd -t` 检查语法，再 `sudo systemctl reload
ssh`。同时建议：改默认端口只能减少扫描噪声、不是真正的安全措施；配合防火墙限制来源
IP、`fail2ban` 封禁暴力破解。

## 排查连不上

``` bash
ssh -vvv user@host                       # 客户端详细日志，看卡在哪一步
nc -zv host 22                           # 端口通不通
sudo systemctl status ssh                # 服务是否运行
sudo journalctl -u ssh -n 50             # 服务端日志（认证失败原因）
sudo ss -tlnp | grep :22                 # 是否在监听
```

| 现象                              | 常见原因                                                                   |
| ------------------------------- | ---------------------------------------------------------------------- |
| `Connection refused`            | sshd 没安装 / 没启动 / 端口不对 / 防火墙拒绝                                          |
| `Connection timed out`          | 网络不通、防火墙丢包、IP 错误                                                       |
| `Permission denied (publickey)` | 公钥没放进 `authorized_keys`、权限不对（`~/.ssh` 700，`authorized_keys` 600）、用户名错误 |
| `Host key verification failed`  | 服务器重装后主机密钥变了，用 `ssh-keygen -R host` 清除旧记录                              |
| 登录很慢                            | 服务端反向解析 DNS（`UseDNS no`）或 GSSAPI 认证                                    |
| 连接过载时登录超时                       | 系统内存 / CPU 过载，见《[系统过载无法 ssh 连接](/0132_Ubuntu_Issues_sshd)》             |

表中两列：「现象」，「常见原因」。长时间连接易断开的问题见《[ssh
连接不稳定](/0100_Tools_Remote_ssh_WorkUnStable)》。

## Reference

  - [OpenSSH](https://www.openssh.com/)
  - `man ssh`、`man sshd_config`
