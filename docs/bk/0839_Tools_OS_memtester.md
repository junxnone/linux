-----

| Title     | Tools OS memtester                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:29:30Z`                               |
| Updated @ | `2026-12-06T04:29:30Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/839) |

-----

# memtester

**memtester** 在**用户态**对已运行系统里的内存做**压力测试**：分配并 `mlock`
指定大小，用多种模式反复读写校验，发现**位翻转、坏内存条**。**memtest86+**
则是**启动后独立运行**的内存测试，能测更多（含内核占用的内存），更权威。

## 使用

``` bash
sudo apt install memtester
sudo memtester 4G 3                           # 测 4GB，循环 3 次（0 为无限）
sudo memtester 90% 1                          # 新版支持百分比
sudo memtester -p 0x100000000 1G 1            # 指定物理地址（需 /dev/mem 权限，受 lockdown 限制）
echo $?                                       # 非 0 表示发现错误
```

输出（节选）：

``` text
Loop 1/3:
  Stuck Address       : ok
  Random Value        : ok
  Compare XOR         : ok
  Compare SUB / MUL / DIV / OR / AND : ok
  Sequential Increment: ok
  Solid Bits          : ok
  Block Sequential    : ok
  Checkerboard        : ok
  Bit Spread / Bit Flip : ok
  Walking Ones / Zeroes : ok
  8-bit Writes / 16-bit Writes : ok
```

任何 `FAILURE: 0x... != 0x... at offset ...` 就是**内存错误证据**。

## 测试模式意义

| 模式                      | 发现的问题       |
| ----------------------- | ----------- |
| Stuck Address           | 地址线粘连/短路    |
| Random Value / Compare  | 数据线错误、随机位翻转 |
| Walking Ones/Zeroes     | 单位粘连        |
| Checkerboard / Bit Flip | 相邻单元串扰      |
| Block Sequential        | 块间干扰        |

## 限制

``` mermaid
flowchart TD
    A["memtester 用户态进程 只能测 自己分配的内存"] --> B["无法测 内核占用 其他进程内存 页缓存"]
    A --> C["虚拟地址到物理页由 OS 决定 难以覆盖全部物理内存"]
    D["memtest86+ 从 引导 独立运行 测几乎全部物理内存 更全面"]
```

图中：memtester 只能测它**能申请到**的物理页，且不控制具体物理位置；怀疑硬件时应**关机后用 memtest86+** 对全部
DIMM 完整跑数轮（≥4 轮或过夜）。

| 项目   | memtester | memtest86+ | `stress-ng --vm` |
| ---- | --------- | ---------- | ---------------- |
| 运行环境 | 系统内       | **引导前独立**  | 系统内              |
| 覆盖   | 部分内存      | **几乎全部**   | 部分               |
| 目的   | 在线发现明显坏内存 | 诊断硬件       | 压力/稳定性           |
| ECC  | 看不到纠错     | 部分支持       | 看不到              |

## 配合 ECC 与内核

``` bash
sudo apt install edac-utils ; edac-util -v ; ras-mc-ctl --summary ; ras-mc-ctl --errors      # ECC 错误计数（EDAC 子系统）
sudo mcelog --client ; dmesg | grep -iE 'edac|mce|hardware error'
cat /sys/devices/system/edac/mc/mc0/{ce_count,ue_count}                                     # 可纠正/不可纠正错误
```

**ECC 内存**会静默纠正单比特错误（`ce_count` 增长是**预警**），`ue_count`（不可纠正）会引发
panic/MCE。也可开启内核 `memtest=` 参数在启动阶段做简单测试（`memtest=4`）。

## 排障流程

1.  随机崩溃、数据损坏、编译偶发错误 → 怀疑内存。
2.  `memtester` 测试，同时看 `dmesg`/EDAC。
3.  关机，拔插/更换内存条，**单根单槽**交叉测试定位坏条/坏槽。
4.  memtest86+ 多轮确认；检查频率/电压（XMP 过超频常导致错误，恢复默认）。
5.  参见 [OOM
    分析](0320_Linux_Perf_OOM.md)（内存问题的另一类）、[内存碎片分析](0651_Linux_Perf_Fragmentation.md)。

## Reference

  - [memtester](https://pyropus.ca/software/memtester/)
  - [MemTest86+](https://www.memtest.org/)
