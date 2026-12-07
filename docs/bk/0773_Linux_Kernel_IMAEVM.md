-----

| Title     | Linux Kernel IMAEVM                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:19Z`                               |
| Updated @ | `2026-12-07T03:50:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/773) |

-----

# IMA 与 EVM

**IMA（Integrity Measurement Architecture）**
在文件被**执行、读取、加载为库/模块**时对其做**度量（哈希）**、记录到**度量日志**、并可**评估（校验签名/哈希）**，决定是否允许访问。**EVM（Extended
Verification Module）** 保护文件的**扩展属性**（安全标签、IMA 哈希）免于离线篡改。二者构成 Linux
的**运行时完整性与远程证明**基础，配合 [TPM 与度量启动](0777_Linux_Kernel_TPM.md)。

## 三种功能

| 功能               | 说明                                                                                 |
| ---------------- | ---------------------------------------------------------------------------------- |
| **度量（measure）**  | 计算哈希，追加到 `/sys/kernel/security/ima/ascii_runtime_measurements` 并**扩展到 TPM PCR 10** |
| **评估（appraise）** | 访问时校验 `security.ima` 中的**哈希或数字签名**，不匹配则拒绝                                          |
| **审计（audit）**    | 把哈希写入 audit 日志                                                                     |
| **EVM**          | 对 `security.evm`（HMAC 或签名）覆盖 `security.ima`、`security.selinux`、uid/gid/mode，防止属性被改 |

``` mermaid
flowchart LR
    A["execve mmap 加载 模块 读文件"] --> B["IMA 钩子 按策略匹配"]
    B --> C["计算文件哈希 SHA256"]
    C --> D["度量 追加日志 并 扩展 TPM PCR10"]
    C --> E["评估 对比 security.ima 签名 或 哈希"]
    E -->|不匹配| F["拒绝访问 EACCES"]
```

图中：策略决定对哪些访问（如 root 执行的文件）触发度量与评估；度量日志加 TPM PCR 提供**可远程验证**的"运行过什么"的证据。

## 启用

``` bash
cat /sys/kernel/security/ima/policy                     # 当前策略
sudo cat /sys/kernel/security/ima/ascii_runtime_measurements | head
sudo cat /sys/kernel/security/ima/runtime_measurements_count
# 启动参数（内置策略）：ima_policy=tcb ima_appraise=fix ima_hash=sha256
#   ima_policy=tcb（度量所有 root 执行与读取）、appraise_tcb、secure_boot（依赖 Secure Boot 状态）
# 自定义策略（一次性写入 securityfs）
echo "measure func=BPRM_CHECK" | sudo tee /sys/kernel/security/ima/policy
echo "appraise func=BPRM_CHECK appraise_type=imasig" | sudo tee -a /sys/kernel/security/ima/policy
```

策略示例（`/etc/ima/ima-policy`，systemd 加载）：

``` text
dont_measure fsmagic=0x9fa0        # /proc
dont_measure fsmagic=0x62656572    # sysfs
measure func=BPRM_CHECK            # 可执行文件
measure func=MMAP_CHECK mask=MAY_EXEC
measure func=MODULE_CHECK          # 内核模块
appraise func=BPRM_CHECK appraise_type=imasig
```

## 签名文件

``` bash
sudo apt install ima-evm-utils attr
evmctl ima_sign --key ima-key.pem /usr/bin/app          # 写入 security.ima 签名
getfattr -d -m security /usr/bin/app
evmctl verify -k pubkey.pem /usr/bin/app
```

发行版包可以携带 IMA 签名（Fedora/RHEL 的 `rpm-plugin-ima`），公钥通过 **`.ima`
keyring**（需由内核信任的 CA 签署）加载。

## EVM

``` bash
# 启用 EVM 需密钥（trusted/encrypted key）
sudo keyctl add trusted kmk "new 32" @u ; sudo keyctl add encrypted evm-key "new trusted:kmk 32" @u
echo 1 | sudo tee /sys/kernel/security/evm        # 1 HMAC 模式
```

HMAC 使用**本机密钥**防离线篡改；签名模式（`evm_signature`）用于不可变文件。

## 应用

| 场景        | 用法                                                                                           |
| --------- | -------------------------------------------------------------------------------------------- |
| **远程证明**  | 服务器把 IMA 度量日志 + TPM quote 发给验证方，判断是否运行了未授权软件（Keylime）                                        |
| **应用白名单** | 评估模式只允许执行已签名文件                                                                               |
| **合规**    | 完整性监控（FIPS、等保）                                                                               |
| **容器/镜像** | IMA namespace（提案）、与 dm-verity 配合，见 [dm-verity 与 fscrypt](0747_Linux_Kernel_VerityFscrypt.md) |
| **内核模块**  | 与 [内核模块签名](0700_Linux_Kernel_ModSign.md) 配合                                                  |

## 注意与代价

  - 每次首次访问要计算哈希，**有 IO/CPU 开销**（缓存 `iint`，文件改动后失效）。
  - `appraise` 策略错误会让系统无法启动 → 先用 `ima_appraise=fix/log` 观察。
  - 度量日志随时间增长（内存占用），重启清零；TPM PCR 只能追加，用日志重算验证。
  - 与 SELinux/AppArmor 互补：它们控制**权限**，IMA 保证**内容未被篡改**，见 [SELinux 与
    AppArmor
    原理](0416_Linux_Kernel_Security_MAC.md)、[LSM](0415_Linux_Kernel_Security_LSM.md)。

## Reference

  - [内核文档 IMA](https://docs.kernel.org/security/IMA-templates.html)
  - [IMA wiki](https://sourceforge.net/p/linux-ima/wiki/Home/)
