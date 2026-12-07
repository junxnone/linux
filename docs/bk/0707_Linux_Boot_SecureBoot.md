-----

| Title     | Linux Boot SecureBoot                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:40Z`                               |
| Updated @ | `2026-12-07T03:40:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/707) |

-----

# Secure Boot 与 MOK

**UEFI Secure Boot** 保证启动链上每个组件（引导程序、内核、驱动）都是**受信任签名**的，防止
bootkit/rootkit。Linux 通过微软签名的 **shim** 衔接：shim 验证 GRUB 与内核；用户可以通过
**MOK（Machine Owner Key）** 注册自己的密钥，用于签名自编译内核与模块。

## 信任链

``` mermaid
flowchart LR
    A["UEFI 固件 内置 db 密钥 微软 CA 与 OEM"] --> B["验证 shim 微软签名"]
    B --> C["shim 用 发行版 CA 与 MOK 验证 GRUB"]
    C --> D["GRUB 通过 shim 验证内核 签名"]
    D --> E["内核验证 模块签名 lockdown"]
```

图中：每一环用上一环信任的密钥验证下一环；发行版（Ubuntu、Fedora）的 GRUB/内核由其 CA 签名，shim
内置发行版公钥；**MOK 是 shim 管理的额外信任库**，让用户信任自己的签名。

## 密钥层级（固件）

| 变量               | 含义                      |
| ---------------- | ----------------------- |
| PK（Platform Key） | 平台所有者，只有一个，可修改 KEK      |
| KEK              | 可更新 db/dbx              |
| **db**           | 允许的签名与哈希                |
| **dbx**          | 吊销（黑名单）                 |
| MOK              | shim 层的用户密钥库（保存在 NVRAM） |

## 查看

``` bash
mokutil --sb-state                          # SecureBoot enabled / disabled
mokutil --list-enrolled                     # 已注册的 MOK
mokutil --db ; mokutil --dbx | head
bootctl status | grep -i secure
sudo dmesg | grep -iE 'secure boot|lockdown'
cat /sys/kernel/security/lockdown           # none [integrity] confidentiality
```

## 注册 MOK 以加载自编译模块

``` bash
openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=Local Module Signing/"
sudo mokutil --import MOK.der                         # 设置一次性密码
sudo reboot                                           # 启动时蓝色 MOK Manager：Enroll MOK → 输入密码
mokutil --test-key MOK.der                            # 验证已注册
```

用私钥签模块的方法见 [内核模块签名](0700_Linux_Kernel_ModSign.md)，DKMS 自动签名见
[DKMS](0428_Driver_Module_DKMS.md)。

## 自编译内核与 GRUB

自己编译的内核默认**没有被信任的签名**：

``` bash
sbsign --key MOK.priv --cert MOK.crt --output vmlinuz.signed vmlinuz
# 或使用 sbctl 管理自己的密钥并签名（直接替换固件 db，适合纯自管系统）
sudo sbctl create-keys ; sudo sbctl enroll-keys -m ; sudo sbctl sign -s /boot/vmlinuz-linux
```

## 与 lockdown

Secure Boot 开启时，内核自动进入 **lockdown 模式**：禁止 `/dev/mem`、未签名模块、kexec
加载未签名镜像、直接 PCI 访问等，防止 root 绕过 Secure Boot，见 [lockdown
模式](0776_Linux_Kernel_Lockdown.md)。

## 常见问题

| 现象                                                 | 处理                                                      |
| -------------------------------------------------- | ------------------------------------------------------- |
| NVIDIA/VirtualBox 模块 `Key was rejected by service` | 签名并注册 MOK，或临时关闭 Secure Boot                             |
| 双系统/第三方发行版无法启动                                     | 其 shim 未被固件信任；添加密钥或关闭                                   |
| 自编译内核无法启动                                          | 需自签名并注册                                                 |
| 想关闭验证                                              | BIOS 关闭；或 `sudo mokutil --disable-validation`（shim 层关闭） |
| dbx 更新后旧介质不能启动（BootHole 事件）                        | 更新 shim/GRUB                                            |

## 与度量启动

Secure Boot 只**阻止**不可信代码；**度量启动**（TPM）还记录**启动了什么**，用于远程证明，见 [TPM
与度量启动](0777_Linux_Kernel_TPM.md)。

## Reference

  - [Ubuntu SecureBoot](https://wiki.ubuntu.com/UEFI/SecureBoot)
  - [sbctl](https://github.com/Foxboron/sbctl)
