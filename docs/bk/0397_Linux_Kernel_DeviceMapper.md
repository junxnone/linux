-----

| Title     | Linux Kernel DeviceMapper                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:31:33Z`                               |
| Updated @ | `2026-11-30T02:31:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/397) |

-----

# device mapper

**device
mapper（dm）**是内核的**块设备映射框架**：它把一个或多个底层块设备，**通过一张映射表**映射成新的虚拟块设备（`/dev/dm-N`，通常以
`/dev/mapper/<name>` 访问）。LVM、LUKS 磁盘加密、软件
RAID（dm-raid）、多路径、Docker/Podman 的 thin provisioning
存储、dm-verity（Android/ChromeOS 完整性校验）都建立在它之上。用户态工具见
[LVM](0131_Linux_LVM.md)、[LUKS 磁盘加密](0264_FileSystem_LUKS.md)。

## 工作原理

``` mermaid
flowchart TD
    A["上层：文件系统 或 应用 访问 /dev/mapper/vg0-data"] --> B["device mapper 虚拟设备 dm-0"]
    B --> C["映射表：每一段 起始扇区 长度 target 参数"]
    C --> D["target 驱动：linear striped crypt snapshot thin mirror raid cache multipath verity ..."]
    D --> E["底层块设备：/dev/sda2 /dev/sdb1 /dev/nvme0n1p3"]
```

图中：

  - dm 设备本身**不存数据**，只是一张**映射表**：把虚拟设备的每段扇区区间交给某个
    \*\*target（目标驱动）\*\*处理，target
    决定如何转发到底层设备（直接转发、条带化、加解密、写时复制……）。
  - 多个 dm 设备可以**堆叠**：例如 `LUKS（dm-crypt）→ LVM 逻辑卷（dm-linear）→ 物理磁盘`。
  - 内核只提供映射机制与 target
    实现，**策略和元数据管理**（如何创建卷、保存配置）在用户空间（LVM2、cryptsetup、multipath-tools），通过
    `libdevmapper` 与 `ioctl` 配置内核。

## 映射表格式

每一行定义一段映射：

``` text
<起始扇区> <长度扇区数> <target 名> <target 参数...>
```

``` bash
sudo dmsetup ls                              # 列出 dm 设备：名称 (主:次)
sudo dmsetup ls --tree                       # 树形，显示堆叠关系
sudo dmsetup info vg0-data                   # 状态、打开计数、UUID
sudo dmsetup table vg0-data                  # 映射表
# 0 2097152 linear 8:2 2048                  含义：虚拟设备 0–2097151 扇区 映射到 设备 8:2（sda2）从扇区 2048 开始
sudo dmsetup status vg0-data
ls -l /dev/mapper/ /dev/dm-*
lsblk                                         # 显示 lvm / crypt 类型，见 lscpu lsmem lsblk
```

手动创建一个 linear 映射（理解原理，不建议用于生产）：

``` bash
echo "0 204800 linear /dev/sdb1 0" | sudo dmsetup create demo     # 前 100 MiB 映射为 /dev/mapper/demo
sudo mkfs.ext4 /dev/mapper/demo && sudo mount /dev/mapper/demo /mnt
sudo umount /mnt && sudo dmsetup remove demo
```

## 常见 target

| target                                        | 作用                        | 使用者                                                                     |
| --------------------------------------------- | ------------------------- | ----------------------------------------------------------------------- |
| `linear`                                      | 线性映射到另一设备的一段              | LVM 普通逻辑卷                                                               |
| `striped`                                     | 条带化跨多个设备（类似 RAID 0）       | LVM 条带卷                                                                 |
| `mirror`、`raid`                               | 镜像、RAID 1/4/5/6/10        | LVM RAID、dmraid（与 md 同一实现 `dm-raid`）                                    |
| `snapshot`、`snapshot-origin`、`snapshot-merge` | 传统快照：写时复制保存旧数据            | LVM 快照，见 [快照](0293_Linux_Backup_Snapshot.md)                            |
| `thin`、`thin-pool`                            | **精简配置**：按需分配，支持高效快照      | LVM thin、Docker devicemapper 存储驱动（旧）                                    |
| `crypt`                                       | 块设备透明**加解密**（AES-XTS 等）   | LUKS/cryptsetup，见 [LUKS 磁盘加密](0264_FileSystem_LUKS.md)                  |
| `integrity`                                   | 数据完整性校验/元数据               | dm-integrity                                                            |
| `verity`                                      | 只读**哈希树**完整性校验（启动时验证）     | Android、ChromeOS、安全启动，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md) |
| `cache`、`writecache`、`dm-cache`               | 用 SSD 缓存慢盘                | LVM cache                                                               |
| `multipath`                                   | 多路径：同一 LUN 的多条链路故障切换/负载均衡 | SAN 存储，multipathd                                                       |
| `zero`、`error`、`delay`、`flakey`               | 测试用：全零、总是出错、延迟、间歇故障       | 故障注入/测试                                                                 |
| `linear` + `crypt` 等堆叠                        | 组合                        | 全盘加密 + LVM                                                              |

## 与 LVM 的关系

LVM 把**物理卷（PV）→ 卷组（VG）→ 逻辑卷（LV）**的元数据存在磁盘上；激活时，LVM2 工具**读取元数据，生成 dm
映射表**交给内核：

``` bash
sudo lvs -o +devices                         # 逻辑卷及其底层设备
sudo dmsetup table vg0-data                  # LVM 生成的 dm 表（linear/striped/...）
sudo vgchange -ay                            # 激活卷组 = 创建对应 dm 设备
sudo lvcreate -L 10G -n data vg0             # 创建 LV：写元数据 + 创建 dm 设备
```

