-----

| Title     | Linux Cloud Ceph                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:31Z`                               |
| Updated @ | `2026-12-07T03:40:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/905) |

-----

# Ceph 入门

**Ceph** 是开源**统一分布式存储**：同一集群提供**块存储（RBD）、文件存储（CephFS）、对象存储（RGW，S3/Swift
兼容）**，**无单点、可水平扩展、自愈**。底层基于 **RADOS** 与 **CRUSH 算法**（无中心元数据查找）。常用于
OpenStack、Kubernetes（**Rook**）、虚拟化存储。

## 架构

``` mermaid
flowchart TD
    C["客户端 RBD librbd CephFS 内核 或 FUSE RGW S3"] --> L["librados"]
    L --> R["RADOS 对象存储层"]
    R --> MON["MON 监视器 集群地图 Paxos 奇数个 3 或 5"]
    R --> OSD["OSD 每块磁盘一个守护进程 存数据 复制 恢复"]
    R --> MGR["MGR 管理 指标 模块 Dashboard"]
    R --> MDS["MDS CephFS 元数据 仅文件存储"]
```

图中：数据以**对象**存放在 OSD 上；客户端用 **CRUSH** 在本地计算对象位置，**不需要查元数据服务器**；MON
维护集群状态；MDS 仅 CephFS 需要。

## 数据放置

``` mermaid
flowchart LR
    A["对象 名字 哈希"] --> B["PG 放置组 pg_num 决定数量"]
    B -->|CRUSH 规则 故障域 host rack| C["一组 OSD 主 加 副本 3 副本 或 EC 4+2"]
```

图中：对象 → **PG（放置组）** → **CRUSH** 映射到一组
OSD；**故障域**（磁盘/主机/机架）决定副本的分布，保证单个主机/机架故障不丢数据。

| 概念            | 说明                                                                                     |
| ------------- | -------------------------------------------------------------------------------------- |
| **Pool**      | 逻辑池，指定副本数（`size 3`）或**纠删码**（EC，如 4+2 省空间），PG 数，CRUSH 规则                                |
| **PG**        | 数据分片单位，几十到几百 PG/OSD；`pg_autoscaler` 自动调整                                               |
| **CRUSH map** | 描述拓扑（root/datacenter/rack/host/osd）与放置规则                                               |
| **BlueStore** | OSD 后端存储，直接管理裸盘，元数据放 RocksDB（DB/WAL 可放 NVMe），见 [NVMe 驱动](0886_Linux_Driver_NVMeDrv.md) |
| 副本 vs EC      | 副本读写快、开销 3×；EC 空间效率高、写与恢复开销大                                                           |

## 部署（cephadm）

``` bash
curl --silent --remote-name --location https://download.ceph.com/rpm-reef/el9/noarch/cephadm ; chmod +x cephadm
sudo ./cephadm bootstrap --mon-ip 10.0.0.11                         # 初始化第一个节点（容器化部署 MON MGR Dashboard）
sudo cephadm shell -- ceph -s                                       # 集群状态：health、mon、osd、pgs、usage
ceph orch host add node2 10.0.0.12 ; ceph orch apply osd --all-available-devices      # 添加主机与所有空闲盘为 OSD
ceph osd tree ; ceph osd df ; ceph df ; ceph health detail
ceph osd pool create rbdpool 128 ; ceph osd pool application enable rbdpool rbd
rbd create rbdpool/vol1 --size 10G ; rbd map rbdpool/vol1 ; mkfs.ext4 /dev/rbd0 ; rbd ls rbdpool ; rbd snap create rbdpool/vol1@s1
ceph fs volume create myfs ; mount -t ceph 10.0.0.11:6789:/ /mnt -o name=admin,secret=...      # CephFS
radosgw-admin user create --uid=alice --display-name=Alice                                      # 对象存储用户（S3 密钥）
```

Kubernetes 中使用 Rook + Ceph CSI，见 [CSI 存储](0891_Linux_Cloud_CSI.md)。

## 运维要点

| 事项       | 说明                                                                                                                                                                   |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **健康状态** | `HEALTH_OK/WARN/ERR`；常见 WARN：`OSD down`、`pg degraded/undersized`、`nearfull/full`（默认 85%/95%）、`slow ops`、时钟偏差 `clock skew`（需 [NTP 与 chrony](0280_Tools_OS_chrony.md)） |
| 容量规划     | 利用率 \< 70–75%；单 OSD 故障后需有余量重平衡                                                                                                                                       |
| **故障恢复** | OSD 故障 → 自动 **recovery/backfill** 重建副本；限速（`osd_max_backfills`、`osd_recovery_max_active`）防影响业务，见 [磁盘 IO 打满案例](0694_Linux_Perf_CaseDiskIO.md)                          |
| 网络       | 前端（public）与后端（cluster）分离，25G+，MTU 9000，延迟低，见 [bridge 与 bonding](0576_Tools_Networks_BridgeBond.md)                                                                   |
| 硬件       | OSD 盘 NVMe/SSD/HDD 分层，DB/WAL 放 NVMe；MON 用小 SSD；**不要用 RAID**（让 Ceph 管冗余）                                                                                              |
| 升级       | `ceph orch upgrade start --ceph-version ...` 滚动                                                                                                                      |
| 监控       | Prometheus 模块（mgr 内置）+ Grafana，见 [Prometheus 与 Grafana](0630_Linux_Ops_Prometheus.md)                                                                                |
| 备份       | 副本不是备份：RBD 快照/镜像（`rbd-mirror`）、RGW 多站点，见 [3-2-1 备份策略](0609_Linux_Backup_321Rule.md)                                                                                  |

## 性能

``` bash
rados bench -p rbdpool 30 write --no-cleanup ; rados bench -p rbdpool 30 seq ; rados -p rbdpool cleanup
rbd bench --io-type write --io-size 4K --io-threads 32 --io-total 1G rbdpool/vol1
fio --ioengine=rbd --pool=rbdpool --rbdname=vol1 --rw=randwrite --bs=4k --iodepth=32 --runtime=30 --name=t       # 见 [fio](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)
ceph osd perf ; ceph tell osd.0 bench
```

| 影响因素  | 说明                |
| ----- | ----------------- |
| 副本写放大 | 3 副本写 = 3 次写 + 日志 |
| 网络延迟  | 同步复制，主 OSD 等待副本确认 |
| PG 数  | 太少不均衡、太多耗内存       |
| 小 IO  | 开销大，缓存/聚合         |
| 重平衡   | 添加盘/节点触发数据迁移，限速   |

## 与其他存储对比

| 项目  | Ceph        | [GlusterFS](0906_Linux_Cloud_GlusterFS.md) | NFS/本地 LVM |
| --- | ----------- | ------------------------------------------ | ---------- |
| 类型  | 块 + 文件 + 对象 | 文件（POSIX）                                  | 文件 / 块     |
| 扩展性 | 极强（PB）      | 好                                          | 有限         |
| 复杂度 | **高**       | 中                                          | 低          |
| 一致性 | 强一致         | 最终/可配                                      | —          |
| 场景  | 云/K8s/VM 存储 | 大文件共享、媒体                                   | 小规模        |

## Reference

  - [Ceph 文档](https://docs.ceph.com/)
  - [Rook](https://rook.io/)
