-----

| Title     | Linux Software Signing                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:43Z`                               |
| Updated @ | `2026-12-07T04:01:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/505) |

-----

# 软件包签名与校验

从网络安装软件意味着信任下载内容。**签名**确保包确实来自仓库维护者，**校验和**确保没有被篡改或损坏。依赖 GPG 的基础见 [GPG
加密与签名](0602_Security_GPG.md)。

## 信任链

``` mermaid
flowchart TD
    A["发行版签名密钥 keyring"] --> B["验证仓库元数据签名 Release InRelease repomd.xml.asc"]
    B --> C["元数据内含各包哈希 SHA256"]
    C --> D["下载的包哈希核对"]
    D --> E["安装"]
```

图中：APT 把信任落在元数据（`InRelease`）上，元数据里列出每个包的哈希；RPM 则是每个包自身带签名。

## APT

``` bash
ls /etc/apt/trusted.gpg.d/ /usr/share/keyrings/
# 新式：为第三方源指定独立 keyring
curl -fsSL https://example.com/key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/example.gpg
echo "deb [signed-by=/usr/share/keyrings/example.gpg] https://example.com/apt stable main" | sudo tee /etc/apt/sources.list.d/example.list
debsums -s                        # 校验已安装包文件的 md5
```

`apt-key` 已废弃，用 `signed-by` 把密钥只授权给对应的源。

## RPM

``` bash
rpm --import https://example.com/RPM-GPG-KEY
rpm -K package.rpm                # 检查签名与摘要
rpm -Va                           # 校验所有已装包的文件
rpm -V openssh-server             # 校验某包
rpm -qa gpg-pubkey*               # 已导入的公钥
```

`rpm -V` 输出每列含义：`S` 大小、`5` 摘要、`T` 修改时间、`M` 权限等发生变化。

## 签名自己的包

``` bash
gpg --gen-key
dpkg-sig --sign builder pkg.deb             # deb
rpmsign --addsign pkg.rpm                   # 需要在 ~/.rpmmacros 设置 %_gpg_name
gpg --detach-sign --armor release.tar.gz    # 通用文件
sha256sum -c SHA256SUMS                     # 校验和
gpg --verify SHA256SUMS.asc SHA256SUMS      # 先验证校验和文件的签名
```

## 注意

  - `[trusted=yes]`、`--no-gpgcheck`、`--allow-unauthenticated`
    会关闭验证，只用于临时调试。
  - 校验和与包放在同一站点没有防篡改作用，必须配合签名。
  - 构建与签名的完整过程见 [构建 deb
    包](0502_Linux_Software_BuildDeb.md)、[本地软件仓库](0504_Linux_Software_LocalRepo.md)。

## Reference

  - [Debian SecureApt](https://wiki.debian.org/SecureApt)
  - [RPM
    Signing](https://rpm-software-management.github.io/rpm/manual/signatures_digests.html)
