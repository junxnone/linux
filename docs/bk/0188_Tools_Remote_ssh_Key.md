-----

| Title     | Tools Remote ssh Key                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:20Z`                               |
| Updated @ | `2026-11-29T15:50:20Z`                               |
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
