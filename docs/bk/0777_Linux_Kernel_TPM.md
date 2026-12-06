-----

| Title     | Linux Kernel TPM                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:47Z`                               |
| Updated @ | `2026-12-06T03:59:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/777) |

-----

# TPM 与度量启动

**TPM（Trusted Platform Module）** 是主板上的安全芯片（或固件 fTPM/虚拟
vTPM），提供**密钥保护、随机数、度量（PCR）、远程证明、密封（sealing）**。**度量启动（Measured
Boot）** 在启动链每一步把下一个组件的**哈希扩展到 PCR**，形成**不可篡改的启动记录**。与 [Secure
Boot](0707_Linux_Boot_SecureBoot.md)（阻止不可信代码）互补：度量启动**记录**，证明/策略再决定是否信任。

## PCR 与扩展

$$PCR\_{new} = H(PCR\_{old} ,|, H(measurement))$$

其中：

  - $PCR\_{old}$ 为寄存器当前值，$PCR\_{new}$ 为扩展后的值；
  - $H$ 为哈希函数（SHA-256 等），$|$ 为拼接；
  - 因为只能"扩展"不能直接写，**任何组件变化都会让最终 PCR 值不同**，且不可回退。

| PCR   | 典型内容                                                     |
| ----- | -------------------------------------------------------- |
| 0     | 固件（UEFI）代码                                               |
| 1     | 固件配置、硬件                                                  |
| 2–3   | 选项 ROM                                                   |
| 4     | 引导加载程序（shim/GRUB/systemd-boot）                           |
| 5     | GPT 分区表、引导配置                                             |
| 7     | **Secure Boot 状态**与证书                                    |
| 8–9   | GRUB 命令行/内核与 initrd（GRUB 度量）                             |
| 10    | **IMA** 运行时度量，见 [IMA 与 EVM](0773_Linux_Kernel_IMAEVM.md) |
| 11    | **systemd-stub**：UKI 组件（内核、initrd、cmdline）               |
| 12–15 | 内核命令行、系统扩展、`systemd-cryptsetup` 等                        |

``` bash
ls /dev/tpm0 /dev/tpmrm0 ; cat /sys/class/tpm/tpm0/tpm_version_major
sudo apt install tpm2-tools
tpm2_getcap properties-fixed | head
sudo tpm2_pcrread sha256:0,1,2,3,4,5,6,7          # 读取 PCR
cat /sys/kernel/security/tpm0/binary_bios_measurements | head -c 100 | xxd     # 事件日志
sudo tpm2_eventlog /sys/kernel/security/tpm0/binary_bios_measurements | head -50
systemd-analyze pcrs                               # systemd 提供的 PCR 视图
```

## 度量链

``` mermaid
flowchart LR
    A["CRTM 固件根 测量 UEFI 固件"] --> B["固件 度量 引导加载程序 扩展 PCR 4"]
    B --> C["引导程序 度量 内核 initrd cmdline PCR 8 9 或 UKI 11"]
    C --> D["内核 IMA 度量 运行时文件 PCR 10"]
    D --> E["TPM quote 签名 PCR 值 事件日志 远程证明"]
```

图中：每一环度量下一环再交棒，形成**信任链**；最后用 TPM 内的**证明密钥（AK）**对 PCR
值**签名（quote）**，远程验证方可判断系统是否处于期望状态。

## 密封：磁盘解密绑定启动状态

把 LUKS 密钥**密封**到特定 PCR 值，只有启动链未被改动才能自动解密：

``` bash
# systemd-cryptenroll（systemd 248+）
sudo systemd-cryptenroll --tpm2-device=auto --tpm2-pcrs=7+11 /dev/nvme0n1p3
# /etc/crypttab：luks-root UUID=... none tpm2-device=auto
sudo systemd-cryptenroll /dev/nvme0n1p3                           # 查看已注册方法
# 无 TPM 时仍能用口令；PIN：--tpm2-with-pin=yes
```

绑定 PCR 7（Secure Boot 状态）比 PCR 4/9 更稳健（固件/引导升级不会让它失效）；绑定 **签名的 PCR
策略**（PCR 11 + `systemd-measure` 签名）可以在 UKI 更新后保持可解密。加密见
[LUKS](0264_FileSystem_LUKS.md)。

## 远程证明

``` mermaid
sequenceDiagram
    participant V as 验证方 Verifier
    participant A as 被证明主机 Attester
    V->>A: 随机数 nonce
    A->>V: TPM quote PCR 值签名 nonce 加 事件日志 加 IMA 日志
    V->>V: 验证签名与 AK 证书 重放日志计算 PCR 比对 黄金值 评估策略
```

图中：nonce 防重放；验证方用事件日志**重算 PCR** 与 quote
比对，再检查每个组件哈希是否在允许列表中。开源方案：**Keylime**。

## 其他用途

| 用途                                                  | 说明                                                       |
| --------------------------------------------------- | -------------------------------------------------------- |
| **trusted keys**                                    | TPM 封装的内核密钥，见 [内核 keyring](0775_Linux_Kernel_Keyring.md) |
| 随机数                                                 | `/dev/hwrng`                                             |
| Windows BitLocker / ChromeOS verified boot / 云 vTPM | 同一技术                                                     |
| 机密计算                                                | TDX/SEV 的 vTPM 与证明                                       |
| OpenSSL TPM 引擎 / PKCS\#11                           | 把 TLS/SSH 私钥放 TPM（`tpm2-pkcs11`）                         |

## 局限

  - 度量只**记录**，必须有验证方/策略才有安全意义。
  - PCR 值会因固件、内核、cmdline 更新而变化，要维护"黄金值"与更新流程。
  - 物理攻击（总线嗅探 TPM 通信，**TPM sniffing**）需 PIN/加密会话缓解。
  - 需要与 [lockdown 模式](0776_Linux_Kernel_Lockdown.md)、[IMA 与
    EVM](0773_Linux_Kernel_IMAEVM.md)、[内核模块签名](0700_Linux_Kernel_ModSign.md)
    一起构成完整链。

## Reference

  - [TPM 2.0
    Library](https://trustedcomputinggroup.org/resource/tpm-library-specification/)
  - [Keylime](https://keylime.dev/)
