-----

| Title     | Tools Remote ssh Key                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:20Z`                               |
| Updated @ | `2026-12-01T08:04:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/188) |

-----

# ssh 密钥

使用公钥认证可以免密码登录，并且比密码更安全：私钥始终留在本机，服务器只保存公钥。

## 原理

下图展示公钥认证的握手过程。

``` mermaid
sequenceDiagram
    participant C as 客户端（私钥）
    participant S as 服务器（authorized_keys 中的公钥）
    C->>S: 1. 声明要用的公钥
    S->>S: 2. 在 authorized_keys 中查找
    S->>C: 3. 发送随机挑战
    C->>S: 4. 用私钥对挑战签名
    S->>S: 5. 用公钥验证签名
    S-->>C: 6. 验证通过，登录
```

图中：

  - 左列为客户端，持有私钥 `~/.ssh/id_ed25519`；右列为服务器，保存公钥于
    `~/.ssh/authorized_keys`。
  - 步骤 1–2：服务器先确认这把公钥是否被授权。
  - 步骤 3–5：私钥不会在网络上传输，只传签名；服务器用公钥验证签名即可证明客户端拥有私钥。
  - 关键结论：**私钥泄露等于身份泄露**，必须保护好，并建议设置 passphrase。

## 生成密钥

``` bash
ssh-keygen -t ed25519 -C "alice@laptop"      # 推荐
ssh-keygen -t rsa -b 4096 -C "alice@laptop"  # 兼容旧系统
```

  - 默认保存到 `~/.ssh/id_ed25519`（私钥）和 `~/.ssh/id_ed25519.pub`（公钥）。
  - 提示 passphrase 时建议设置，用于加密私钥文件。
  - `-f ~/.ssh/id_work` 可指定文件名，便于为不同用途使用不同密钥。

## 部署公钥

``` bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host   # 推荐
# 手动方式
cat ~/.ssh/id_ed25519.pub | ssh user@host 'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

之后直接 `ssh user@host`，不再需要输入账户密码（若设置了 passphrase，则输入的是 passphrase）。

## 权限要求

sshd 默认启用 `StrictModes`，权限不对会**静默忽略**密钥：

| 路径                       | 权限                        |
| ------------------------ | ------------------------- |
| `~`（家目录）                 | 不可被组和其他人写，如 `755` 或 `700` |
| `~/.ssh`                 | `700`                     |
| `~/.ssh/authorized_keys` | `600`（或 `644`）            |
| 私钥 `~/.ssh/id_*`         | `600`（客户端也会拒绝过宽权限）        |

## ssh-agent

每次连接都输入 passphrase 很烦，可用 ssh-agent 缓存解密后的私钥：

``` bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
ssh-add -l                 # 查看已加载密钥
ssh -A user@jump           # 转发 agent（只对可信跳板机使用）
```

## 关闭密码登录（可选加固）

确认密钥登录可用后，在服务器 `/etc/ssh/sshd_config` 中设置：

``` text
PasswordAuthentication no
PubkeyAuthentication yes
PermitRootLogin prohibit-password
```

然后 `sudo systemctl reload ssh`（RedHat 系为
`sshd`）。**修改前保持一个已登录的会话**，避免锁死自己。

## 排错

``` bash
ssh -vvv user@host                     # 客户端详细日志
sudo journalctl -u ssh -e              # 服务端日志（或 /var/log/auth.log）
```

常见原因：权限不对、公钥被粘贴成多行、`authorized_keys` 属主不是该用户、服务器未启用
`PubkeyAuthentication`、SELinux 上下文错误（`restorecon -R ~/.ssh`）。

## 相关文章

  - [ssh](0011_Tools_Remote_ssh.md)
  - [ssh 连接不稳定](0100_Tools_Remote_ssh_WorkUnStable.md)
  - [sshd 问题](0132_Ubuntu_Issues_sshd.md)
  - [scp](0010_Tools_Remote_scp.md)、[rsync](0044_Tools_Remote_rsync.md)
  - [权限](0184_Linux_Permission.md)

## 密钥类型怎么选

| 类型          | 生成命令                         | 特点                                   |
| ----------- | ---------------------------- | ------------------------------------ |
| Ed25519（推荐） | `ssh-keygen -t ed25519`      | 密钥短、签名快、安全性好；OpenSSH 6.5（2014）起支持    |
| RSA         | `ssh-keygen -t rsa -b 4096`  | 兼容性最好，旧系统和设备仍可使用；建议至少 3072 位，常用 4096 |
| ECDSA       | `ssh-keygen -t ecdsa -b 521` | 比 RSA 短，但实现依赖的曲线参数有争议，较少推荐           |
| DSA         | —                            | 已被废弃，新版 OpenSSH 默认禁用，不要使用            |

表中三列：类型、生成命令、特点。生成时**建议设置口令（passphrase）**，这样私钥文件泄露也不能直接使用，配合
[ssh-agent](#ssh-agent) 避免每次输入。

## authorized\_keys 的选项

服务端 `~/.ssh/authorized_keys` 每行是一个公钥，行首可以加**选项限制这把钥匙能做什么**：

``` text
from="10.0.0.0/8",no-port-forwarding,no-agent-forwarding,command="/usr/local/bin/backup.sh" ssh-ed25519 AAAA... backup@host
```

| 选项                    | 作用                                |
| --------------------- | --------------------------------- |
| `from="地址模式"`         | 只允许来自指定地址 / 网段的连接使用这把钥匙           |
| `command="命令"`        | 用这把钥匙登录时**只能执行指定命令**（用于自动备份、受限账号） |
| `no-port-forwarding`  | 禁止端口转发                            |
| `no-agent-forwarding` | 禁止转发 agent                        |
| `no-pty`              | 不分配终端                             |
| `restrict`            | 一次性禁用所有高级功能（新版 OpenSSH），再按需开启     |

表中第一列是选项，第二列是作用。自动化任务用的密钥应当尽量收紧权限，避免被盗用后能做任意事情。

## 多个密钥与 IdentitiesOnly

有多把密钥时，`ssh` 会依次尝试所有已知的密钥，尝试次数过多会触发服务端 `MaxAuthTries` 限制而被拒绝。在
`~/.ssh/config` 里指定每个主机用哪把：

``` text
Host github.com
    IdentityFile ~/.ssh/id_ed25519_github
    IdentitiesOnly yes          # 只用 IdentityFile 指定的钥匙，不去试 agent 里的其他钥匙
```

配置文件详见 [SSH 配置](/0235_Tools_Remote_ssh_Config)。

## 安全注意

  - **私钥不要共享，不要提交到代码库**；一台机器一把密钥，便于单独撤销；
  - **agent 转发（`ssh -A`）要谨慎**：登录的远端机器上的 root 用户可以借用你的 agent
    去访问其他机器，只在可信的跳板机上使用，更好的做法是 `ProxyJump`；
  - **密钥轮换**：定期更换，离职或设备丢失时从所有 `authorized_keys` 里删除对应公钥；
  - **指纹确认**：首次连接时核对服务器主机密钥指纹，避免中间人，见 [ssh 概览](/0011_Tools_Remote_ssh)；
  - 需要集中管理大量服务器时，可以使用 **SSH 证书**（`ssh-keygen -s`）由 CA
    签发有有效期的证书，而不是分发大量公钥。

## 相关排错补充

``` bash
ssh -vvv -i ~/.ssh/id_ed25519 user@host            # 看使用了哪把钥匙、服务端为何拒绝
ssh-keygen -lf ~/.ssh/id_ed25519.pub               # 查看公钥指纹
sudo journalctl -u ssh -n 50                       # 服务端日志里会写明拒绝原因（权限、密钥格式等）
```

服务端日志里常见的 `Authentication refused: bad ownership or modes` 就是 `~/.ssh` 或
`authorized_keys` 的权限 / 属主不对。
