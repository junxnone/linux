-----

| Title     | Linux Cloud GlusterFS                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:56:38Z`                               |
| Updated @ | `2026-12-06T04:56:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/906) |

-----

# GlusterFS

**GlusterFS**
是**横向扩展的分布式文件系统**：把多台服务器的本地目录（**brick**）聚合成一个统一的**命名空间卷（volume）**，客户端通过
**FUSE/NFS/SMB** 挂载，**无中心元数据服务器**（弹性哈希算法定位文件）。适合**大文件、媒体、备份、共享目录**。

## 概念

``` mermaid
flowchart TD
    C["客户端 FUSE glusterfs 挂载 或 NFS Ganesha 或 Samba"] --> V["Volume 卷 vol1"]
    V --> B1["Brick 1 server1 /data/brick1"]
    V --> B2["Brick 2 server2 /data/brick2"]
    V --> B3["Brick 3 server3 /data/brick3"]
    B1 --- B2
    B2 --- B3
```

图中：**Brick** 是服务器上的一个导出目录（通常是独立磁盘上的 XFS，见 [XFS
实现](0743_Linux_Kernel_XFS.md)）；多个 brick 组成卷；文件按哈希分布在 brick
上，客户端直接定位。

## 卷类型

| 类型                         | 说明                                      |
| -------------------------- | --------------------------------------- |
| **Distributed**            | 文件分散在各 brick，**无冗余**，容量叠加               |
| **Replicated（副本）**         | 每个文件多份（`replica 3` 推荐，3 副本防脑裂），冗余、读加速   |
| **Distributed-Replicated** | 先复制再分布，最常用                              |
| **Dispersed（纠删码）**         | `disperse 6 redundancy 2`，省空间           |
| Arbiter                    | `replica 2 + arbiter 1`：仲裁盘只存元数据，防脑裂省空间 |
| Striped（已废弃）→ **Sharding** | 大文件按分片分布                                |

## 部署与使用

``` bash
# 所有节点
sudo apt install glusterfs-server ; sudo systemctl enable --now glusterd
sudo mkfs.xfs -i size=512 /dev/sdb1 ; sudo mkdir -p /data/brick1 ; sudo mount /dev/sdb1 /data/brick1     # brick 建议独立 XFS 卷，见 [LVM](0131_Linux_LVM.md)
# 任一节点：组建可信池并创建卷
sudo gluster peer probe server2 ; sudo gluster peer probe server3 ; sudo gluster peer status
sudo gluster volume create vol1 replica 3 server1:/data/brick1/vol1 server2:/data/brick1/vol1 server3:/data/brick1/vol1
sudo gluster volume start vol1 ; sudo gluster volume info vol1 ; sudo gluster volume status vol1 detail
# 客户端
sudo apt install glusterfs-client ; sudo mount -t glusterfs server1:/vol1 /mnt/gluster
# /etc/fstab：server1:/vol1  /mnt/gluster  glusterfs  defaults,_netdev,backup-volfile-servers=server2:server3  0 0
```

## 调优与功能

``` bash
sudo gluster volume set vol1 performance.cache-size 1GB
sudo gluster volume set vol1 performance.io-thread-count 32
sudo gluster volume set vol1 network.ping-timeout 10
sudo gluster volume set vol1 features.shard on ; sudo gluster volume set vol1 features.shard-block-size 64MB     # 大文件 / VM 镜像
sudo gluster volume set vol1 cluster.quorum-type auto                                                            # 防脑裂
sudo gluster volume add-brick vol1 replica 3 s4:/b s5:/b s6:/b ; sudo gluster volume rebalance vol1 start       # 扩容 + 重平衡
sudo gluster volume heal vol1 info ; sudo gluster volume heal vol1 full                                          # 自愈状态
sudo gluster snapshot create snap1 vol1 no-timestamp ; sudo gluster volume geo-replication ...                    # 快照（需 LVM thin）、异地复制
```

## 运维重点

| 事项                  | 说明                                                                                                      |
| ------------------- | ------------------------------------------------------------------------------------------------------- |
| **自愈（self-heal）**   | brick 恢复后自动同步副本；`heal info` 查看待修复条目                                                                     |
| **脑裂（split-brain）** | 副本数据分叉（网络分区后各自写入）：用 `replica 3`/arbiter + quorum；已有脑裂需手工选择副本：`gluster volume heal vol1 split-brain ...` |
| 小文件性能差              | 元数据操作多（lookup、stat），`readdir-ahead`、`nl-cache`、`md-cache`；大量小文件场景不适合                                    |
| 网络                  | 万兆起步，专用存储网，见 [ethtool](0575_Tools_Networks_ethtool.md)                                                  |
| 文件系统                | brick 用 XFS（`inode size=512` 存放扩展属性）；SELinux 标签                                                         |
| 监控                  | `gluster volume status`、`profile`（`gluster volume profile vol1 start/info`）、Prometheus exporter         |
| 项目状态                | 社区活跃度下降，Red Hat 已停止商用支持 Gluster Storage；新项目考虑 [Ceph 入门](0905_Linux_Cloud_Ceph.md)（CephFS）或 NFS/对象存储     |

## 对比

| 项目     | GlusterFS    | CephFS       |
| ------ | ------------ | ------------ |
| 元数据    | 无中心（哈希）      | MDS 集群       |
| 一致性/语义 | POSIX，副本最终一致 | POSIX，强一致    |
| 小文件    | 较差           | 较好（MDS 缓存）   |
| 复杂度    | 低（部署简单）      | 高            |
| 生态     | 萎缩           | 活跃（Rook/K8s） |

K8s 使用 Gluster 的 in-tree 插件已被移除，现用 CSI 或改用 NFS/Ceph，见 [CSI
存储](0891_Linux_Cloud_CSI.md)、[NFS](0238_Tools_Remote_NFS.md)、[Samba](0046_Tools_Remote_Samba.md)。

## Reference

  - [GlusterFS 文档](https://docs.gluster.org/)
