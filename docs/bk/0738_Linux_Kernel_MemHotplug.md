-----

| Title     | Linux Kernel MemHotplug                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:09Z`                               |
| Updated @ | `2026-12-07T03:52:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/738) |

-----

# 内存热插拔

**内存热插拔（memory hotplug）** 允许在系统运行时**添加或移除内存**：服务器 DIMM 热插拔、云主机在线扩容（虚拟机
balloon、virtio-mem）、CXL 内存池接入。内核把物理内存划分为**内存块（memory
block）**，每个块可单独上线（online）/下线（offline）。

## 概念

| 概念                           | 说明                                             |
| ---------------------------- | ---------------------------------------------- |
| memory block                 | 内存热插拔的最小单位，默认 128MB（x86-64），`block_size_bytes` |
| online / offline             | 块是否交给内核伙伴系统使用                                  |
| ZONE\_NORMAL / ZONE\_MOVABLE | 上线时可选区域：Movable 区只放**可迁移页**，**才能保证之后可以下线**     |
| 物理热插拔（add）                   | 固件/ACPI 通知新增物理内存                               |
| 逻辑上下线                        | 在 sysfs 里控制块状态                                 |

## 操作

``` bash
ls /sys/devices/system/memory/ | head                  # memory0, memory1 ...
cat /sys/devices/system/memory/block_size_bytes        # 8000000 = 128MB
cat /sys/devices/system/memory/memory42/state          # online / offline
cat /sys/devices/system/memory/memory42/valid_zones    # Movable / Normal
echo online_movable | sudo tee /sys/devices/system/memory/memory42/state     # 上线到 Movable 区
echo online | sudo tee /sys/devices/system/memory/memory42/state
echo offline | sudo tee /sys/devices/system/memory/memory42/state            # 迁移走页面后下线
cat /sys/devices/system/memory/auto_online_blocks      # 新块自动上线策略 offline / online / online_movable
echo online_movable | sudo tee /sys/devices/system/memory/auto_online_blocks
lsmem -a ; lsmem --summary                              # 内存块列表与汇总
free -m
```

## 下线流程

``` mermaid
flowchart TD
    A["offline 请求某块"] --> B["隔离该块 阻止新分配"]
    B --> C["迁移块内 可移动页 到其他内存 页缓存 匿名页"]
    C --> D{"全部迁移成功"}
    D -->|是| E["块进入 offline 可物理移除"]
    D -->|否 存在不可移动页 如内核 slab pin 页| F["失败 EBUSY 回滚"]
```

图中：块内如果有**不可迁移**的页（内核分配、被长期 pin 的页），下线就会失败。这就是为什么**需要热移除的内存应只放在
ZONE\_MOVABLE**。

## 使用场景

| 场景                   | 方式                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------- |
| 服务器 RAS（更换故障 DIMM）   | 硬件与固件支持 + `offline`                                                                                      |
| 虚拟机在线扩容              | libvirt `virsh setmem`/`attach-device memory`；virtio-mem 按块热插拔客户机内存                                      |
| 容器/节点弹性              | 云平台调整                                                                                                    |
| **CXL 内存**接入         | 新内存作为 CPU-less NUMA 节点上线，见 [CXL 内存](0739_Linux_Kernel_CXL.md)                                            |
| **持久内存（pmem）** 作 RAM | `daxctl reconfigure-device --mode=system-ram` → `online_movable`，见 [DAX 与持久内存](0749_Linux_Kernel_DAX.md) |

``` bash
# KVM 示例：热添加 2GB 内存
virsh attach-device vm1 mem.xml --live
# 客户机内（若未自动上线）：
for m in /sys/devices/system/memory/memory*/state; do grep -q offline $m && echo online_movable | sudo tee $m; done
```

自动上线的 udev 规则：`SUBSYSTEM=="memory", ACTION=="add",
ATTR{state}=="offline", ATTR{state}="online"`。

## 内核配置与参数

| 项目                                          | 说明                |
| ------------------------------------------- | ----------------- |
| `CONFIG_MEMORY_HOTPLUG`、`MEMORY_HOTREMOVE`  | 启用                |
| `memhp_default_state=online_movable`        | 启动参数：默认上线策略       |
| `movable_node`、`kernelcore=`、`movablecore=` | 启动时就划出 Movable 区域 |
| `CONFIG_MHP_DEFAULT_ONLINE_TYPE_*`          | 默认上线类型            |

## 注意

  - `ZONE_MOVABLE` 过大会导致**内核可用的不可移动内存不足**（页表、slab 只能放 Normal），典型比例不超过约
    3:1（movable:normal）。
  - 下线可能耗时（迁移大量页）；失败时 `dmesg` 提示 `unmovable page`，用 `page_owner` 查谁占用，见
    [内存碎片分析](0651_Linux_Perf_Fragmentation.md)。
  - 与 NUMA 配合：节点 CPU/内存都可以热插拔，见 [numactl 与 NUMA
    调优](0650_Linux_Perf_numactl.md)。
  - 机制与 [CMA 连续内存](0735_Linux_Kernel_CMA.md) 类似：依赖**页面迁移**。

## Reference

  - [内核文档
    memory-hotplug](https://docs.kernel.org/admin-guide/mm/memory-hotplug.html)
