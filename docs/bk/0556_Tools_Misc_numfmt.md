-----

| Title     | Tools Misc numfmt                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:05:27Z`                               |
| Updated @ | `2026-12-06T03:05:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/556) |

-----

# numfmt

`numfmt`（GNU
coreutils）在**人类可读数字**（1K、2.5M、3G）与**纯数字**之间转换，并能对管道中某一列批量处理。用来格式化字节数、解析
`df`、`du` 输出以排序或计算。

## 基本转换

``` bash
numfmt --to=iec 1048576            # 1.0M （1024 进制）
numfmt --to=si 1000000             # 1.0M （1000 进制）
numfmt --to=iec-i 1048576          # 1.0Mi
numfmt --from=iec 2K               # 2048
numfmt --from=si 1.5G              # 1500000000
numfmt --to=iec --format='%.2f' 123456789     # 117.74M
echo 12345678 | numfmt --to=iec --padding=8
numfmt --grouping 1234567          # 1,234,567（取决于 locale）
```

| 选项                          | 含义                                              |
| --------------------------- | ----------------------------------------------- |
| `--to=UNIT` / `--from=UNIT` | 目标 / 来源单位体系：`si`（1000）、`iec`（1024）、`iec-i`（带 i） |
| `--field=N`                 | 处理第 N 列（`-` 表示全部，支持范围）                          |
| `--header=N`                | 保留前 N 行表头                                       |
| `--padding=N`               | 填充宽度，负数左对齐                                      |
| `--round=`                  | 舍入方式 `up` `down` `nearest`                      |
| `--suffix=S`                | 数字后的后缀，如 `B`                                    |
| `--invalid=`                | 遇到无法解析时的处理                                      |

## 与管道配合

``` bash
# 把 ls 的字节数转换为易读
ls -l | numfmt --header=1 --field=5 --to=iec | head
# 把 du 的 KB 转换后排序（先排序再格式化）
du -sk * | sort -rn | head | numfmt --field=1 --from-unit=1024 --to=iec
# df 以字节为单位输出再格式化
df --output=source,size,used -B1 | numfmt --header --field=2-3 --to=iec
```

核心技巧：**先用纯数字排序/计算，最后用 numfmt 转为易读格式**，因为 `1.5G` 这类字符串无法正确排序。对应工具 `sort
-h` 能排序人类可读数字，见 [sort](0031_Tools_Text_sort.md)。

## 反向：解析为字节

``` bash
echo "10G 512M 2T" | tr ' ' '\n' | numfmt --from=iec
total=$(du -sh /var/log/* | awk '{print $1}' | numfmt --from=iec | paste -sd+ | bc)
```

## 单位对照

``` mermaid
flowchart LR
    A["1024 进制 IEC KiB MiB GiB"] -->|iec 或 iec-i| C["numfmt"]
    B["1000 进制 SI kB MB GB"] -->|si| C
    C --> D["统一数字 便于计算排序"]
```

图中：硬盘厂商用 1000 进制（SI），操作系统内存常用 1024 进制（IEC）；转换时要明确用哪套，否则会有约 7% 的误差（TB 级）。

## 相关

  - `du -h` / `ls -lh` / `df -h` 已自带可读输出，见 [du
    df](0226_Tools_File_DiskUsage.md)。
  - 计算用 [bc](0030_Tools_bc.md)。

## Reference

  - `man numfmt`
