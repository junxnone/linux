---
Title | Linux Backup 321Rule
-- | --
Created @ | `2026-12-06T03:15:38Z`
Updated @| `2026-12-07T03:39:18Z`
Labels | ``
Edit @| [here](https://github.com/junxnone/linux/issues/609)

---
# 3-2-1 备份策略

**3-2-1 规则**：保留 **3 份**数据副本、使用 **2 种**不同存储介质、其中 **1 份**异地（离线）保存。现代扩展为 **3-2-1-1-0**：再加 1 份**离线/不可变**副本，且恢复验证 **0 错误**。

## 规则解读

| 数字 | 含义 | 例子 |
| -- | -- | -- |
| 3 | 1 份生产数据 + 2 份备份 | 服务器本机 + NAS + 云 |
| 2 | 两种介质/系统，避免同一类故障 | 本地磁盘 + 对象存储 |
| 1 | 一份异地 | 另一城市机房、云存储 |
| +1 | 一份离线/不可变 | 磁带、断开的 USB、S3 Object Lock |
| 0 | 恢复测试零错误 | 定期演练 |

```mermaid
flowchart LR
    P["生产数据 服务器"] --> B1["备份 1 本地 NAS 快速恢复"]
    P --> B2["备份 2 异地云对象存储"]
    B2 --> B3["不可变副本 Object Lock 防勒索"]
```

图中：本地备份用于**快速恢复**，异地备份应对**机房灾难**，不可变副本对抗**勒索软件和误删**。

## RPO 与 RTO

| 指标 | 含义 | 决定 |
| -- | -- | -- |
| RPO（恢复点目标） | 最多能容忍丢失多久的数据 | 备份频率 |
| RTO（恢复时间目标） | 多久内必须恢复服务 | 备份方式与演练 |

$$RPO \le T_{backup}$$

其中：

- $RPO$ 是业务可接受的最大数据丢失时间；
- $T_{backup}$ 是两次备份之间的间隔，例如每天备份则最多丢一天数据。

## 备份类型

| 类型 | 说明 | 空间 | 恢复 |
| -- | -- | -- | -- |
| 完整 | 全量复制 | 大 | 最快最简单 |
| 增量 | 只备份上次（任意类型）以来变化 | 最小 | 需要链上所有备份 |
| 差异 | 备份上次**完整**以来变化 | 中 | 完整 + 最近差异 |
| 快照（去重） | 每次看起来都是完整的 | 小 | 简单，见 [restic](0606_Linux_Backup_restic.md) |

## 实施清单

1. **盘点**：哪些数据重要（数据库、配置、用户文件、密钥），分级确定 RPO/RTO。
2. **自动化**：定时备份，不靠人记，见 [systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md)、[crontab](0071_Tools_TaskSchedule_crontab.md)。
3. **加密**：异地与云备份必须加密（restic/borg 内置，或 [LUKS](0264_FileSystem_LUKS.md)）。
4. **隔离**：备份凭据与生产分离，使用 append-only 防止被删除。
5. **监控**：备份成功/失败/大小异常告警。
6. **演练**：每季度至少一次**完整恢复**测试，记录耗时。
7. **文档**：恢复步骤文档化，密钥和口令多处保管。

## 常见误区

- **RAID 不是备份**：不防误删、勒索、逻辑损坏。
- **快照不是备份**：与原数据同一存储，见 [快照](0293_Linux_Backup_Snapshot.md)。
- **同步（rsync/网盘）不是备份**：错误删除会被同步，需保留历史版本。
- 只备份文件不备份数据库一致性，见 [数据库备份与恢复](0610_Linux_Backup_Database.md)。
- 从未恢复验证过。

## 工具

[rsync](0044_Tools_Remote_rsync.md)、[tar 备份](0292_Linux_Backup_tar.md)、[restic](0606_Linux_Backup_restic.md)、[borg](0607_Linux_Backup_borg.md)、[rsnapshot](0608_Linux_Backup_rsnapshot.md)、云厂商快照、Veeam、Bacula。

## Reference

- [US-CERT: Data Backup Options](https://www.cisa.gov/news-events/news/data-backup-options)



