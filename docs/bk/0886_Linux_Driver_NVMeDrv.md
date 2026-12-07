-----

| Title     | Linux Driver NVMeDrv                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:44:50Z`                               |
| Updated @ | `2026-12-07T03:46:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/886) |

-----

# NVMe 驱动

**NVMe（Non-Volatile Memory Express）** 是为 Flash 设计的存储协议：**PCIe
直连、多队列（每核一对 SQ/CQ）、命令精简**。Linux **NVMe
驱动**（`drivers/nvme/host/`）不经过 SCSI，直接对接
[blk-mq](0746_Linux_Kernel_BlkMq.md)。调优见 [NVMe
调优](0656_Linux_Perf_NVMe.md)，内核概览见
[NVMe](0396_Linux_Kernel_NVMe.md)。

## 架构

``` mermaid
flowchart TD
    A["文件系统 块层 blk-mq request"] --> B["nvme-core 通用 命名空间 admin 队列 多路径 钩子 ioctl"]
    B --> C["传输驱动 nvme PCIe  nvme-tcp  nvme-rdma  nvme-fc  nvme-loop"]
    C --> D["PCIe NVMe SSD 或 远端 NVMe-oF 目标"]
    E["nvme-cli 用户态 admin passthru ioctl /dev/nvme0"] --> B
```

图中：`nvme-core` 提供通用逻辑，**传输层可替换**（PCIe 本地、TCP/RDMA/FC 的 **NVMe over
Fabrics**）；用户态工具通过 `/dev/nvmeX` 字符设备发送 **admin 命令**。

## 设备节点

``` bash
ls -l /dev/nvme*                                   # nvme0（控制器字符设备） nvme0n1（命名空间块设备） nvme0n1p1（分区）  nvme0c0n1（私有路径，多路径时）
sudo nvme list ; sudo nvme list-subsys ; lsblk -d -o NAME,MODEL,SERIAL,SIZE,TRAN
cat /sys/class/nvme/nvme0/{model,serial,firmware_rev,state,transport,address,queue_count,sqsize} ; cat /sys/block/nvme0n1/queue/{scheduler,nr_requests}
```

| 概念                | 说明                                                                     |
| ----------------- | ---------------------------------------------------------------------- |
| **控制器（nvme0）**    | 一个 PCIe 函数/一个 Fabrics 连接                                               |
| **命名空间（nvme0n1）** | 控制器上的逻辑存储单元（类似 LUN），一个控制器可有多个                                          |
| **admin 队列**      | 管理命令（创建 I/O 队列、Identify、固件、格式化…），一个                                    |
| **I/O 队列**        | 多对 SQ/CQ，常**每 CPU 一对**，无锁，见 [blk-mq 多队列块层](0746_Linux_Kernel_BlkMq.md) |
| SQ / CQ           | 提交队列 / 完成队列（共享内存环）+ **doorbell** 寄存器通知设备                               |

## 命令路径

``` mermaid
flowchart LR
    A["驱动 queue_rq 构造 64 字节 SQE 写 PRP 或 SGL 数据指针"] --> B["写 SQ tail doorbell MMIO"]
    B --> C["SSD 取命令 执行 DMA 数据"]
    C --> D["SSD 写 CQE 到 CQ 触发 MSI-X 中断"]
    D --> E["驱动 中断处理 nvme_irq 处理 CQE blk_mq_complete_request"]
```

图中：与 AHCI 不同，NVMe 每个 CPU 有**独立队列与独立中断向量**，提交与完成都**无需全局锁**；`PRP/SGL` 描述
DMA 缓冲，见 [DMA](0442_Driver_Hardware_DMA.md)。

## nvme-cli 常用

``` bash
sudo nvme id-ctrl /dev/nvme0 -H | head -40 ; sudo nvme id-ns /dev/nvme0n1 -H | head -30       # 控制器/命名空间能力（LBA 格式、特性）
sudo nvme smart-log /dev/nvme0                      # 温度 percentage_used media_errors available_spare critical_warning
sudo nvme error-log /dev/nvme0 | head ; sudo nvme fw-log /dev/nvme0
sudo nvme format /dev/nvme0n1 -l 1 -s 1             # 低级格式化（-s 1 用户数据擦除）会清数据！
sudo nvme sanitize /dev/nvme0 -a 2 ; sudo nvme fw-download /dev/nvme0 -f fw.bin ; sudo nvme fw-commit /dev/nvme0 -s 2 -a 3
sudo nvme get-feature /dev/nvme0 -f 0x06 -H         # 易失写缓存；-f 0x0c APST（自主电源状态转换）
sudo nvme create-ns / attach-ns / delete-ns         # 命名空间管理（企业盘）
sudo nvme discover -t tcp -a 10.0.0.5 -s 4420 ; sudo nvme connect -t tcp -n nqn.2024-01.io:subsys -a 10.0.0.5 -s 4420     # NVMe-oF
```

