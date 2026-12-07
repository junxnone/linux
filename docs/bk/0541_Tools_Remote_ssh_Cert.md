-----

| Title     | Tools Remote ssh Cert                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:37Z`                               |
| Updated @ | `2026-12-07T04:06:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/541) |

-----

# ssh 证书认证

当服务器和用户数量很多时，维护每台机器的 `authorized_keys` 和 `known_hosts` 成本很高。**OpenSSH
证书**引入一个 CA：由 CA 给用户公钥或主机公钥签名，服务器只需信任 CA 公钥，就能接受所有该 CA 签发的有效证书。密钥基础见
[ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md)。

## 两种证书

| 类型   | 签发对象 | 解决的问题                                   |
| ---- | ---- | --------------------------------------- |
| 用户证书 | 用户公钥 | 服务器不再逐个维护用户公钥；可设有效期、限定用户名、限定命令          |
| 主机证书 | 主机公钥 | 客户端不再提示"未知主机指纹"，防止中间人，无需维护 known\_hosts |

## 创建 CA

``` bash
ssh-keygen -t ed25519 -f user_ca -C "user CA"      # 用户 CA（私钥务必妥善保管）
ssh-keygen -t ed25519 -f host_ca -C "host CA"
```

## 用户证书

``` bash
# 为 alice 的公钥签发，有效期 8 小时，仅限用户 alice 和 ops
ssh-keygen -s user_ca -I alice@example -n alice,ops -V +8h ~/.ssh/id_ed25519.pub
# 生成 ~/.ssh/id_ed25519-cert.pub
ssh-keygen -L -f ~/.ssh/id_ed25519-cert.pub        # 查看证书内容
```

服务器 `/etc/ssh/sshd_config`：

``` text
TrustedUserCAKeys /etc/ssh/user_ca.pub
AuthorizedPrincipalsFile /etc/ssh/principals/%u     # 可选：指定可用的 principal
```

把 `user_ca.pub` 放到服务器后 `systemctl reload ssh`；用户无需 `authorized_keys`。

## 主机证书

``` bash
ssh-keygen -s host_ca -I web01 -h -n web01.example.com,10.0.0.5 -V +52w /etc/ssh/ssh_host_ed25519_key.pub
```

``` text
# 服务器 sshd_config
HostCertificate /etc/ssh/ssh_host_ed25519_key-cert.pub
# 客户端 ~/.ssh/known_hosts
@cert-authority *.example.com ssh-ed25519 AAAA...  host CA
```

## 登录流程

``` mermaid
flowchart LR
    A["用户公钥"] -->|CA 私钥签名 限定有效期与 principal| B["用户证书"]
    B --> C["登录时出示证书"]
    C --> D["sshd 用 TrustedUserCAKeys 验证签名"]
    D --> E{"有效期 principal 通过"}
    E -->|是| F["允许登录"]
```

图中：服务器只保存 CA 公钥；证书自带用户身份、有效期和限制，过期后自动失效，不需要撤销流程（短期证书）。

## 撤销

  - 首选**短有效期**（分钟到小时），配合自动签发服务（如 Vault、Smallstep CA、Teleport）。
  - 需要撤销时使用 `RevokedKeys /etc/ssh/revoked_keys`（`ssh-keygen -k -f`）。

## 注意

  - CA 私钥泄露等于整个环境沦陷，应离线保存或放入 HSM。
  - 证书选项可限制 `force-command`、`source-address`：`ssh-keygen -O
    source-address=10.0.0.0/8`。
  - 参见 [SSH 安全加固](0599_Security_SSH_Hardening.md)。

## Reference

  - `man ssh-keygen` 的 CERTIFICATES 一节
