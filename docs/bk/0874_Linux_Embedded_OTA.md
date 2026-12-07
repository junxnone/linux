-----

| Title     | Linux Embedded OTA                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:27Z`                               |
| Updated @ | `2026-12-07T03:48:47Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/874) |

-----

# OTA 升级 RAUC 与 SWUpdate

嵌入式/IoT
设备出厂后必须能**远程安全升级固件（OTA，Over-The-Air）**，且**升级失败不能变砖**。核心技术：**A/B（双系统）分区**、**原子切换**、**校验与签名**、**失败回滚**。开源方案：**RAUC**、**SWUpdate**、**Mender**、**OSTree**、**swupdate+hawkBit**。

## A/B 升级原理

``` mermaid
flowchart TD
    A["运行中 slot A 激活"] --> B["下载 更新包 bundle 验证签名 与 哈希"]
    B --> C["写入 非活动 slot B rootfs kernel 可选 bootloader"]
    C --> D["标记 slot B 为 下次启动 激活 尝试计数 3"]
    D --> E["重启 bootloader U-Boot 读取 环境变量 启动 B"]
    E --> F{"系统 自检 成功 mark good"}
    F -->|成功| G["B 成为 激活 A 变空闲 下次升级目标"]
    F -->|失败 看门狗 复位 计数耗尽| H["bootloader 回退 启动 A 回滚"]
```

图中：**不覆盖当前运行的系统**，把新系统写到另一个分区；**只有新系统起来并"确认良好"才永久切换**，否则
bootloader（配合看门狗，见
[watchdog](0828_Linux_Driver_Watchdog.md)）自动回退，**避免变砖**。

## 方案对比

| 方案                            | 特点                                                                                                           | 适用                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------ | --------------------- |
| **RAUC**                      | 轻量，**签名 bundle（x509）**、slot 管理、与 U-Boot/GRUB/barebox 集成、支持 **adaptive 更新（casync 差分/下载）**、D-Bus 接口；systemd 友好 | Yocto/Buildroot 通用，工业 |
| **SWUpdate**                  | 功能多：`.swu` 包（cpio 格式）、Lua 脚本、hawkBit/Web 界面/Suricatta 守护进程、支持各种处理器（raw、ubivol、rdiff、delta）、容器镜像更新            | 复杂拓扑、云管理              |
| **Mender**                    | 完整的**客户端 + 管理服务器**（托管/自建），A/B + 差分，UI 友好                                                                     | 设备队列管理、商用             |
| **OSTree/Fedora IoT/Flatcar** | **文件级版本化**（类似 git）、原子切换、回滚，不需要双分区；apk 式 delta                                                                | 通用 Linux 设备           |
| **swupdate + hawkBit**        | 服务端调度（Eclipse hawkBit）管理批量设备                                                                                 | 大规模                   |
| 自写脚本（`dd` 写分区）                | 简单                                                                                                           | 小项目，易出错，缺签名/回滚        |

## RAUC 示例

系统配置 `/etc/rauc/system.conf`：

``` ini
[system]
compatible=my-board
bootloader=uboot
mountprefix=/run/rauc
[keyring]
path=/etc/rauc/ca.cert.pem
[slot.rootfs.0]
device=/dev/mmcblk0p2
type=ext4
bootname=A
[slot.rootfs.1]
device=/dev/mmcblk0p3
type=ext4
bootname=B
[slot.bootloader.0]
device=/dev/mmcblk0
type=boot-mbr-switch
```

``` bash
rauc status                                        # 当前 slot 状态、boot 状态
sudo rauc install update-1.2.raucb                 # 安装 bundle 到非活动 slot，设置下次启动
sudo reboot
rauc status mark-good                              # 启动后确认（通常由 systemd 服务在应用健康检查后执行）
rauc bundle --cert=dev.cert.pem --key=dev.key.pem bundle-dir/ update-1.2.raucb     # 制作签名 bundle
rauc info update-1.2.raucb
```

manifest（`bundle-dir/manifest.raucm`）：

