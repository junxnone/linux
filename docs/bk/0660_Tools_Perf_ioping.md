-----

| Title     | Tools Perf ioping                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:28:20Z`                               |
| Updated @ | `2026-12-06T03:28:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/660) |

-----

# ioping

`ioping` 像 `ping` 一样测量**磁盘 I/O 延迟**：对目标设备/目录反复发 IO
请求并显示每次耗时。能快速回答"磁盘此刻的延迟是多少"，补足
`iostat`（平均值）看不到的**单次延迟抖动**。

## 使用

``` bash
sudo apt install ioping
ioping .                              # 测试当前目录所在文件系统（4KB 随机读，带缓存）
ioping -c 10 /data                    # 10 次
ioping -D -c 10 /dev/sda              # -D 直接 IO，绕过缓存（真实设备延迟）
ioping -C -c 10 /data                 # -C 允许缓存（测内存）
ioping -R /dev/nvme0n1                # 磁盘寻道/IOPS 速率测试（Random，运行 3 秒）
ioping -RL /dev/sda                   # -L 顺序，测吞吐
ioping -W -c 5 /data                  # -W 写 IO（会写测试文件，目标目录）
ioping -S 1G -s 4k -i 1 -c 100 /dev/sdb    # 在 1GB 范围、4KB、间隔 1 秒
```

输出：

``` text
4 KiB <<< /data (xfs /dev/sda1): request=1 time=420.1 us
...
--- /data ioping statistics ---
10 requests completed in 4.20 ms, 40 KiB read, 2.38 k iops, 9.30 MiB/s
generated 11 requests in 10.0 s, 44 KiB, 1 iops, 4.40 KiB/s
min/avg/max/mdev = 380 us / 420 us / 612 us / 63 us
```

| 选项            | 含义              |
| ------------- | --------------- |
| `-D`          | O\_DIRECT，绕过页缓存 |
| `-s SIZE`     | 请求大小（默认 4k）     |
| `-i INTERVAL` | 间隔（默认 1 秒）      |
| `-c N`        | 请求次数            |
| `-R` / `-L`   | 速率（随机）/ 顺序模式    |
| `-W`          | 写请求（注意数据安全）     |
| `-S SIZE`     | 工作区大小           |

## 应用场景

| 场景                  | 方法                                                  |
| ------------------- | --------------------------------------------------- |
| 应用卡顿时判断是不是磁盘        | `ioping -D -c 20 /data`，延迟 \> 10ms（SSD）/ \> 50ms 异常 |
| 对比云盘类型/规格           | 在相同条件下比较 avg 与 max                                  |
| 观察 RAID 重建、备份对延迟的影响 | 持续 ioping 并同时运行负载                                   |
| 网络存储（NFS/iSCSI）延迟   | `ioping -D /mnt/nfs`                                |
| 找出抖动                | 关注 `max` 与 `mdev`                                   |

## 与其他工具对比

``` mermaid
flowchart LR
    A["磁盘变慢"] --> B["ioping 单次 IO 延迟与抖动"]
    A --> C["iostat 平均 await 队列长度"]
    A --> D["biolatency 延迟直方图 eBPF"]
    A --> E["fio 压测 最大性能"]
```

图中：ioping 轻量、**对被测系统扰动小**，适合持续观察；需要延迟分布用 eBPF 的 `biolatency`，需要压测极限用
[fio](https://junxnone.github.io/xwiki/#/0448_Hardware_Perf_Suites)。

## 注意

  - 不带 `-D` 的读很可能命中缓存，得到几十微秒的"假延迟"。
  - 对云盘还需要考虑**突发额度**（burst credits）耗尽后的限速。
  - 判断阈值应参考 [基线与对比](0303_Linux_Perf_Baseline.md)，监控见 [iostat
    详解](0323_Tools_OS_iostat_Detail.md)。

## Reference

  - [ioping](https://github.com/koct9i/ioping)
