-----

| Title     | Linux Kernel OverlayFS                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:59Z`                               |
| Updated @ | `2026-12-06T03:50:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/745) |

-----

# OverlayFS 实现

[OverlayFS](0569_FileSystem_OverlayFS.md)
把多个目录叠加成统一视图。本文看**内核实现**：它是一个**栈式文件系统**，自身不存数据，而是把
VFS 操作**转发给下层文件系统**（lower / upper）。代码在 `fs/overlayfs/`。

## 核心对象

``` mermaid
flowchart TD
    A["overlay 超级块 ovl_fs 保存 upper mnt 与 lower mnt 数组 workdir"] --> B["overlay inode ovl_inode 指向 实际 upper inode 与 lower inode"]
    B --> C["overlay dentry ovl_entry 记录 该路径在各层的位置 lowerstack"]
    C --> D["打开文件 ovl_open 实际 open 下层文件 返回 realfile"]
```

图中：overlay 的每个 inode/dentry 内部保存**它在 upper 与各 lower
层的真实对象**；读写时把请求交给真实文件（`ovl_real_file`），因此行为由底层文件系统决定。

## 关键机制

| 机制                  | 实现                                                                                       |
| ------------------- | ---------------------------------------------------------------------------------------- |
| **lookup**          | 沿 upper → lower 逐层查找路径，**首个**存在的层决定类型；目录则合并所有层的同名目录                                      |
| **目录合并**            | `readdir` 时合并各层条目，去重，隐藏被 whiteout 标记的项（`ovl_dir_cache`）                                  |
| **copy-up**         | 首次**写/改属性/重命名**下层文件时，先把文件（含元数据、xattr）复制到 upper（`ovl_copy_up`），再在 upper 上修改；目录只复制元数据      |
| **whiteout**        | 删除下层文件：在 upper 创建 **字符设备 (0,0)** 文件遮盖；删除目录用 **opaque xattr**（`trusted.overlay.opaque=y`） |
| **redirect\_dir**   | 重命名下层目录时，在 upper 的新目录上记录 `trusted.overlay.redirect` 指向原路径，避免 `EXDEV`                     |
| **metacopy**        | 只改元数据（`chmod`/`chown`）时只复制元数据，数据延迟复制                                                     |
| **index**           | 硬链接一致性（`index=on`），NFS 导出                                                                |
| **xino / inode 编号** | 保证 `st_dev/st_ino` 唯一稳定（`xino=on`）                                                       |
| **volatile**        | 容器可写层不 `sync`（`volatile` 选项）提速                                                           |

## copy-up 路径

``` mermaid
flowchart LR
    A["open O_WRONLY 或 write 到下层文件"] --> B["ovl_copy_up_one"]
    B --> C["在 workdir 创建 临时文件 复制 数据 属性 xattr"]
    C --> D["原子 rename 到 upper 目标位置"]
    D --> E["之后读写直接作用于 upper"]
```

图中：copy-up 先在 `workdir` 里完整构造，再**原子 rename** 到位，保证中途失败不会留下半成品；这也是
`workdir` 必须与 `upperdir` 位于同一文件系统的原因。

## 观察

``` bash
mount | grep overlay                                   # 选项：lowerdir upperdir workdir
cat /proc/self/mountinfo | grep overlay
sudo getfattr -d -m 'trusted.overlay.*' /path/in/upper # whiteout opaque redirect origin
ls -l upper/ | grep '^c'                               # whiteout 字符设备 0,0
sudo bpftrace -e 'kprobe:ovl_copy_up_one { printf("%s copy-up\n", comm); }'     # 谁触发 copy-up
cat /sys/module/overlay/parameters/*
```

## 性能与注意

| 问题              | 说明                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------ |
| 首次写大文件很慢        | 整文件 copy-up；用 volume 放可写数据，见 [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md) |
| 层数多             | lookup 逐层，深层镜像略慢（Docker 层数上限约 128）                                                         |
| `rename` 目录     | 需要 `redirect_dir`，否则 `EXDEV`，部分程序失败                                                        |
| `inotify`       | 对下层修改不触发事件（只监听 overlay 层的操作），见 [inotify 文件监控](0522_Tools_File_inotify.md)                  |
| 硬链接             | 跨层断开，`index=on` 修复                                                                         |
| 下层必须只读          | 修改下层目录会导致行为未定义（容器运行时保证）                                                                    |
| SELinux/user ns | 需要 `userxattr`、idmapped mounts 配合，见 user namespace                                         |

## 对比同类

| 方案                 | 说明                                                         |
| ------------------ | ---------------------------------------------------------- |
| AUFS               | 旧联合文件系统，未进主线                                               |
| devicemapper thin  | 块级快照，Docker 旧驱动                                            |
| Btrfs/ZFS snapshot | 文件系统级快照，见 [Btrfs 实现](0742_Linux_Kernel_Btrfs.md)           |
| **fuse-overlayfs** | rootless 容器在旧内核上的用户态实现，见 [FUSE](0744_Linux_Kernel_FUSE.md) |

镜像层原理见 [镜像与容器](0296_Linux_Container_Docker_Image.md)，使用示例见
[OverlayFS](0569_FileSystem_OverlayFS.md)。

## Reference

  - [内核文档 overlayfs](https://docs.kernel.org/filesystems/overlayfs.html)
  - [fs/overlayfs
    源码](https://elixir.bootlin.com/linux/latest/source/fs/overlayfs)