``` ini
[update]
compatible=my-board
version=1.2
[image.rootfs]
filename=rootfs.ext4.img
sha256=...
```

U-Boot 环境（A/B 引导逻辑）：用 `BOOT_ORDER`、`BOOT_A_LEFT`/`BOOT_B_LEFT`
变量，启动脚本按顺序尝试并递减**剩余尝试次数**，见
[U-Boot](0472_Linux_Embedded_UBoot.md)。

## SWUpdate 示例

``` bash
# sw-description（libconfig 格式）
software = { version = "1.2";
  hardware-compatibility: [ "1.0" ];
  images: ( { filename = "rootfs.ext4.gz"; device = "/dev/mmcblk0p2"; compressed = "zlib"; sha256 = "..."; installed-directly = true; } );
  bootenv: ( { name = "bootslot"; value = "B"; } );
};
swupdate -v -i update.swu -e stable,copy2                  # 选择 stable 区域的 copy2（B）
swupdate -w "-document_root /www"                          # Web 界面
```

构建包：`sw-description` + 镜像打成
cpio（`.swu`），可签名（`sw-description.sig`，CMS/RSA）。

## 安全与可靠性

| 要点                   | 做法                                                                                                         |
| -------------------- | ---------------------------------------------------------------------------------------------------------- |
| **更新包签名与验证**         | x509/CMS 签名，设备预置根证书；防止篡改与回滚攻击（**版本单调**检查、反回滚计数器），与 [Verified Boot](0875_Linux_Embedded_VerifiedBoot.md) 配合 |
| **传输安全**             | HTTPS/TLS（`mTLS`），见 [openssl 与证书](0600_Security_openssl.md)                                                |
| **原子性**              | 写入未激活 slot，**最后一步切换启动标志**（单次原子写）                                                                           |
| **自检与确认（mark-good）** | 新系统启动后验证关键服务/网络再确认；超时由看门狗回滚                                                                                |
| **数据迁移**             | 持久数据放独立分区；schema 升级与回滚兼容（向前/向后兼容）                                                                          |
| 差分更新                 | rdiff/bsdiff/casync 减少下载量                                                                                  |
| 引导程序升级               | 最危险，用**两阶段**或 slot 化 bootloader，谨慎                                                                         |
| 灰度发布                 | 分批次推送（hawkBit/Mender），观察失败率再扩大                                                                             |
| **掉电保护**             | 写入时断电不影响运行 slot；数据校验后再标记                                                                                   |

## 与构建系统配合

``` bash
# Yocto：meta-rauc / meta-swupdate / meta-mender 层，生成 bundle 与镜像（WIC 分区布局含 A/B）
bitbake core-image-minimal ; bitbake update-bundle
```

分区布局（WIC）：`boot`（FAT/U-Boot 环境）、`rootfs-A`、`rootfs-B`、`data`（持久）；rootfs
常用 [squashfs 与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md)；见 [Yocto
recipe 与
layer](0870_Linux_Embedded_YoctoRecipe.md)、[Buildroot](0471_Linux_Embedded_Buildroot.md)。

## 常见问题

| 现象       | 原因                                                                    |
| -------- | --------------------------------------------------------------------- |
| 升级后无限回滚  | 新系统未 `mark-good`、看门狗太短、服务启动慢，调大尝试次数/确认条件                              |
| 签名验证失败   | 证书链/时间（设备 RTC 错误，见 [RTC](0827_Linux_Driver_RTC.md)）、compatible 字符串不匹配 |
| 空间不足     | slot 太小；压缩镜像；差分                                                       |
| 升级中断电后变砖 | 单分区方案或引导程序被写坏；A/B + 双 bootloader                                      |
| 持久数据丢失   | 分区布局变更；升级不应改动 data 分区                                                 |

## Reference

  - [RAUC](https://rauc.readthedocs.io/)
  - [SWUpdate](https://sbabic.github.io/swupdate/)
  - [Mender](https://mender.io/)
