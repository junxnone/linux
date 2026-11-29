-----

| Title     | Tools File Stat                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:01Z`                               |
| Updated @ | `2026-11-29T16:18:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/224) |

-----

# file stat touch

三个用来了解和修改文件元数据的命令：`file` 判断文件真实类型，`stat` 显示详细属性，`touch` 创建空文件或修改时间戳。

## file：识别文件类型

Linux 不依赖扩展名判断文件类型，`file` 通过读取文件头部的"魔数"（magic number）识别：

``` bash
$ file /bin/ls a.png notes.txt script.sh
/bin/ls: ELF 64-bit LSB pie executable, x86-64, dynamically linked, ...
a.png: PNG image data, 800 x 600, 8-bit/color RGBA
notes.txt: UTF-8 Unicode text
script.sh: Bourne-Again shell script, ASCII text executable
```

``` bash
file -i notes.txt        # 输出 MIME 类型和字符集：text/plain; charset=utf-8
file -b a.png            # 简洁，不显示文件名
file -L link             # 跟随符号链接
file -s /dev/sda1        # 识别块设备上的文件系统
```

常用于：确认下载的文件是否真是压缩包、检查可执行文件的架构（x86-64 还是 aarch64）、判断文本编码与换行（`with CRLF
line terminators`）。

## stat：详细属性

``` bash
$ stat a.txt
  File: a.txt
  Size: 1024        Blocks: 8          IO Block: 4096   regular file
Device: 801h/2049d  Inode: 131090      Links: 1
Access: (0644/-rw-r--r--)  Uid: ( 1000/ alice)   Gid: ( 1000/ alice)
Access: 2026-11-30 10:00:00.000000000 +0800
Modify: 2026-11-29 09:00:00.000000000 +0800
Change: 2026-11-29 09:00:00.000000000 +0800
 Birth: 2026-11-28 08:00:00.000000000 +0800
```

字段含义：

| 字段                         | 含义                                                               |
| -------------------------- | ---------------------------------------------------------------- |
| Size / Blocks              | 字节数 / 占用的 512 字节块数（稀疏文件两者可能差很大）                                  |
| Inode                      | 文件的 inode 号，见 [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md) |
| Links                      | 硬链接数，见 [ln](0033_Tools_File_ln.md)                               |
| Access `(0644/-rw-r--r--)` | 权限的数字与符号表示，见 [权限](0184_Linux_Permission.md)                      |
| Uid / Gid                  | 属主与属组                                                            |
| Device                     | 所在设备号                                                            |

### 三个时间戳

| 时间    | 英文     | 何时更新                            |
| ----- | ------ | ------------------------------- |
| atime | Access | 读取文件内容（多数系统按 `relatime` 降低更新频率） |
| mtime | Modify | **文件内容**被修改                     |
| ctime | Change | **元数据**变化（权限、属主、链接数）或内容修改       |
| btime | Birth  | 文件创建时间（文件系统支持时）                 |

``` mermaid
flowchart TD
    A[编辑文件内容] --> M[mtime 更新]
    A --> C[ctime 更新]
    B[chmod / chown / 重命名] --> C
    D[读取文件] --> T[atime 可能更新]
```

图中：

  - 修改内容会同时更新 mtime 和 ctime；仅改权限或属主只更新 ctime。
  - ctime 不能直接设置，它记录的是"最后一次 inode 变化的时间"，因此可作为取证线索。
  - `ls -l` 默认显示 mtime；`ls -lu` 显示 atime，`ls -lc` 显示 ctime。

自定义输出格式：

``` bash
stat -c '%n %s bytes, mode %a, owner %U, mtime %y' a.txt
stat -c '%a %n' *                 # 以八进制权限列出
stat -f /                         # 查看文件系统信息（块大小、剩余 inode）
stat -L link                      # 跟随链接
```

## touch：创建文件与修改时间

``` bash
touch newfile                     # 不存在则创建空文件；存在则更新时间为当前
touch -c file                     # 不存在时不创建
touch -a file                     # 只改 atime
touch -m file                     # 只改 mtime
touch -d '2026-01-01 12:00' file  # 指定时间
touch -r ref.txt file             # 时间同 ref.txt
touch -t 202601011200.00 file     # [[CC]YY]MMDDhhmm[.ss]
touch a{1..3}.txt                 # 批量创建，花括号展开
```

典型用途：

  - 创建占位文件（如让 Git 追踪空目录的 `.gitkeep`）。
  - 配合 `make` 触发重新构建：更新源文件时间。
  - 用 `find -newer` 与参考时间文件配合筛选：

<!-- end list -->

``` bash
touch -d '2 days ago' /tmp/ref
find . -newer /tmp/ref -type f      # 两天内修改过的文件
```

见 [find](0043_Tools_File_find.md)。

## 其他相关命令

``` bash
xxd file | head                   # 十六进制查看文件头（魔数）
strings binary | head             # 提取可打印字符串
du -h file                        # 实际占用，见 du df 文章
ls -li                            # 显示 inode 号
```

## 常见问题

1.  **扩展名与真实类型不符**：用 `file` 检查，别只看后缀。
2.  **`stat` 看到 Size 与 `du` 不一致**：稀疏文件或文件系统块对齐，参见 [du
    df](0226_Tools_File_DiskUsage.md)。
3.  **时间戳"回到过去"**：部分工具（`rsync -t`、`cp -p`、tar 解包）会保留原时间。
4.  **atime 总不更新**：挂载选项 `relatime`/`noatime` 的结果，是正常现象。

## 相关文章

  - [ls](0023_Tools_File_ls.md)
  - [文件工具总览](0077_Tools_File.md)
  - [cp mv rm mkdir](0222_Tools_File_CopyMove.md)
