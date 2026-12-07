-----

| Title     | Linux Driver SCSI                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:43Z`                               |
| Updated @ | `2026-12-07T03:47:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/885) |

-----

# SCSI 子系统

**SCSI（Small Computer System Interface）** 在 Linux 里不仅是 SCSI
硬件：**SATA（libata）、SAS、USB 存储、iSCSI、光纤通道、UFS、virtio-scsi** 都**复用
SCSI 子系统**，磁盘显示为 `/dev/sdX`。它把"存储设备"抽象为**主机适配器 → 通道/目标/LUN**。

## 三层架构

``` mermaid
flowchart TD
    A["上层驱动 sd 磁盘 sr 光驱 st 磁带 sg 通用 ses"] --> B["SCSI 中层 scsi_mod 命令构造 错误恢复 超时 重试 设备扫描 队列"]
    B --> C["下层 主机适配器驱动 HBA libata ahci megaraid_sas mpt3sas qla2xxx usb-storage iscsi_tcp UFS virtio_scsi"]
    C --> D["硬件 磁盘 SSD 磁带 阵列 LUN"]
    E["块层 blk-mq"] --> A
```

图中：块层请求先到 **sd** 等上层驱动（把请求转成 **SCSI 命令 CDB**），中层负责**队列、错误处理、超时、设备发现**，下层
**HBA 驱动**把 CDB 发给硬件。

## 寻址

``` bash
lsscsi -s                                           # [H:C:T:L] 类型 厂商 型号 版本 设备 大小
# [2:0:0:0]  disk  ATA  Samsung SSD 860  4B6Q  /dev/sda  500GB      主机 通道 目标 LUN
ls /sys/class/scsi_host/ ; ls /sys/class/scsi_device/ ; ls -l /dev/disk/by-path/ /dev/disk/by-id/
cat /sys/class/scsi_host/host2/proc_name ; cat /sys/block/sda/device/{vendor,model,rev,state,queue_depth,timeout,eh_timeout}
sudo sg_inq /dev/sda ; sudo sg_readcap /dev/sda ; sudo sg_logs /dev/sda ; sudo sg_vpd /dev/sda     # sg3_utils：直接发 SCSI 命令
```

| 字段          | 含义                          |
| ----------- | --------------------------- |
| **H**ost    | HBA 实例号（scsi\_host）         |
| **C**hannel | 总线通道                        |
| **T**arget  | 目标 ID（SAS 地址映射成 target）     |
| **L**UN     | 逻辑单元号（一个目标可有多个 LUN，如存储阵列的卷） |

## 设备扫描与热插拔

``` bash
echo "- - -" | sudo tee /sys/class/scsi_host/host2/scan           # 重新扫描主机（通配 通道/目标/LUN）
echo 1 | sudo tee /sys/block/sdb/device/rescan                     # 重读容量（在线扩盘后）
echo 1 | sudo tee /sys/block/sdb/device/delete                     # 从系统移除设备（拔盘前）
sudo rescan-scsi-bus.sh -a                                          # sg3_utils 脚本
echo "scsi add-single-device 2 0 1 0" | sudo tee /proc/scsi/scsi   # 旧接口（已不推荐）
```

## 命令与错误处理

SCSI 命令（**CDB**）如 `READ(10/16)`、`WRITE`、`SYNCHRONIZE
CACHE`（flush）、`UNMAP`（TRIM）、`INQUIRY`、`TEST UNIT READY`、`REPORT
LUNS`；响应含 **status** 与 **sense data**（`KEY/ASC/ASCQ`，如 `MEDIUM
ERROR`、`UNIT ATTENTION`）。

``` bash
dmesg | grep -iE 'sd [0-9:]+|scsi|I/O error|sense|Medium Error|timing out|task abort'
# 典型：sd 2:0:0:0: [sda] tag#13 FAILED Result: hostbyte=DID_OK driverbyte=DRIVER_SENSE
#       sd 2:0:0:0: [sda] Sense Key : Medium Error [current]  ... Unrecovered read error
```

