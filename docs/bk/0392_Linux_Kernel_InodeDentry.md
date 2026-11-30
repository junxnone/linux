-----

| Title     | Linux Kernel InodeDentry                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:22:22Z`                               |
| Updated @ | `2026-11-30T02:22:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/392) |

-----

# inode 与 dentry

在 Unix/Linux 文件系统里，\*\*文件的"身份"**和**文件的"名字"\*\*是分开存储的：**inode**
保存文件的元数据和数据位置，\*\*目录项（dentry）\*\*保存"名字 →
inode"的对应关系。理解这个分离，就能明白硬链接、软链接、`rm` 与空间释放、"inode 耗尽"等现象。VFS
整体见 [VFS](0391_Linux_Kernel_VFS.md)，文件系统概览见 [File
System](0064_FileSystem.md)。

## inode：文件的"身份证"

**inode**（index node）记录一个文件除**名字**以外的全部信息：

| 内容                | 说明                                                                       |
| ----------------- | ------------------------------------------------------------------------ |
| 类型与权限（`mode`）     | 普通文件、目录、符号链接、设备、管道、套接字；rwx 与 SUID 等，见 [权限](0184_Linux_Permission.md)     |
| 属主（`uid`/`gid`）   | 见 [用户组与 id](0205_Linux_Group.md)                                         |
| 大小                | 字节数（`i_size`）                                                            |
| 时间戳               | atime、mtime、ctime（以及 btime），见 [file stat touch](0224_Tools_File_Stat.md) |
| **硬链接数**（`nlink`） | 有多少个目录项指向这个 inode                                                        |
| **数据块位置**         | 文件内容存放在磁盘的哪些块（ext4 用 **extent**，ext2/3 用多级块指针）                           |
| 扩展属性/ACL/标志       | `chattr` 属性、xattr、[ACL](0287_Security_ACL.md)                            |

**inode 里没有文件名**，也没有路径。每个 inode 在其文件系统内有唯一的 **inode 号**：

``` bash
ls -i file                  # 显示 inode 号
stat file                   # Inode:  Links:  Size:  Blocks:  Access/Modify/Change
df -i                       # 各文件系统的 inode 总数 / 已用 / 可用，见 du df 文章
debugfs -R 'stat <131090>' /dev/sda2      # 查看 ext4 磁盘上 inode 的原始内容（需 root）
```

## 目录与 dentry

**目录**本身也是一种文件，它的内容就是一张"**名字 → inode 号**"的表。

``` mermaid
flowchart TD
    D["目录 /home/alice 的内容：a.txt → inode 1001，b.txt → inode 1002，link.txt → inode 1001"] --> I1["inode 1001：nlink=2 size 数据块位置"]
    D --> I2["inode 1002"]
    I1 --> B1["数据块"]
```

图中：

  - 目录里每条记录是一个**目录项**，把一个**名字**映射到一个 **inode 号**；`a.txt` 与 `link.txt`
    指向**同一个** inode 1001，这就是**硬链接**，inode 的 `nlink` 记为 2。
  - 因此"重命名/移动文件"在同一文件系统内只是**修改目录项**，不碰数据（所以 `mv` 同分区瞬间完成）。
  - 内存中，内核为路径查找缓存 **`struct dentry`**：名字、父 dentry、对应 inode 的指针；这些缓存在
    \*\*dcache（目录项缓存）\*\*中，避免每次都读磁盘目录，见 [VFS](0391_Linux_Kernel_VFS.md)。

## 硬链接与符号链接

| 对比     | 硬链接                       | 符号（软）链接                            |
| ------ | ------------------------- | ---------------------------------- |
| 本质     | 另一个目录项指向**同一个 inode**     | **一个新文件**（独立 inode），内容是目标**路径字符串** |
| 创建     | `ln target link`          | `ln -s target link`                |
| inode  | 与原文件**相同**                | **不同**                             |
| 跨文件系统  | **不可**（inode 号只在本文件系统内有效） | 可以                                 |
| 链接目录   | 一般不允许（防环）                 | 可以                                 |
| 原文件被删除 | 其他硬链接仍有效，数据保留             | 链接**悬空**（dangling）                 |
| 权限/大小  | 与原文件同（同一个 inode）          | 链接自身 `lrwxrwxrwx`，大小=路径长度          |

``` bash
ln a.txt hard.txt && ln -s a.txt soft.txt
ls -li a.txt hard.txt soft.txt        # a 与 hard 的 inode 号相同；soft 不同且 l 开头
stat -c '%i %h %n' a.txt hard.txt     # inode号 硬链接数 名字
readlink -f soft.txt                  # 解析到真实路径
find / -xdev -samefile a.txt          # 查找同一 inode 的所有名字，见 find 文章
```

详见 [ln](0033_Tools_File_ln.md)。

## 删除文件的真相

`rm` 实际调用 `unlink()`：**删除一个目录项，把 inode 的 `nlink` 减
1**。文件数据**只有在同时满足两个条件时才真正释放**：

1.  `nlink` 降到 **0**（没有任何名字指向它）；
2.  **没有进程还打开着它**（内核中该 inode 的引用计数为 0）。

<!-- end list -->

