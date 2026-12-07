-----

| Title     | Linux Kernel ModSign                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:36:52Z`                               |
| Updated @ | `2026-12-07T03:52:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/700) |

-----

# 内核模块签名

为防止恶意或被篡改的内核模块被加载，内核可要求模块**带有效签名**。启用 **Secure Boot**
的系统默认强制验证，第三方模块（NVIDIA、VirtualBox、DKMS）需要自行签名并注册公钥。

## 机制

``` mermaid
flowchart LR
    A["构建模块 .ko"] --> B["用私钥 sign-file 签名 追加到模块末尾"]
    B --> C["加载 modprobe insmod"]
    C --> D["内核用 受信任密钥环 验证签名"]
    D --> E{"有效"}
    E -->|是| F["加载"]
    E -->|否| G["拒绝 Required key not available"]
```

图中：公钥存放在内核的**受信任密钥环**（编译时内置、或来自 Secure Boot 的 `db` /
MOK），签名无效或缺失，在强制模式下加载失败。

## 查看

``` bash
mokutil --sb-state                                # SecureBoot enabled
cat /proc/sys/kernel/modules_disabled
grep -E 'MODULE_SIG' /boot/config-$(uname -r)     # CONFIG_MODULE_SIG=y, CONFIG_MODULE_SIG_FORCE
modinfo nvidia | grep -E 'signer|sig_key|sig_hashalgo'
cat /proc/keys | grep -i asymmetric ; keyctl list %:.platform
sudo dmesg | grep -iE 'module verification|Loading of unsigned|Required key'
```

## 给第三方模块签名（Secure Boot + MOK）

``` bash
openssl req -new -x509 -newkey rsa:2048 -keyout MOK.priv -outform DER -out MOK.der -nodes -days 36500 -subj "/CN=My Module Signing/"
sudo mokutil --import MOK.der                     # 设置一次性密码，重启后在蓝屏 MOK Manager 中 Enroll
# 签名
sudo /usr/src/linux-headers-$(uname -r)/scripts/sign-file sha256 MOK.priv MOK.der $(modinfo -n mymod)
# DKMS 自动签名：/etc/dkms/framework.conf
#   mok_signing_key=/var/lib/shim-signed/mok/MOK.priv
#   mok_certificate=/var/lib/shim-signed/mok/MOK.der
```

DKMS 见 [DKMS](0428_Driver_Module_DKMS.md)，MOK 见 [Secure Boot 与
MOK](0707_Linux_Boot_SecureBoot.md)。

## 内核配置选项

| 选项                         | 含义                                                                         |
| -------------------------- | -------------------------------------------------------------------------- |
| `CONFIG_MODULE_SIG`        | 支持模块签名验证                                                                   |
| `CONFIG_MODULE_SIG_FORCE`  | 强制：未签名/无效签名**拒绝加载**                                                        |
| `CONFIG_MODULE_SIG_ALL`    | 编译时自动给所有模块签名                                                               |
| `CONFIG_MODULE_SIG_KEY`    | 签名密钥（默认 `certs/signing_key.pem`）                                           |
| `CONFIG_MODULE_SIG_SHA512` | 哈希算法                                                                       |
| `module.sig_enforce=1`     | 内核参数，强制                                                                    |
| `lockdown`                 | Secure Boot 下自动启用，限制模块与内核访问，见 [lockdown 模式](0776_Linux_Kernel_Lockdown.md) |

## 常见问题

| 现象                                                                        | 处理                                                    |
| ------------------------------------------------------------------------- | ----------------------------------------------------- |
| `modprobe: ERROR: could not insert 'nvidia': Key was rejected by service` | Secure Boot 下未签名；注册 MOK 并签名，或关闭 Secure Boot           |
| 升级内核后 DKMS 模块不加载                                                          | 新内核的模块需重新签名（DKMS 配置 MOK）                              |
| 想临时加载未签名模块                                                                | 关闭 Secure Boot（BIOS）；或 `mokutil --disable-validation` |
| 自编译内核                                                                     | 保存好签名私钥，丢失则无法再为旧内核签名新模块                               |

## 安全建议

私钥离线保管；生产使用 `SIG_FORCE`；配合 [IMA 与 EVM](0773_Linux_Kernel_IMAEVM.md) 与
[内核加固](0417_Linux_Kernel_Security_Hardening.md)；`modules_disabled=1`
禁止再加载任何模块（启动完成后可设置）。

## Reference

  - [内核文档
    module-signing](https://docs.kernel.org/admin-guide/module-signing.html)
