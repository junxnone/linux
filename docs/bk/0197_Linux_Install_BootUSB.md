-----

| Title     | Linux Install BootUSB                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:30Z`                               |
| Updated @ | `2026-11-29T16:04:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/197) |

-----

# 启动盘制作

安装或救援 Linux 都需要一个可启动的 U 盘。制作的本质是把 ISO 镜像写入 U 盘，使固件能从中引导。**写入会清除 U
盘上的所有数据**，操作前确认设备名。

## 准备

1.  下载 ISO（如 [Ubuntu](0120_Ubuntu.md) 官网）。
2.  校验镜像完整性：

<!-- end list -->

``` bash
sha256sum ubuntu-24.04-desktop-amd64.iso     # 与官网 SHA256SUMS 对比
```

3.  一个 8 GB 以上的 U 盘（桌面版）。

## 方案对比

| 工具                   | 平台            | 特点                              |
| -------------------- | ------------- | ------------------------------- |
| `dd`                 | Linux / macOS | 系统自带，原样写入，无界面，最灵活也最危险           |
| Rufus                | Windows       | 界面简单，支持 UEFI/GPT 选项，推荐          |
| balenaEtcher         | 跨平台           | 界面友好，自动校验                       |
| Ventoy               | 跨平台           | 一次安装，之后直接拷贝多个 ISO 到 U 盘，启动时菜单选择 |
| Startup Disk Creator | Ubuntu        | 桌面自带                            |

## Linux 下用 dd

``` bash
lsblk                                   # 确认 U 盘设备名，如 /dev/sdb（不是分区 sdb1）
sudo umount /dev/sdb*                   # 卸载已挂载分区
sudo dd if=ubuntu.iso of=/dev/sdb bs=4M status=progress conv=fsync
sync
```

其中：

  - `if`：输入文件，即 ISO 路径。
  - `of`：输出设备，整个 U 盘（如 `/dev/sdb`），**写错设备会毁掉数据**，请用 `lsblk` 核对容量和型号。
  - `bs=4M`：块大小，加快写入。
  - `status=progress`：显示进度；`conv=fsync`：写完后刷盘。

## Windows 下用 Rufus

1.  选择设备（U 盘）、镜像文件。
2.  分区类型：UEFI 机器选 GPT，旧机器选 MBR。
3.  点击"开始"，若提示选择写入模式，推荐"ISO 镜像模式"；若某些镜像引导失败再试"DD 镜像模式"。

## Ventoy：一盘多系统

``` bash
# 下载 Ventoy 后
sudo ./Ventoy2Disk.sh -i /dev/sdb     # 安装到 U 盘（会清空）
# 之后直接把多个 ISO 复制到 U 盘第一个分区即可
```

启动后出现菜单，选择 ISO 引导。适合经常装不同系统或带着救援盘的场景。

## 从 U 盘启动

下图展示使用启动盘的通用流程。

``` mermaid
flowchart LR
    A[插入 U 盘] --> B[开机按启动菜单键]
    B --> C[选择 UEFI: U 盘]
    C --> D{进入 Live 环境}
    D -->|安装| E[安装向导]
    D -->|试用或修复| F[救援 / 数据恢复]
```

图中：

  - 启动菜单键因厂商而异，常见为 F12、F10、F2、Esc、F9。
  - 选择带 `UEFI` 前缀的条目；若列表中有同一个 U 盘的两项，UEFI 机器选带 UEFI 的。
  - Live 环境不改动硬盘即可试用，也可用来修复无法启动的系统，见
    [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)。

## 常见问题

1.  **U 盘不被识别为启动项**：检查 Secure Boot 和分区表（GPT/MBR）与固件模式是否匹配。
2.  **启动黑屏**：尝试"Safe graphics"选项，或在引导参数中加 `nomodeset`。
3.  **写完 U 盘容量变小**：ISO 写入后分区结构被替换，无法直接存文件；重新格式化 U 盘即可恢复（`wipefs -a
    /dev/sdb` 后重建分区）。
4.  **校验失败**：重新下载并确认 `sha256sum`。

## 相关文章

  - [双系统](0196_Linux_Install_DualBoot.md)
  - [虚拟机安装](0194_Linux_Install_VM.md)
  - [升级系统](0089_Ubuntu_Upgrade.md)
