-----

| Title     | Tools File DiskUsage                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:12Z`                               |
| Updated @ | `2026-11-29T16:18:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/226) |

-----

# du df

磁盘空间问题是最常见的运维问题之一。`df` 回答"每个磁盘/分区还剩多少"，`du`
回答"这个目录占了多少"。两者配合就能快速定位谁占满了磁盘。

## df：文件系统用量

``` bash
df -h                       # 人类可读（GiB/MiB）
df -hT                      # 同时显示文件系统类型
df -h /var                  # 指定路径所在的文件系统
df -i                       # 查看 inode 使用情况
df -h -x tmpfs -x devtmpfs  # 排除虚拟文件系统
```

示例：

``` text
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        98G   62G   31G  67% /
/dev/sda1       511M  6.1M  505M   2% /boot/efi
tmpfs           3.1G  1.2M  3.1G   1% /run
```

字段说明：

| 字段           | 含义                                                   |
| ------------ | ---------------------------------------------------- |
| Filesystem   | 设备或文件系统                                              |
| Size         | 总容量                                                  |
| Used / Avail | 已用 / 可用（注意 Size ≠ Used + Avail，ext4 默认保留约 5% 给 root） |
| Use%         | 使用率                                                  |
| Mounted on   | 挂载点，见 [mount 与 fstab](0260_Tools_OS_mount.md)        |

## du：目录/文件占用

``` bash
du -sh dir                  # 目录总大小（summary）
du -h --max-depth=1 /var    # 只展开一层，每个子目录的大小
du -sh * | sort -h          # 当前目录下各项大小，按人类可读大小排序
du -ah dir | sort -rh | head -20   # 最大的 20 个文件或目录
du -sh --exclude='*.log' dir
du -x --max-depth=1 /       # -x 不跨文件系统，避免统计到其他挂载点
du --apparent-size -sh file # 表观大小（而非实际占用块）
```

选项含义：`-s` 汇总，`-h` 人类可读，`-a` 包含文件，`-x` 限制在同一文件系统，`-c` 末尾显示总计。排序用
[sort](0031_Tools_Text_sort.md) 的 `-h`（人类可读数字）。

## 排查"磁盘满了"的流程

``` mermaid
flowchart TD
    A[磁盘告警 No space left on device] --> B[df -h 找到使用率高的挂载点]
    B --> C[df -i 检查 inode 是否耗尽]
    C --> D[du -x --max-depth=1 逐层下钻]
    D --> E{du 总和远小于 df}
    E -->|是| F[lsof +L1 查找已删除但仍被占用的文件]
    E -->|否| G[清理日志、缓存、旧文件]
    F --> H[重启占用进程或清空文件]
    G --> I[复查 df -h]
    H --> I
```

图中：

  - 先用 `df` 定位"哪个分区满"，再用 `du` 逐层向下找"哪个目录大"。
  - 如果 `du` 看到的总量远小于 `df` 的已用量，常见原因是文件被 `rm` 后仍有进程打开（空间未释放），用 `lsof`
    查找，见 [lsof](0252_Tools_Process_lsof.md)。
  - 空间看起来足够却报 `No space left`：很可能是 inode 耗尽（大量小文件），`df -i` 可确认。

## 常见的"大户"

``` bash
sudo du -xh --max-depth=1 /var | sort -rh | head
sudo journalctl --disk-usage        # systemd 日志占用
sudo journalctl --vacuum-size=500M  # 限制日志大小
sudo apt clean                      # 清理 apt 缓存，见 APT 文章
docker system df                    # Docker 占用
sudo du -sh /var/log /var/cache /var/lib/docker /home/* 2>/dev/null
```

日志管理见 [journalctl](0257_Tools_OS_journalctl.md) 与
[logrotate](0276_Tools_OS_logrotate.md)。

## 交互式工具

  - [ncdu](0137_Tools_OS_Disk_ncdu.md)：基于 du 的交互界面，可浏览并删除，推荐用于排查。
  - `gdu`、`dua`：更快的同类工具。

## du 与 df 的差异

| 原因                  | 现象                    |
| ------------------- | --------------------- |
| 已删除但被进程占用的文件        | `df` 的已用空间比 `du` 大    |
| 保留块（root 预留）        | `Used + Avail < Size` |
| 其他挂载点覆盖了目录          | `du` 看不到被覆盖目录下的原始内容   |
| 稀疏文件、硬链接            | `du` 与 `ls -l` 大小不一致  |
| 文件系统元数据（日志、inode 表） | `df` 包含，`du` 不包含      |

## 常见问题

1.  **`du` 很慢**：目录文件极多，加 `-x`、限制深度，或改用 ncdu、`ncdu -o` 导出后分析。
2.  **权限不足**：加 `sudo`，并把错误重定向掉：`2>/dev/null`，见
    [重定向](0183_Tools_Shell_Redirect.md)。
3.  **`df` 在 NFS 无响应**：对应服务器不可达，`df -l` 只看本地文件系统。
4.  **SSD 释放不及时**：与 TRIM 无关，`df` 反映文件系统层视角。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [格式化与文件系统类型](0081_FileSystem_Format.md)
  - [LVM](0131_Linux_LVM.md)
  - [iostat](0045_Tools_OS_iostat.md)