即：**LVM 是用户态的卷管理器，device mapper 是内核里的执行引擎**，见
[LVM](0131_Linux_LVM.md)。同理 `cryptsetup open` 创建 `crypt` target。

## 设备命名与 udev

  - 内核创建 `/dev/dm-N`（N 为序号，不稳定）；**udev**（`dm` 规则与 `libdevmapper` 的 udev
    同步）创建稳定符号链接：`/dev/mapper/<name>`、`/dev/<vg>/<lv>`、`/dev/disk/by-id/dm-name-*`、`by-uuid`
    等，见 [udev 规则](0438_Driver_Model_udev.md)。
  - 在 `/etc/fstab` 中应使用 `UUID=` 或 `/dev/mapper/<name>`，不要用 `/dev/dm-N`，见
    [mount 与 fstab](0260_Tools_OS_mount.md)。
  - 启动早期需要的 dm 设备（根在 LVM/加密上）由 [initramfs](0361_Linux_Boot_initramfs.md)
    激活。

## I/O 路径与性能

dm 设备是块层中的**堆叠设备**：上层 bio → dm 层按映射表**重写目标设备与扇区**（`bio` 克隆/重定向）→
提交给下层设备，见 [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)。

| 影响               | 说明                                                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `linear`         | 开销极小（仅地址换算）                                                                                                             |
| `crypt`          | 需要 CPU 加解密；AES-NI 下开销很小，无硬件加速时明显；多队列/`same_cpu_crypt`/`no_read_workqueue` 选项优化延迟，见 [LUKS 磁盘加密](0264_FileSystem_LUKS.md) |
| 快照（旧 `snapshot`） | 写放大（首次写某块需复制旧数据），快照越多越慢；用 thin 快照改善                                                                                     |
| `thin`           | 元数据与按需分配有开销；需要监控池使用率，**池写满会导致不可预期的错误**                                                                                  |
| 多层堆叠             | 每层增加少量延迟与复制；注意 `iostat -N` 同时显示 dm 与底层设备，**避免重复计数**，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)                       |

## 常用排错

``` bash
sudo dmsetup ls --tree                       # 谁依赖谁；卸载前需先移除上层
sudo dmsetup remove -f name                  # 强制移除（设备忙时 -f；小心）
sudo lsof +D /mnt/xxx                        # 占用者，见 lsof 文章
sudo dmsetup status                          # 各 target 状态（thin 池的使用率、crypt 状态、raid 同步进度）
sudo dmsetup message vg0-pool 0 'reserve_metadata_snap'     # target 特定消息（高级）
dmesg -T | grep -iE 'device-mapper|dm-|thin|crypt'          # 见 dmesg 文章
sudo dmsetup udevcomplete_all                # udev 同步卡住时的恢复
```

| 现象                                                            | 原因与处理                                                                    |
| ------------------------------------------------------------- | ------------------------------------------------------------------------ |
| `device-mapper: remove ioctl failed: Device or resource busy` | 设备仍被挂载/打开/被上层 dm 依赖；`dmsetup ls --tree`、`lsof`、`fuser -vm`，先卸载与移除上层      |
| `device-mapper: table: ... mismatch`                          | 映射表与底层设备大小/参数不符，检查 `dmsetup table`                                       |
| thin 池满，I/O 错误                                                | 监控 `lvs` 的 `Data%`/`Meta%`，及时扩容；`lvextend`                               |
| 激活失败（缺失 PV）                                                   | `vgchange -ay --partial` 抢救，见 [系统恢复与救援模式](0294_Linux_Backup_Recovery.md) |
| 启动时找不到加密/LVM 根                                                | initramfs 缺工具/配置，见 [initramfs](0361_Linux_Boot_initramfs.md)             |

## 与其他栈的关系

| 技术                  | 关系                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------- |
| `md`（mdadm 软件 RAID） | 另一套实现（`drivers/md/`），与 dm 并列；`dm-raid` 复用 md 的 RAID 代码，见 [RAID](0262_FileSystem_RAID.md) |
| Btrfs/ZFS           | 文件系统自带卷管理，不依赖 dm                                                                         |
| `bcache`            | 另一种块缓存方案（非 dm）                                                                           |
| 容器存储                | overlayfs（文件级）为主；devicemapper 存储驱动已弃用，见 [镜像与容器](0296_Linux_Container_Docker_Image.md)    |
| 多路径                 | `dm-multipath` + `multipathd`，SAN 环境必备                                                   |

## 常见问题

1.  **`/dev/dm-0` 是什么**：某个 dm 设备的内核名，对应 `/dev/mapper/` 下的某个名字（`ls -l
    /dev/mapper`）。
2.  **LVM 与 device mapper 重复统计 I/O**：`iostat` 同时显示逻辑卷和物理盘，别把两份相加。
3.  **想知道 `dm-3` 是哪个卷**：`dmsetup info -c`、`lsblk`、`ls -l
    /sys/block/dm-3/dm/name`。
4.  **`dmsetup create` 手工创建的映射重启丢失**：dm 映射不持久，由 LVM/cryptsetup
    的元数据或启动脚本重新创建。
5.  **能否在线调整大小**：LVM 的 `lvextend` + 文件系统扩展可在线；缩小需卸载。

## 相关文章

  - [LVM](0131_Linux_LVM.md)
  - [LUKS 磁盘加密](0264_FileSystem_LUKS.md)
  - [块层与 I/O 调度](0395_Linux_Kernel_BlockLayer.md)
  - [RAID](0262_FileSystem_RAID.md)
