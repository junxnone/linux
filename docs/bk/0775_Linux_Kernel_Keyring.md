-----

| Title     | Linux Kernel Keyring                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:33Z`                               |
| Updated @ | `2026-12-07T03:51:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/775) |

-----

# 内核 keyring

**内核密钥保持服务（kernel key retention service）** 在内核中安全保存**密钥、口令、令牌**，用户态通过
`keyctl`
与系统调用访问，**密钥内容不落盘、不出现在进程内存映像里**（部分类型仅内核可用）。用于文件系统加密（fscrypt、eCryptfs、LUKS
可选）、NFS/Kerberos 凭据、模块签名公钥、IMA/EVM、`trusted/encrypted keys`。

## 概念

| 概念             | 说明                                                                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------------- |
| key            | 带类型、描述、负载（payload）、权限、有效期的对象                                                                                      |
| keyring        | **特殊 key**，保存其他 key 的链接（集合）                                                                                       |
| 类型（type）       | `user`（用户任意数据）、`logon`（仅内核读）、`asymmetric`（证书/公钥）、`trusted`（TPM 保护）、`encrypted`、`big_key`、`dns_resolver`、`keyring` |
| **特殊 keyring** | 线程 `@t`、进程 `@p`、会话 `@s`、用户 `@u`、用户会话 `@us`                                                                        |
| 权限掩码           | possessor / user / group / other × view/read/write/search/link/setattr                                            |

``` mermaid
flowchart TD
    A["进程"] --> B["线程 keyring @t"]
    A --> C["进程 keyring @p"]
    A --> D["会话 keyring @s 继承给子进程"]
    D --> E["用户会话 keyring @us"]
    E --> F["用户 keyring @u 同 UID 所有进程共享"]
```

图中：搜索密钥时按线程 → 进程 → 会话的顺序查找；会话 keyring 被子进程继承，用于登录后传递凭据。

## keyctl

``` bash
sudo apt install keyutils
keyctl show                                      # 当前会话 keyring 树
keyctl add user mysecret "s3cr3t" @u             # 添加 user 类型密钥到用户 keyring，返回 key ID
keyctl list @u
keyctl print <key-id> ; keyctl pipe <key-id>     # 读取（需 read 权限）
keyctl timeout <key-id> 300                      # 300 秒后过期
keyctl revoke <key-id> ; keyctl unlink <key-id> @u
keyctl setperm <key-id> 0x3f010000
keyctl search @s user mysecret
cat /proc/keys ; cat /proc/key-users
sudo sysctl kernel.keys.maxkeys kernel.keys.maxbytes     # 每用户配额
```

## 典型使用

| 场景                           | 说明                                                                                                                                                                                 |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **fscrypt**                  | 目录加密主密钥注入内核，**锁定=移除密钥**，见 [dm-verity 与 fscrypt](0747_Linux_Kernel_VerityFscrypt.md)                                                                                                |
| **内核模块/镜像签名**                | 受信任公钥保存在 `.builtin_trusted_keys`、`.platform`（来自 Secure Boot db）、`.machine`（MOK）keyring，见 [内核模块签名](0700_Linux_Kernel_ModSign.md)、[Secure Boot 与 MOK](0707_Linux_Boot_SecureBoot.md) |
| **IMA/EVM**                  | `.ima`、`.evm` keyring，见 [IMA 与 EVM](0773_Linux_Kernel_IMAEVM.md)                                                                                                                   |
| **trusted / encrypted keys** | **trusted**：由 **TPM** 封装（sealed），主密钥不离开 TPM；**encrypted**：用另一个主密钥加密后可导出，用于 EVM、eCryptfs，见 [TPM 与度量启动](0777_Linux_Kernel_TPM.md)                                                    |
| **NFS / CIFS / Kerberos**    | `cifs.upcall`、`request-key` 机制按需获取凭据                                                                                                                                               |
| **SSH/GPG 口令缓存**             | 部分工具把口令放内核 keyring 而非内存                                                                                                                                                            |
| **DNS resolver**             | NFS/CIFS 主机名解析结果                                                                                                                                                                   |
| **容器**                       | keyring 不被命名空间隔离，容器需 seccomp 限制（Docker 默认禁用相关系统调用的一部分）                                                                                                                             |

## 按需密钥：request\_key

``` mermaid
flowchart LR
    A["内核或进程 request_key 请求一个不存在的 key"] --> B["内核调用 /sbin/request-key"]
    B --> C["按 /etc/request-key.conf 选择 helper 如 cifs.upcall"]
    C --> D["helper 获取凭据 instantiate key"]
    D --> A
```

图中：内核需要凭据时通过\*\*上调（upcall）\*\*到用户态助手获取并注入，这就是 NFS/CIFS 自动认证的机制。

## 注意

  - `user` 类型密钥**root 可读**；真正保护用 **TPM trusted keys** 或 `logon` 类型。
  - 密钥 keyring 会话生命周期：登录会话结束后被销毁（`pam_keyinit`）。
  - 配额：`keys.maxkeys`（默认 200/用户）。
  - 容器内要谨慎暴露：`keyctl` 系统调用在默认 seccomp profile 中被限制，见 [seccomp
    profile](0922_Security_seccompProfile.md)。

## Reference

  - [内核文档 keys](https://docs.kernel.org/security/keys/core.html)
  - `man 7 keyrings`、`man keyctl`