## 驱动关注点

| 主题                          | 说明                                                                                                                           |
| --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **队列数与中断**                  | `nvme.io_queues`/模块参数；每队列一个 MSI-X；亲和性由内核 **managed IRQ** 自动分配，见 [IRQ 亲和性](0728_Linux_Kernel_IRQAffinity.md)                  |
| **轮询队列**                    | `nvme.poll_queues=N` + `io_poll`（高 IOPS 低延迟），见 [NVMe 调优](0656_Linux_Perf_NVMe.md)、[io\_uring 性能](0661_Linux_Perf_iouring.md) |
| **APST（自主电源状态转换）**          | SSD 自己进入省电态；`nvme_core.default_ps_max_latency_us=0` 关闭以避免部分盘延迟/掉盘                                                            |
| **原生多路径**                   | `nvme_core.multipath=Y`：同一 NVMe 子系统多个控制器路径自动聚合，`nvme list-subsys`                                                            |
| **复位与恢复**                   | 命令超时 `nvme_timeout` → 复位控制器；`controller is down; will reset: CSTS=0xffffffff`（PCIe 掉线/供电）                                    |
| **HMB（Host Memory Buffer）** | 无 DRAM SSD 借用主机内存做映射缓存                                                                                                       |
| **端点/分区命名空间（ZNS）**          | Zoned Namespace，`blk-zoned`                                                                                                  |
| **加密/保护**                   | `opal`（自加密盘，`sed-opal`）、T10 DIF/PI 端到端保护                                                                                     |
| **热插拔与 PCIe**               | 见 [PCIe](https://junxnone.github.io/xwiki/#/0342_Hardware_PCIe)、[Thunderbolt 与 USB4](0836_Linux_Driver_Thunderbolt.md)       |
| 固件加载                        | 部分设备                                                                                                                         |

## 排错

| 日志/现象                                                                          | 原因                                                                                                                  |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| `nvme nvme0: I/O 123 QID 4 timeout, aborting`                                  | 命令超时：SSD 固件/过热/PCIe 链路，查 `smart-log` 与 `lspci -vv` 的链路状态                                                            |
| `nvme nvme0: controller is down; will reset: CSTS=0xffffffff, PCI_STATUS=0x10` | 设备从总线消失：供电、APST/ASPM 兼容问题（试 `pcie_aspm=off`、`nvme_core.default_ps_max_latency_us=0`）                                |
| `nvme0n1: p1 p2 ...` 分区消失                                                      | 重置导致重新扫描；检查 GPT                                                                                                     |
| 热插拔后无节点                                                                        | PCIe 热插拔配置；`echo 1 > /sys/bus/pci/rescan`                                                                           |
| 速度低                                                                            | 链路降级（x1/Gen2），散热降频（`smart-log` temperature、`Warning Temperature Time`），见 [thermal 框架](0797_Linux_Kernel_thermal.md) |
| 容量/寿命                                                                          | `percentage_used`、`data_units_written`、`media_errors`                                                               |
| 内核日志 NVMe 超时重试                                                                 | 升级内核/固件；对问题盘设置 quirks（`NVME_QUIRK_*`）                                                                               |

``` bash
lspci -vv -s <BDF> | grep -E 'LnkCap|LnkSta' ; dmesg | grep -iE 'nvme|pcieport.*AER' ; sudo cat /sys/kernel/debug/nvme*/*
sudo bpftrace -e 'tracepoint:nvme:nvme_setup_cmd { @[args->opcode] = count(); }'
```

块层通用见 [块设备驱动](0884_Linux_Driver_BlockDev.md)；服务器上的 NVMe-oF 与 RDMA 见
[RDMA 与 InfiniBand](0932_Linux_AI_RDMA.md)。

## Reference

  - [NVMe 规范](https://nvmexpress.org/specifications/)
  - [nvme-cli](https://github.com/linux-nvme/nvme-cli)
