-----

| Title     | Tools File dd                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:04Z`                               |
| Updated @ | `2026-12-07T03:37:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/520) |

-----

# dd

`dd`（data
duplicator）按**块**拷贝和转换数据，直接读写设备，用于制作启动盘、克隆磁盘、备份分区、生成测试文件、简易磁盘速度测试。它不做确认，**写错目标设备会立即毁坏数据**，使用前必须用
`lsblk` 确认。

## 语法与参数

``` bash
dd if=INPUT of=OUTPUT bs=BLOCK count=N [options]
```

| 参数                              | 含义                                               |
| ------------------------------- | ------------------------------------------------ |
| `if=` / `of=`                   | 输入 / 输出（默认 stdin / stdout）                       |
| `bs=`                           | 块大小，如 `4M`                                       |
| `count=`                        | 拷贝的块数                                            |
| `skip=` / `seek=`               | 跳过输入 / 输出开头的块                                    |
| `status=progress`               | 显示进度                                             |
| `conv=`                         | `fsync`（结束前刷盘）、`notrunc`、`sparse`、`noerror,sync` |
| `oflag=direct` / `iflag=direct` | 绕过页缓存                                            |

## 常见用法

``` bash
# 制作启动盘（确认 /dev/sdX 是 U 盘！）
sudo dd if=ubuntu.iso of=/dev/sdX bs=4M status=progress conv=fsync
# 备份 MBR
sudo dd if=/dev/sda of=mbr.bak bs=512 count=1
# 克隆整盘
sudo dd if=/dev/sda of=/dev/sdb bs=64K conv=noerror,sync status=progress
# 备份为压缩镜像
sudo dd if=/dev/sda bs=4M | gzip > sda.img.gz
# 生成 1GB 空文件（真实写入）
dd if=/dev/zero of=big.bin bs=1M count=1024
# 生成随机文件
dd if=/dev/urandom of=rand.bin bs=1M count=10
# 清零磁盘头部以清除签名
sudo dd if=/dev/zero of=/dev/sdX bs=1M count=10
```

## 速度测试

``` bash
dd if=/dev/zero of=test bs=1G count=1 oflag=direct     # 写（绕过缓存）
dd if=test of=/dev/null bs=1M iflag=direct              # 读
```

不加 `direct`/`fsync` 测到的是内存缓存速度。更专业的测试用 fio，见 [磁盘与
I/O](0323_Tools_OS_iostat_Detail.md)。

## 工作流程

``` mermaid
flowchart LR
    A["if 输入 文件或设备"] --> B["读取一个 bs 的块"]
    B --> C["可选 conv 转换"]
    C --> D["写入 of"]
    D --> E{"达到 count 或 EOF"}
    E -->|否| B
    E -->|是| F["打印统计 records in out"]
```

图中：dd 是简单的读-转换-写循环，`bs` 越大系统调用越少；`records in/out` 的 `+` 号表示不完整块。

## 注意

  - 运行中向 dd 进程发送 `kill -USR1 <pid>` 可显示进度（旧版本无 `status=progress`）。
  - 启动盘优先考虑 `cp`、`balenaEtcher`，见
    [启动盘制作](0197_Linux_Install_BootUSB.md)。
  - 大盘克隆连空白区域都会拷贝；已知文件系统时用 `partclone`、`ddrescue`（坏盘）更合适。

## Reference

  - `man dd`
