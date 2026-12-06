-----

| Title     | Linux Embedded VerifiedBoot                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:34Z`                               |
| Updated @ | `2026-12-06T04:40:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/875) |

-----

# Verified Boot

**Verified Boot（验证启动）**
确保设备**只运行经过授权的软件**：从**不可更改的信任根（ROM/熔丝）**开始，逐级验证**引导程序
→ 内核 → 设备树 → initramfs →
根文件系统**的签名/哈希，任何一环被篡改就**拒绝启动或进入受限/恢复模式**。手机（Android
AVB）、车载、路由器、IoT 必备。桌面 UEFI 版本见 [Secure Boot 与
MOK](0707_Linux_Boot_SecureBoot.md)。

## 信任链

``` mermaid
flowchart TD
    A["Boot ROM 芯片内 不可改 内置 OEM 公钥哈希 熔丝 OTP"] --> B["验证 SPL TF-A 一级引导 签名"]
    B --> C["验证 U-Boot 签名"]
    C --> D["验证 FIT 镜像 内核 设备树 initramfs 签名 哈希"]
    D --> E["内核 使用 dm-verity 验证 根文件系统 逐块哈希"]
    E --> F["运行用户空间 可选 IMA EVM 保护运行时 文件"]
    G["任何一级验证失败 停止 或 回滚 到 备份 slot 或 进入 恢复"] -.-> B
```

图中：每一级**用上一级预置的公钥验证下一级**，信任根在**硬件**（Boot ROM + 熔丝存放公钥哈希），因此软件无法绕过；根文件系统用
**dm-verity** 按需校验，避免启动时读整盘。

## 各环节技术

| 环节                             | 技术                                                                                                                      | 说明                                                          |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| **芯片熔丝/OTP**                   | 存公钥哈希（i.MX HAB/AHAB、Rockchip、Allwinner、Qualcomm、TI、Xilinx）                                                              | 熔后**不可逆**，开发前先在非量产板验证                                       |
| **Boot ROM → 一级加载程序**          | 厂商签名格式                                                                                                                  | 如 NXP **HAB/AHAB（CST 工具）**、TI `x-loader` 签名                 |
| **TF-A（ARM Trusted Firmware）** | Trusted Board Boot（TBBR）：证书链（x509）验证 BL2/BL31/BL33                                                                      | ARMv8 标准                                                    |
| **U-Boot Verified Boot**       | **FIT 镜像（Flattened Image Tree）**：内核/DTB/initrd 打包并**签名（RSA/ECDSA + SHA256）**，公钥放在 U-Boot 的 DTB 中；`CONFIG_FIT_SIGNATURE` | 见 [U-Boot](0472_Linux_Embedded_UBoot.md)                    |
| **dm-verity**                  | 根分区 Merkle 哈希树，根哈希经签名/通过内核参数传递                                                                                          | 见 [dm-verity 与 fscrypt](0747_Linux_Kernel_VerityFscrypt.md) |
| **Android AVB 2.0**            | `vbmeta` 签名元数据，含分区哈希/哈希树，回滚保护                                                                                           | 手机                                                          |
| **IMA/EVM**                    | 运行时文件完整性与远程证明                                                                                                           | 见 [IMA 与 EVM](0773_Linux_Kernel_IMAEVM.md)                  |
| **TPM 度量启动**                   | 记录启动链到 PCR，证明                                                                                                           | 见 [TPM 与度量启动](0777_Linux_Kernel_TPM.md)                     |
| **反回滚**                        | 单调计数器（RPMB、熔丝、TPM NV），拒绝旧版本                                                                                             | 防止降级到有漏洞版本                                                  |

## FIT 镜像签名示例

``` text
/dts-v1/;
/ { description = "signed kernel"; #address-cells = <1>;
  images {
    kernel { description = "Linux"; data = /incbin/("Image.gz"); type = "kernel"; arch = "arm64"; os = "linux";
             compression = "gzip"; load = <0x80080000>; entry = <0x80080000>;
             hash-1 { algo = "sha256"; }; };
    fdt-1  { data = /incbin/("board.dtb"); type = "flat_dt"; arch = "arm64"; compression = "none"; hash-1 { algo = "sha256"; }; };
  };
  configurations { default = "conf-1"; conf-1 { kernel = "kernel"; fdt = "fdt-1";
      signature-1 { algo = "sha256,rsa2048"; key-name-hint = "devkey"; sign-images = "kernel", "fdt"; }; }; };
};
```