**错误恢复（SCSI EH，`scsi_eh_*` 线程）**：命令超时（`/sys/block/sdX/device/timeout`，默认
30s）→ 中止（task abort）→ 复位设备（LUN reset）→ 复位目标 →
复位总线/主机；每一层失败再升级，所以**故障盘会卡住整个
HBA**（其他盘 IO 延迟数十秒），见 [进程状态 D 与
Z](0560_Tools_Process_State.md)、[服务器卡顿排查案例](0691_Linux_Perf_CaseSlow.md)。

``` bash
echo 10 | sudo tee /sys/block/sda/device/timeout                    # 缩短命令超时，让故障盘更快被移除
echo 5  | sudo tee /sys/block/sda/device/eh_timeout
sudo smartctl -a /dev/sda ; sudo smartctl -l error /dev/sda          # 底层 ATA 错误，见 [SMART 磁盘健康](0263_Tools_OS_smartctl.md)
```

## 驱动框架（下层 HBA）

``` c
static struct scsi_host_template my_sht = {
    .module = THIS_MODULE, .name = "myhba", .proc_name = "myhba",
    .queuecommand = my_queuecommand,       // 核心：把 scsi_cmnd 提交到硬件，完成时 scsi_done(cmd)（blk-mq 已集成）
    .eh_abort_handler = my_abort, .eh_device_reset_handler = my_dev_reset, .eh_host_reset_handler = my_host_reset,
    .can_queue = 128, .this_id = -1, .sg_tablesize = 64, .max_sectors = 1024, .cmd_per_lun = 32,
    .track_queue_depth = 1, .shost_groups = my_shost_groups,
};
shost = scsi_host_alloc(&my_sht, sizeof(struct my_hba));
shost->max_id = 16; shost->max_lun = 8; shost->nr_hw_queues = 4;                         // 多队列，见 [blk-mq 多队列块层](0746_Linux_Kernel_BlkMq.md)
scsi_add_host(shost, &pdev->dev); scsi_scan_host(shost);
// queuecommand 中：scsi_dma_map(cmd) → 填硬件描述符 → 提交；完成中断：scsi_dma_unmap(cmd); cmd->result = DID_OK << 16; scsi_done(cmd);
```

## SCSI 传输类（transport）

`scsi_transport_*` 为不同传输提供统一管理与
sysfs：**FC**（`/sys/class/fc_host`）、**SAS**（`/sys/class/sas_*`）、**iSCSI**（`/sys/class/iscsi_*`）、**SRP**、**SPI**。

``` bash
iscsiadm -m discovery -t st -p 10.0.0.5 ; iscsiadm -m node -T iqn... -p 10.0.0.5 --login          # iSCSI 登录，磁盘出现为 /dev/sdX
ls /sys/class/fc_host/host*/{port_name,port_state,speed} ; ls /sys/class/sas_phy/
multipath -ll ; lsblk -f                                                                          # 多路径，见 [RAID 与 dm 驱动](0889_Linux_Driver_DMRAID.md)
```

## 与 libata、NVMe

| 栈                            | 说明                                                                                               |
| ---------------------------- | ------------------------------------------------------------------------------------------------ |
| **SATA/PATA**                | `libata` 作为 SCSI 下层 HBA 驱动，**ATA 命令 ↔ SCSI 命令转换**，见 [libata 与 SATA](0887_Linux_Driver_libata.md) |
| **NVMe**                     | **不经过 SCSI**，使用独立 NVMe 驱动（见 [NVMe 驱动](0886_Linux_Driver_NVMeDrv.md)），所以是 `/dev/nvme0n1`          |
| **virtio-scsi / virtio-blk** | 虚拟机存储，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md)                                                 |
| **UFS**                      | 手机存储，使用 SCSI 命令集，见 [UFS 与 eMMC](0888_Linux_Driver_UFSeMMC.md)                                    |

## 常用工具

`lsscsi`、`sg3_utils`（`sg_*`）、`scsitools`、`smartctl`、`sdparm`（读写设备页：写缓存
WCE）、`hdparm`（ATA）、`multipath-tools`、`iscsiadm`；块设备框架见
[块设备驱动](0884_Linux_Driver_BlockDev.md)。

## Reference

  - [内核文档 SCSI](https://docs.kernel.org/scsi/index.html)
  - [The Linux SCSI Generic (sg) HOWTO](https://sg.danny.cz/sg/)
