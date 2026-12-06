-----

| Title     | Security GPG                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:39Z`                               |
| Updated @ | `2026-12-06T03:14:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/602) |

-----

# GPG 加密与签名

GnuPG（GPG）是 OpenPGP 标准的实现：用**非对称密钥**对文件和邮件做加密、签名、验证，也用于软件包签名（APT、RPM）和
Git 提交签名。包签名的使用见 [软件包签名与校验](0505_Linux_Software_Signing.md)。

## 基本概念

| 概念        | 说明                        |
| --------- | ------------------------- |
| 公钥        | 可公开，用于加密给你的数据、验证你的签名      |
| 私钥        | 必须保密，用于解密、签名              |
| 主密钥 + 子密钥 | 主密钥负责认证（可离线保存），子密钥日常加密/签名 |
| 指纹        | 公钥的哈希，用来确认身份              |
| 信任网络      | 通过互相签名建立信任                |

## 密钥管理

``` bash
gpg --full-generate-key                          # 选择 ECC (Ed25519/Curve25519)，设置有效期
gpg --list-keys ; gpg --list-secret-keys --keyid-format long
gpg --armor --export alice@example.com > alice.pub        # 导出公钥
gpg --armor --export-secret-keys alice@example.com > alice.sec    # 私钥备份（妥善保管）
gpg --import bob.pub
gpg --fingerprint bob@example.com                # 与对方当面/电话核对指纹
gpg --edit-key bob@example.com                   # sign 签名、trust 设置信任
gpg --gen-revoke alice@example.com > revoke.asc  # 预先生成吊销证书
gpg --keyserver keys.openpgp.org --send-keys <KEYID>
```

## 加解密

``` bash
gpg -e -r bob@example.com file.txt               # 用 bob 公钥加密 → file.txt.gpg
gpg -d file.txt.gpg > file.txt                   # 解密
gpg -c file.txt                                  # 对称加密（口令）
gpg -ea -r bob@example.com msg.txt               # -a 输出 ASCII
tar czf - dir | gpg -e -r bob@example.com > dir.tgz.gpg
```

## 签名与验证

``` bash
gpg --detach-sign --armor release.tar.gz         # 生成 release.tar.gz.asc
gpg --verify release.tar.gz.asc release.tar.gz
gpg --clearsign msg.txt                          # 文本内嵌签名
gpg --sign file ; gpg --verify file.gpg
```

## 流程

``` mermaid
flowchart LR
    A["发送方 用接收方公钥加密"] --> B["密文"]
    B --> C["接收方 用自己私钥解密"]
    D["作者 用私钥签名"] --> E["签名文件"]
    E --> F["任何人 用作者公钥验证"]
```

图中：**加密用对方公钥、解密用自己私钥；签名用自己私钥、验证用对方公钥**，实际实现里用随机会话密钥加密数据，再用公钥加密会话密钥（混合加密）。

## Git 提交签名

``` bash
git config --global user.signingkey <KEYID>
git config --global commit.gpgsign true
git log --show-signature -1
```

## 最佳实践

  - 使用 Ed25519/Curve25519；设置合理有效期，可延期。
  - **主密钥离线**（U 盘或硬件），日常只用子密钥；考虑 YubiKey/智能卡。
  - 备份私钥与吊销证书；私钥口令足够强。
  - 密钥服务器推荐 `keys.openpgp.org`（验证邮箱）。
  - 自动化场景（CI）用专用子密钥，限制权限。
  - 其它加密工具：`age`（更简单）、`openssl`，见 [openssl
    与证书](0600_Security_openssl.md)。

## 常见问题

  - `gpg: decryption failed: No secret key`：缺少对应私钥。
  - TTY 里口令输入失败：`export GPG_TTY=$(tty)`。
  - agent 问题：`gpgconf --kill gpg-agent`。

## Reference

  - [GnuPG 文档](https://www.gnupg.org/documentation/)
  - [GPG 速查](https://devhints.io/gnupg)