``` mermaid
flowchart TD
    A["rm file → unlink 删除目录项 nlink 减 1"] --> B{"nlink 等于 0 且 无进程打开?"}
    B -->|"是"| C["释放 inode 与数据块 空间归还"]
    B -->|"否 nlink 大于 0"| D["仍有其他硬链接 数据保留"]
    B -->|"否 仍被进程打开"| E["数据保留 直到最后一个 fd 关闭 空间才释放"]
```

图中：

  - 这解释了常见现象：**删除了大日志文件，磁盘空间却没释放**——日志进程还开着它，必须重启进程或清空文件（`: >
    /proc/PID/fd/N`），见 [lsof](0252_Tools_Process_lsof.md)（`lsof +L1`
    找已删除但仍打开的文件）、[du df](0226_Tools_File_DiskUsage.md)。
  - 也解释了 **"打开后立即删除"的临时文件技巧**（`mkstemp` 后 `unlink`）：程序结束或崩溃时空间自动回收，无遗留。
  - 目录的 `nlink`：新建目录为 2（自身名字 + `.`），每个子目录再加 1（子目录的 `..`），所以 `ls -ld`
    的链接数 = 子目录数 + 2。

## inode 耗尽

文件系统的 inode 总数在**格式化时**确定（ext4 默认约每 16 KiB 空间一个 inode，可用 `mkfs.ext4
-i`/`-N` 调整；XFS、Btrfs 动态分配几乎不会耗尽）。当海量**小文件**把 inode
用光，即使还有空闲**块**，也无法创建新文件，报 `No space
left on device`：

``` bash
df -h /var ; df -i /var                         # 空间还有但 IUse% 100% 即 inode 耗尽
sudo find /var -xdev -type f | wc -l            # 统计文件数，见 uniq 与 wc
sudo find /var/spool -xdev -type f -printf '%h\n' | sort | uniq -c | sort -rn | head       # 哪个目录文件最多，见 find 文章
```

处理：清理小文件（邮件队列、session、缓存、日志碎片）；根治需重新格式化并增加 inode，或选用动态 inode 的文件系统，见
[ext4 xfs btrfs](0261_FileSystem_Types.md)。

## dentry 缓存与内存

内核把最近使用的 dentry 和 inode 缓存在内存（`dentry` 与 `<fs>_inode_cache` 两个 slab
缓存），加速路径解析：

``` bash
cat /proc/sys/fs/dentry-state       # nr_dentry nr_unused age_limit want_pages nr_negative
sudo slabtop -o | grep -E 'dentry|inode_cache'      # 见 slabtop 与 smem 文章
cat /proc/sys/vm/vfs_cache_pressure                 # 默认 100：回收 dentry/inode 缓存的倾向；调大更积极回收
echo 2 | sudo tee /proc/sys/vm/drop_caches          # 释放 dentry 和 inode 缓存（仅测试用，见 文件系统缓存与 drop_caches）
```

  - 遍历大量文件（`find /`、备份、`updatedb`、`du`）会塞满 dcache/inode
    缓存，占用大量内存；这些属**可回收**（`SReclaimable`），内存紧张时由
    shrinker 释放，见 [内存回收与 kswapd](0385_Linux_Kernel_Memory_Reclaim.md)。
  - **负 dentry**：缓存"此名字不存在"的结果（反复查找不存在的文件，如 `PATH` 搜索、`ld.so`
    查库），可加速后续失败查找，但异常增长（`nr_negative` 很大）可能占用较多内存。

## ext4 磁盘上的 inode

在 ext4 磁盘上，inode 表是预先划分的区域（每个块组一份）：

| 项        | 说明                                                                                      |
| -------- | --------------------------------------------------------------------------------------- |
| inode 大小 | 默认 256 字节（含扩展字段与时间戳纳秒精度、btime）                                                          |
| 小文件内联    | 开启 `inline_data` 时极小文件的内容直接存在 inode 里                                                   |
| 数据映射     | 用 **extent 树**（起始块+长度）描述文件数据，而不是逐块指针，大文件更高效、碎片更少，见 [ext4 实现](0394_Linux_Kernel_ext4.md) |
| 目录       | 小目录线性存储，大目录用 **HTree**（哈希树）加速查找                                                         |

## 常见问题

1.  **`ls -l` 的链接数是什么**：inode 的 `nlink`（文件=硬链接数；目录=子目录数+2）。
2.  **两个文件 inode 号相同但在不同分区**：inode 号只在**同一文件系统内**唯一，跨分区相同号码无关。
3.  **移动大文件到另一分区很慢**：跨文件系统不能只改目录项，要复制数据，见 [cp mv rm
    mkdir](0222_Tools_File_CopyMove.md)。
4.  **符号链接循环**：内核限制解析深度（`ELOOP`）。
5.  **`No space left on device` 但 `df -h` 还有空间**：查 `df -i`。
6.  **想按 inode 号删除怪文件名**：`find . -inum 1234 -delete` 或 `-exec rm`，见
    [find](0043_Tools_File_find.md)。

## 相关文章

  - [VFS](0391_Linux_Kernel_VFS.md)
  - [ln](0033_Tools_File_ln.md)
  - [file stat touch](0224_Tools_File_Stat.md)
  - [ext4 实现](0394_Linux_Kernel_ext4.md)
