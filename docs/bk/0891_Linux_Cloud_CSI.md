-----

| Title     | Linux Cloud CSI                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:54:51Z`                               |
| Updated @ | `2026-12-07T03:40:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/891) |

-----

# CSI 存储

**CSI（Container Storage Interface）** 是容器编排的存储插件标准：存储厂商实现 CSI
驱动，Kubernetes 通过 **PV/PVC/StorageClass** 按需**动态创建、挂载、扩容、快照**卷，无需修改
K8s 核心。

## 对象关系

``` mermaid
flowchart LR
    A["Pod 引用 PVC"] --> B["PVC 申请 容量 访问模式 StorageClass"]
    B -->|动态供给| C["StorageClass 指定 CSI provisioner 与参数"]
    C --> D["CSI Controller 创建 卷 云盘 Ceph RBD NFS 子目录"]
    D --> E["PV 持久卷 绑定 PVC"]
    E --> F["CSI Node 插件 在节点 attach 格式化 挂载 到 Pod 目录"]
```

图中：用户只写 PVC；StorageClass 触发 CSI controller **创建后端卷并生成 PV**；Pod 调度到节点后
CSI node 插件完成**挂载**。

``` yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata: { name: fast }
provisioner: ebs.csi.aws.com            # 或 rbd.csi.ceph.com / nfs.csi.k8s.io / local-path
parameters: { type: gp3 }
allowVolumeExpansion: true
volumeBindingMode: WaitForFirstConsumer # 等 Pod 调度后再创建（拓扑感知）
reclaimPolicy: Delete
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data }
spec: { accessModes: [ReadWriteOnce], storageClassName: fast, resources: { requests: { storage: 20Gi } } }
```

| 访问模式 | 含义                |
| ---- | ----------------- |
| RWO  | 单节点读写（块存储）        |
| ROX  | 多节点只读             |
| RWX  | 多节点读写（NFS、CephFS） |
| RWOP | 单 Pod 读写          |

## CSI 组件

| 组件            | 说明                                                                                            |
| ------------- | --------------------------------------------------------------------------------------------- |
| Controller 服务 | CreateVolume/DeleteVolume、Attach、Snapshot、Expand（常以 Deployment 运行）                            |
| Node 服务       | NodeStage/NodePublish：格式化（ext4/xfs，见 [ext4 xfs btrfs](0261_FileSystem_Types.md)）与挂载，DaemonSet |
| Sidecar       | `external-provisioner`、`attacher`、`resizer`、`snapshotter`、`node-driver-registrar`             |
| 接口            | gRPC：Identity / Controller / Node                                                             |

## 常用操作

``` bash
kubectl get sc,pv,pvc ; kubectl describe pvc data ; kubectl get volumeattachments
kubectl patch pvc data -p '{"spec":{"resources":{"requests":{"storage":"50Gi"}}}}'     # 在线扩容（需 allowVolumeExpansion）
# 快照：VolumeSnapshot / VolumeSnapshotClass
kubectl get volumesnapshot ; kubectl get csidrivers ; kubectl get csinodes
```

## 选型

| 类型  | 方案                                               | 特点                                       |
| --- | ------------------------------------------------ | ---------------------------------------- |
| 云盘  | AWS EBS、GCE PD、阿里云盘 CSI                          | RWO，高可用，性能受云盘规格                          |
| 分布式 | **Ceph RBD/CephFS（Rook）**、Longhorn、OpenEBS       | 自建，见 [Ceph 入门](0905_Linux_Cloud_Ceph.md) |
| NFS | `nfs-subdir-external-provisioner`、csi-driver-nfs | RWX，见 [NFS](0238_Tools_Remote_NFS.md)    |
| 本地盘 | local-path、TopoLVM                               | 性能最好，节点绑定，见 [LVM](0131_Linux_LVM.md)     |

## 排错

| 现象                                                 | 原因                                                                       |
| -------------------------------------------------- | ------------------------------------------------------------------------ |
| PVC 一直 `Pending`                                   | 没有默认 StorageClass、provisioner 未运行、拓扑/配额                                  |
| Pod `ContainerCreating`：`MountVolume.SetUp failed` | 节点缺文件系统工具、多路径、权限（`fsGroup`）、卷仍被旧节点占用（RWO）                                |
| 删除 PVC 卡 `Terminating`                             | 仍被 Pod 使用（保护 finalizer）                                                  |
| IO 慢                                               | 后端性能、`fsync`，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)                  |
| 数据丢失                                               | `reclaimPolicy: Delete`、无备份，见 [3-2-1 备份策略](0609_Linux_Backup_321Rule.md) |

## Reference

  - [CSI 规范](https://github.com/container-storage-interface/spec)
  - [K8s 存储](https://kubernetes.io/docs/concepts/storage/)
