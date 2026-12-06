-----

| Title     | Tools File Links                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:11Z`                               |
| Updated @ | `2026-12-06T02:56:11Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/521) |

-----

# 硬链接与软链接

Linux 文件名与内容分离：目录项（名字）指向 **inode**，inode 保存元数据与数据块位置。**硬链接**是同一个 inode
的多个名字，\*\*软链接（符号链接）\*\*是一个保存着路径的特殊文件。命令用法见
[ln](0033_Tools_File_ln.md)，inode 概念见 [inode 与
dentry](0392_Linux_Kernel_InodeDentry.md)。

## 结构图

``` mermaid
flowchart LR
    N1["目录项 a.txt"] --> I["inode 1234 数据块"]
    N2["目录项 hard.txt 硬链接"] --> I
    S["软链接 soft.txt 内容是路径 a.txt"] -.->|按路径解析| N1
```

图中：`a.txt` 与 `hard.txt` 指向同一 inode，删除其中一个不影响另一个；`soft.txt`
保存路径字符串，原文件被删除后链接悬空（dangling）。

## 对比

| 特性      | 硬链接             | 软链接              |
| ------- | --------------- | ---------------- |
| 本质      | 同一 inode 的另一个名字 | 独立 inode，内容是目标路径 |
| 跨文件系统   | 不能              | 可以               |
| 链接目录    | 不能（除 root 特殊情况） | 可以               |
| 目标删除后   | 数据仍在（链接计数 \> 0） | 悬空失效             |
| 大小      | 与原文件相同（同一份数据）   | 路径字符串长度          |
| `ls -l` | 链接数 +1          | 显示 `l` 与 `->`    |
| 权限      | 同 inode         | 链接本身 777，实际看目标   |
| 相对路径    | 无意义             | 相对**链接所在目录**解析   |

## 实验

``` bash
echo hello > a.txt
ln a.txt hard.txt          # 硬链接
ln -s a.txt soft.txt       # 软链接
ls -li a.txt hard.txt soft.txt     # -i 显示 inode，a 与 hard 相同
stat a.txt | grep Links            # Links: 2
rm a.txt
cat hard.txt               # 仍然可读
cat soft.txt               # No such file or directory（悬空）
readlink -f soft.txt       # 解析为绝对路径
find . -xtype l            # 查找悬空软链接
find / -xdev -samefile hard.txt    # 查找同一 inode 的所有名字
```

## 使用场景

| 场景                                     | 方式                                                               |
| -------------------------------------- | ---------------------------------------------------------------- |
| 版本切换 `current -> release-3`            | 软链接，原子替换 `ln -sfn`                                               |
| 配置文件集中管理 dotfiles                      | 软链接                                                              |
| 备份快照省空间（rsnapshot、`rsync --link-dest`） | 硬链接                                                              |
| 命令别名 `/usr/bin/python -> python3`      | 软链接，见 [update-alternatives](0016_Tools_OS_updatealternatives.md) |
| 防止误删重要文件                               | 硬链接多一个名字                                                         |

## 注意

  - 硬链接的"删除"是 `unlink`：当 inode 链接计数为 0 且无进程打开时，数据才释放。
  - 编辑器"保存时重写文件"可能破坏硬链接关系（生成新 inode）。
  - 软链接循环最多解析约 40 层，之后报 `Too many levels of symbolic links`。
  - 开启 `fs.protected_hardlinks`、`fs.protected_symlinks`（见 [sysctl
    参数](0357_Linux_Kernel_sysctl.md)）以防止特定提权攻击。

## Reference

  - `man 7 symlink`、`man ln`
