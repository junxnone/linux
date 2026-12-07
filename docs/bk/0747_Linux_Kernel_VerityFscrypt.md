-----

| Title     | Linux Kernel VerityFscrypt                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:51:14Z`                               |
| Updated @ | `2026-12-07T03:55:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/747) |

-----

# dm-verity 与 fscrypt

两项存储保护机制：**dm-verity** 对**只读块设备**做**完整性校验**（防篡改），**fscrypt**
对**文件系统中的文件**做**透明加密**（防数据泄露）。Android、ChromeOS、嵌入式和安全启动链都在用。区别于整盘加密的
[LUKS](0264_FileSystem_LUKS.md)。

## 对比

| 项目    | dm-verity         | fscrypt                      | LUKS/dm-crypt |
| ----- | ----------------- | ---------------------------- | ------------- |
| 目标    | **完整性**（只读分区未被篡改） | **机密性**（按目录/文件加密）            | 机密性（整个块设备）    |
| 层次    | device-mapper 块层  | 文件系统（ext4、f2fs、UBIFS、CephFS） | 块层            |
| 粒度    | 整个分区              | **每个目录策略、每个用户密钥**            | 整个设备一把密钥      |
| 元数据可见 | —                 | 文件名、内容加密；大小、数量可见             | 全部加密          |
| 读写    | 只读                | 读写                           | 读写            |

## dm-verity：哈希树

``` mermaid
flowchart TD
    A["根哈希 root hash 受信任 来自签名的 启动参数 或 vbmeta"] --> B["哈希树 上层节点 哈希 下层块的哈希"]
    B --> C["叶子 数据块 4KB 的哈希"]
    D["读取数据块"] --> E["沿 哈希树 逐级校验到 根哈希"]
    E --> F{"匹配"}
    F -->|是| G["返回数据"]
    F -->|否| H["IO 错误 或 重启 或 panic 按配置"]
```

图中：数据块的 SHA-256 构成 **Merkle
树**，只要**根哈希**可信，就能**按需**验证任意块（无需读整盘），因此启动快；任一位被改都会在读取该块时被发现。

``` bash
sudo apt install cryptsetup-bin
veritysetup format rootfs.img rootfs.hash                  # 生成哈希树与 Root hash
# Root hash: 9f2c...（需通过可信途径传递，如签名的 initramfs/内核参数）
sudo veritysetup open rootfs.img vroot rootfs.hash <ROOT_HASH>
sudo mount -o ro /dev/mapper/vroot /mnt
sudo veritysetup status vroot ; sudo veritysetup verify rootfs.img rootfs.hash <ROOT_HASH>
```

特点：`--fec-device` 提供前向纠错（Reed-Solomon，Android
用），`verity_mode`：`eio`/`restart`/`panic`/`ignore_corruption`。与
Secure Boot、IMA 联合构成**可信根文件系统**，见 [Verified
Boot](0875_Linux_Embedded_VerifiedBoot.md)、[IMA 与
EVM](0773_Linux_Kernel_IMAEVM.md)。

## fscrypt：文件级加密

``` bash
sudo apt install fscrypt
sudo tune2fs -O encrypt /dev/sdb1                          # ext4 启用
sudo fscrypt setup ; sudo fscrypt setup /mnt/data
mkdir /mnt/data/private
fscrypt encrypt /mnt/data/private                           # 用口令保护目录策略
fscrypt status /mnt/data/private
fscrypt lock /mnt/data/private                              # 锁定：内容与文件名不可读（显示为乱码）
fscrypt unlock /mnt/data/private                            # 输入口令解锁
```

| 概念                | 说明                                                                          |
| ----------------- | --------------------------------------------------------------------------- |
| **加密策略**（policy）  | 应用于一个目录，子文件继承；指定内容与文件名加密算法（AES-256-XTS、AES-256-CTS-CBC，Adiantum 用于无 AES 硬件） |
| 主密钥               | 用户空间通过 `FS_IOC_ADD_ENCRYPTION_KEY` 注入内核 keyring，**不在磁盘明文保存**                |
| 每文件密钥             | 由主密钥与随机 nonce 派生，**每个文件不同密钥**                                               |
| 锁定/解锁             | 移除主密钥即锁定，数据不可访问（适合多用户、手机锁屏）                                                 |
| inline encryption | 与 UFS/eMMC 硬件加密引擎（blk-crypto）配合，几乎无 CPU 开销                                  |

## 流程

``` mermaid
flowchart LR
    A["应用 读写文件"] --> B["VFS 与 文件系统 fscrypt 层"]
    B --> C["页缓存 明文 内存中"]
    B -->|写回时 加密| D["磁盘 密文 文件名也加密"]
    E["用户口令 或 TPM"] --> F["派生 主密钥 注入 内核 keyring"] --> B
```

图中：加解密在文件系统与页缓存之间进行，**页缓存里是明文**、磁盘上是密文；锁定后密钥离开内核，后续访问读到的是密文视图。

## 如何选择

  - **防篡改（只读系统分区、固件、容器镜像）** → dm-verity（常与 [squashfs
    与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md) 搭配）。
  - **多用户目录加密、手机/笔记本、可单独锁定** → fscrypt。
  - **整盘加密、含元数据与 swap** → [LUKS](0264_FileSystem_LUKS.md)。
  - 三者可叠加：dm-verity 保护系统，fscrypt 或 LUKS 保护数据。

## 注意

  - fscrypt 不加密 inode 元数据（大小、时间戳、权限）、目录项数量。
  - dm-verity 后根分区只读；更新要整体替换（A/B 分区、OTA，见 [OTA 升级 RAUC 与
    SWUpdate](0874_Linux_Embedded_OTA.md)）。
  - 密钥与根哈希的**信任来源**是关键，否则校验形同虚设。

## Reference

  - [内核文档
    dm-verity](https://docs.kernel.org/admin-guide/device-mapper/verity.html)
  - [内核文档 fscrypt](https://docs.kernel.org/filesystems/fscrypt.html)
