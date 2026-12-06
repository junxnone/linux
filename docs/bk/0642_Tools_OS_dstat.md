-----

| Title     | Tools OS dstat                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:23:36Z`                               |
| Updated @ | `2026-12-06T03:23:36Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/642) |

-----

# dstat

`dstat` 把 `vmstat`、`iostat`、`ifstat`、`sar`
的输出合并成**一张按秒滚动的彩色表**，便于看多种资源的相关性（例如
CPU 高时磁盘是否也繁忙）。原 dstat 已停止维护，现代发行版由 **dool**（`dstat` 的继任者，Python）或 PCP 的
`pcp-dstat` 提供。

## 使用

``` bash
sudo apt install dstat            # 在新系统里实际提供 pcp-dstat 或 dool
dstat                             # 默认：cpu 磁盘 网络 分页 系统
dstat -cdngy 2                    # 每 2 秒：cpu、disk、net、page、system
dstat -tcmndl --output out.csv 1  # 加时间戳，并保存 CSV
dstat --top-cpu --top-io --top-mem 2    # 显示占用最高的进程
dstat -D sda,sdb -N eth0 5        # 指定磁盘与网卡
dstat --list                      # 所有可用插件
```

## 常用选项

| 选项                                 | 含义                       |
| ---------------------------------- | ------------------------ |
| `-c`                               | CPU（usr sys idl wai stl） |
| `-m`                               | 内存（used buff cach free）  |
| `-d`                               | 磁盘读写                     |
| `-n`                               | 网络收发                     |
| `-g`                               | 分页                       |
| `-y`                               | 系统（中断、上下文切换）             |
| `-l`                               | 负载                       |
| `-p`                               | 进程队列（run blk new）        |
| `-t`                               | 时间                       |
| `--top-cpu` `--top-io` `--top-mem` | 最耗资源的进程                  |

## 输出解读示例

``` text
--total-cpu-usage-- -dsk/total- -net/total- ---paging-- ---system--
usr sys idl wai stl| read  writ| recv  send|  in   out | int   csw
 12   5  80   3   0 |1200k  50M|  12k  30k |   0     0 |3500  9000
```

  - `wai` 高、`writ` 高：磁盘瓶颈，见 [iostat 详解](0323_Tools_OS_iostat_Detail.md)。
  - `csw`（上下文切换）与 `int`（中断）突增：见
    [上下文切换](0312_Linux_Perf_ContextSwitch.md)。
  - `in/out` 分页非零：内存紧张在换页，见 [free 与 available](0316_Tools_OS_free.md)。

## 在排错中的位置

``` mermaid
flowchart LR
    A["症状 变慢"] --> B["dstat 一屏看全部资源"]
    B --> C{"哪列异常"}
    C -->|cpu| D["mpstat pidstat top"]
    C -->|disk| E["iostat iotop"]
    C -->|net| F["ss sar tcpdump"]
    C -->|paging| G["vmstat slabtop smem"]
```

图中：dstat 用于**快速初筛**，找到异常维度后再用专项工具深入。

## 替代

| 工具               | 说明                                                                  |
| ---------------- | ------------------------------------------------------------------- |
| `dool`           | dstat 的活跃 fork（`pip install dool`），插件兼容                             |
| `vmstat 1`       | 极简，见 [vmstat](0307_Tools_OS_vmstat.md)                              |
| `sar`            | 历史数据，见 [sar](0048_Tools_Networks_sar.md)                            |
| `glances`、`nmon` | 见 [glances](0640_Tools_OS_glances.md)、[nmon](0641_Tools_OS_nmon.md) |

## Reference

  - [dool](https://github.com/scottchiefbaker/dool)
