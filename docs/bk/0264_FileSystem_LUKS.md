-----

| Title     | FileSystem LUKS                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:40:37Z`                               |
| Updated @ | `2026-11-29T16:40:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/264) |

-----

# LUKS

LUKS（Linux Unified Key Setup）是 Linux 标准的**磁盘加密**方案，基于内核的
`dm-crypt`。磁盘、分区或文件被加密后，没有口令（或密钥）就无法读取，适合笔记本、移动硬盘和有合规要求的服务器，防止设备丢失时数据泄露。

## 工作原理

``` mermaid
flowchart LR
    U[用户输入口令] --> K["KDF 派生密钥 argon2 / pbkdf2"]
    K --> M["解锁 主密钥 master key（存放在 LUKS 头的密钥槽中）"]
    M --> D["dm-crypt 映射 /dev/mapper/name"]
    D --> F["文件系统 ext4 等 挂载使用"]
    D <--> P[("物理分区 /dev/sdb1 密文")]
```

图中：

  - 口令不直接加密数据，而是通过密钥派生函数（KDF）生成一个密钥，用来解开保存在 LUKS
    头里的**主密钥**；主密钥才真正加解密磁盘数据。
  - LUKS 头有最多 8（LUKS2 为 32）个**密钥槽**，每个槽可以有不同的口令或密钥文件，增删口令无需重新加密整盘。
  - 解锁后出现映射设备 `/dev/mapper/<name>`，对它格式化和挂载，写入的数据由 dm-crypt 透明加密后落到物理分区。
  - 关键结论：**LUKS 头一旦损坏且没有备份，数据永久无法恢复**。

## 创建加密分区

**会清除目标分区上的全部数据**，先确认设备名（见 [fdisk parted](0259_Tools_OS_fdisk.md)）。

``` bash
sudo apt install cryptsetup
sudo cryptsetup luksFormat /dev/sdb1                 # 初始化 LUKS（输入 YES 大写确认，设置口令）
sudo cryptsetup open /dev/sdb1 secure                # 解锁，映射为 /dev/mapper/secure
sudo mkfs.ext4 /dev/mapper/secure                    # 在映射设备上创建文件系统
sudo mkdir -p /mnt/secure
sudo mount /dev/mapper/secure /mnt/secure            # 挂载使用

# 使用完毕
sudo umount /mnt/secure
sudo cryptsetup close secure                         # 锁定
```

关于加密算法：默认 `aes-xts-plain64`、512 位密钥（256 位有效），无需修改。也可指定 `--type
luks2`（新版默认）。

## 密钥槽管理

``` bash
sudo cryptsetup luksDump /dev/sdb1                   # 查看头信息与槽位
sudo cryptsetup luksAddKey /dev/sdb1                 # 添加第二个口令
sudo cryptsetup luksAddKey /dev/sdb1 /root/keyfile   # 添加密钥文件
sudo cryptsetup luksChangeKey /dev/sdb1              # 修改口令
sudo cryptsetup luksRemoveKey /dev/sdb1              # 删除指定口令
sudo cryptsetup luksKillSlot /dev/sdb1 1             # 按槽号删除
```

## 备份 LUKS 头（强烈建议）

``` bash
sudo cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file sdb1.header
# 恢复
sudo cryptsetup luksHeaderRestore /dev/sdb1 --header-backup-file sdb1.header
```

头备份文件本身包含密钥槽，**用旧口令能解锁**，需妥善保管；若口令泄露后又修改了口令，旧头备份仍可被旧口令使用，应一并销毁。

## 开机自动解锁

`/etc/crypttab`（解锁）+ `/etc/fstab`（挂载）：

``` text
# /etc/crypttab：<名称> <设备> <密钥> <选项>
secure  UUID=xxxx-xxxx-xxxx  none            luks
data    UUID=yyyy-yyyy-yyyy  /root/data.key  luks,nofail
```

``` text
# /etc/fstab
/dev/mapper/secure  /mnt/secure  ext4  defaults,nofail  0  2
```

  - 密钥写 `none`：开机时提示输入口令。
  - 密钥写密钥文件路径：自动解锁（适用于数据盘，且密钥文件所在的根分区本身应已加密，权限 `chmod 600`，见
    [权限](0184_Linux_Permission.md)）。
  - 修改 crypttab 后，Debian 系 `sudo update-initramfs -u`。
  - 挂载与 fstab 见 [mount 与 fstab](0260_Tools_OS_mount.md)。

## 加密根分区

安装系统时在安装程序中勾选"加密磁盘（LUKS + LVM）"最简单。启动流程：UEFI 加载 GRUB → initramfs 提示输入口令
→ 解锁 → 挂载根分区。技术细节见 [initramfs](0361_Linux_Boot_initramfs.md)，与
[LVM](0131_Linux_LVM.md) 搭配是常见做法（LUKS 在下，LVM 在上）。

## 加密文件容器

不想加密整块盘时，可以创建一个加密的"文件盘"：

``` bash
dd if=/dev/zero of=vault.img bs=1M count=1024            # 1 GiB 的容器文件
sudo cryptsetup luksFormat vault.img
sudo cryptsetup open vault.img vault
sudo mkfs.ext4 /dev/mapper/vault
sudo mount /dev/mapper/vault /mnt/vault
```

## 性能与注意

  - 现代 CPU 支持 AES-NI 指令，加密的性能损耗通常很小（SSD 上约几个百分点）。
  - 查看基准：`cryptsetup benchmark`。
  - SSD 上启用 TRIM 需要在 `crypttab` 加 `discard` 选项，但会泄露哪些块是空闲的信息，需要权衡。
  - 加密对数据**静态保护**（设备断电/离线）有效；系统已解锁并运行时，管理员和恶意软件仍能读取数据。

## 与其他方案对比

| 方案                 | 层级       | 说明                              |
| ------------------ | -------- | ------------------------------- |
| LUKS/dm-crypt      | 块设备      | 整盘/分区透明加密，最通用                   |
| eCryptfs / fscrypt | 文件系统     | 按目录加密，文件名也可加密；ext4 原生支持 fscrypt |
| gocryptfs / EncFS  | FUSE 用户态 | 目录级加密，适合云同步前加密                  |
| VeraCrypt          | 跨平台      | 跨 Windows/macOS/Linux 的加密容器     |
| 自加密硬盘（SED）         | 硬件       | 由磁盘固件加密，口令管理依赖固件                |

## 常见问题

1.  **忘记口令**：无法恢复；这是加密的本意。有另一个密钥槽或头备份中的口令则可解锁。
2.  **`Device or resource busy`**：设备仍被挂载或使用，先 `umount`，用 `lsof` 检查，见
    [lsof](0252_Tools_Process_lsof.md)。
3.  **开机提示输入口令很多次**：crypttab 配置有误或 initramfs 未更新。
4.  **磁盘头被覆盖**：立刻停止写入，使用头备份恢复。
5.  **与 RAID 结合**：通常先 RAID（见 [RAID](0262_FileSystem_RAID.md)）再
    LUKS，这样只需一次加密。
6.  **迁移到新机器**：LUKS 分区与机器无关，在任意 Linux 上 `cryptsetup open` 即可。

## 相关文章

  - [LVM](0131_Linux_LVM.md)
  - [File System](0064_FileSystem.md)
  - [系统加固](0290_Security_Hardening.md)
  - [Security 总览](0123_Security.md)
