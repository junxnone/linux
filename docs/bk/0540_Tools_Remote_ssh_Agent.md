-----

| Title     | Tools Remote ssh Agent                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:30Z`                               |
| Updated @ | `2026-12-06T03:01:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/540) |

-----

# ssh-agent 与 agent 转发

带口令保护的私钥每次使用都要输入口令。**ssh-agent** 是常驻后台的密钥代理：把解密后的私钥放在内存里，每次认证由 agent
代签名，因此只需输入一次口令。**Agent 转发**让你在跳板机上继续使用本地的密钥，而不必把私钥拷过去。密钥基础见 [ssh
密钥与免密登录](0188_Tools_Remote_ssh_Key.md)。

## 使用

``` bash
eval "$(ssh-agent -s)"            # 启动 agent，设置 SSH_AUTH_SOCK
ssh-add ~/.ssh/id_ed25519         # 添加私钥（输入一次口令）
ssh-add -l                        # 列出已加载的密钥指纹
ssh-add -t 3600 ~/.ssh/id_ed25519 # 1 小时后自动移除
ssh-add -D                        # 清除所有
ssh-add --apple-use-keychain key  # macOS
```

大多数桌面（GNOME Keyring）或 systemd 用户服务已经启动 agent：

``` bash
systemctl --user enable --now ssh-agent      # 部分发行版提供 unit
echo $SSH_AUTH_SOCK
```

`~/.ssh/config`：

``` text
Host *
    AddKeysToAgent yes
    IdentitiesOnly yes
```

## 工作原理

``` mermaid
flowchart LR
    A["ssh 客户端"] -->|SSH_AUTH_SOCK unix socket| B["ssh-agent 内存中持有私钥"]
    A -->|服务器发来挑战| C["把挑战交给 agent 签名"]
    B -->|返回签名 私钥从不离开 agent| A
    A -->|签名| D["sshd 用公钥验证"]
```

图中：ssh 客户端并不直接读取私钥；它通过 Unix socket 请求 agent 对服务器的随机挑战签名，私钥始终留在 agent 内存。

## Agent 转发

``` bash
ssh -A user@jump                  # 单次开启
```

``` text
# ~/.ssh/config
Host jump
    ForwardAgent yes
```

在 jump 上执行 `ssh target`，认证请求会被转发回你本机的 agent 签名，jump 上**不存放私钥**。

## 安全风险与替代

  - 转发的 agent socket 在 jump 上可被 **root
    或同用户**使用，攻击者可借此冒用你的身份登录其他机器（但不能偷走私钥）。
  - 只对可信主机开启 `ForwardAgent`，用 `ssh-add -c` 要求每次确认。
  - 更安全的做法：**`ProxyJump`**（`ssh -J jump target`）。客户端直接与 target
    建立端到端连接，jump 只是中转，不需要 agent 转发，见 [ssh config
    与跳板机](0235_Tools_Remote_ssh_Config.md)。

## 常见问题

| 问题                                                         | 原因与处理                                                |
| ---------------------------------------------------------- | ---------------------------------------------------- |
| `Could not open a connection to your authentication agent` | 没有启动 agent，或 `SSH_AUTH_SOCK` 未设置                     |
| tmux 里 agent 失效                                            | 重新附加后 socket 路径变了，使用固定软链接或 `tmux update-environment` |
| 密钥太多导致 `Too many authentication failures`                  | `IdentitiesOnly yes` 并指定 `IdentityFile`              |

## Reference

  - `man ssh-agent`、`man ssh-add`