``` bash
mkimage -f kernel.its -K u-boot.dtb -k keys/ -r image.fit       # 签名，并把公钥写入 u-boot.dtb（编译进 U-Boot）
openssl genrsa -out keys/devkey.key 2048 ; openssl req -batch -new -x509 -key keys/devkey.key -out keys/devkey.crt
fit_check_sign -f image.fit -k u-boot.dtb                       # 校验
# U-Boot：CONFIG_FIT_SIGNATURE=y、CONFIG_RSA=y、bootm 时自动校验，失败则拒绝启动
```

## 与 UEFI Secure Boot 区别

| 项目   | 嵌入式 Verified Boot        | UEFI Secure Boot    |
| ---- | ------------------------ | ------------------- |
| 信任根  | **芯片 ROM + OTP 熔丝**      | UEFI 固件 `PK/KEK/db` |
| 平台   | ARM/RISC-V SoC、MCU       | x86/ARM PC 与服务器     |
| 签名对象 | SPL/U-Boot/FIT/内核/rootfs | shim/GRUB/内核/模块     |
| 密钥管理 | 厂商**产线烧录**，**不可更换**（熔丝）  | 用户/OEM 可管理（MOK）     |
| 灵活性  | 低，量产锁定，开发有"开发模式/未熔丝"     | 较高                  |

## 与 OTA 的配合

升级包必须**签名验证**；新镜像写入非活动 slot；启动链**验证新 slot** 的内核与
rootfs；失败回滚；**反回滚计数器**防降级。见 [OTA 升级 RAUC 与
SWUpdate](0874_Linux_Embedded_OTA.md)、[squashfs
与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md)。

## 开发与量产流程

1.  **开发阶段**：使用未熔丝的板子，U-Boot 验证先用\*\*"permissive"/日志模式\*\*，生成密钥对（**私钥放
    HSM/离线保管**）。
2.  **集成**：构建系统（Yocto `meta-*-security`、`u-boot-fit-image`、`dm-verity`
    类）自动签名，见 [Yocto recipe 与
    layer](0870_Linux_Embedded_YoctoRecipe.md)。
3.  **量产前**：在测试板**熔丝并验证**，保证未签名镜像被拒绝、签名镜像可启动；**留调试/恢复策略**（可信
    recovery、签名的 USB 刷机）。
4.  **密钥轮换**：芯片通常**有多组公钥槽（revocation）**，规划轮换。
5.  **关闭调试接口**：JTAG/UART 在量产设备上锁定或认证访问，见 [JTAG 与
    OpenOCD](0857_Linux_Driver_JTAG.md)。

## 常见问题

| 现象                             | 原因                                                       |
| ------------------------------ | -------------------------------------------------------- |
| 熔丝后无法启动                        | 公钥/签名格式/对齐错误；**熔丝不可逆，务必先验证再熔**                           |
| `Verification failed`          | FIT 签名与 U-Boot DTB 里的公钥不匹配；`key-name-hint`、`required` 属性 |
| 内核启动后 dm-verity 报错 `corrupted` | rootfs 与 hash 不匹配、根哈希参数错误                                |
| 回滚后设备反复重启                      | 反回滚计数器已推进，旧版本被拒                                          |
| 开发调试麻烦                         | 用开发密钥签名的开发镜像；开发板不熔丝                                      |

## Reference

  - [U-Boot Verified
    Boot](https://docs.u-boot.org/en/latest/usage/fit/verified-boot.html)
  - [Android Verified
    Boot](https://source.android.com/docs/security/features/verifiedboot)
  - [ARM TF-A
    TBBR](https://trustedfirmware-a.readthedocs.io/en/latest/design/trusted-board-boot.html)
