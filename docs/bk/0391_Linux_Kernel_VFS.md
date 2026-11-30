-----

| Title     | Linux Kernel VFS                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:22:17Z`                               |
| Updated @ | `2026-11-30T02:22:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/391) |

-----

# VFS

**VFS（Virtual File
System，虚拟文件系统）**是内核里的一个**抽象层**：它给用户程序提供统一的文件接口（`open`、`read`、`write`、`stat`……），并通过一组**函数指针表**把调用分发给具体的文件系统（ext4、xfs、btrfs、NFS、proc、tmpfs……）。这就是为什么同一个
`cat`、`cp` 能操作磁盘文件、网络文件系统、`/proc` 里的虚拟文件。文件系统概览见 [File
System](0064_FileSystem.md)。

## 分层结构

``` mermaid
flowchart TD
    A["用户程序 open read write stat"] --> B["系统调用接口"]
    B --> C["VFS 层：路径解析 文件描述符 缓存 dentry inode 权限检查"]
    C --> D["具体文件系统：ext4 xfs btrfs nfs tmpfs proc sysfs fuse overlayfs"]
    D --> E["页缓存 与 块层"]
    E --> F["块设备驱动 磁盘 SSD NVMe"]
    D --> G["网络 NFS CIFS"]
    D --> H["内存 tmpfs / 内核生成 proc sysfs"]
```

图中：

  - VFS
    位于系统调用与具体文件系统之间，**处理所有文件系统共有的事务**（路径查找、权限、文件描述符、缓存），再通过**操作表**调用具体文件系统的实现。
  - 下层可以是磁盘文件系统（经页缓存与块层，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)、[块层与 I/O
    调度](0395_Linux_Kernel_BlockLayer.md)）、网络文件系统、纯内存文件系统，或内核动态生成内容的虚拟文件系统（见
    [proc 与 sys 文件系统](0358_Linux_Kernel_ProcSys.md)）。
  - 关键结论：VFS 是**面向对象思想在 C 里的实现**——统一接口 + 各实现提供自己的"虚函数表"。

## 四个核心对象

VFS 用四类对象描述文件系统：

| 对象         | 结构体                  | 描述什么                                        | 生命周期                         |
| ---------- | -------------------- | ------------------------------------------- | ---------------------------- |
| **超级块**    | `struct super_block` | **一个已挂载的文件系统实例**：类型、块大小、根 dentry、状态         | 挂载时创建，卸载时销毁                  |
| **inode**  | `struct inode`       | **一个文件的元数据**：类型、权限、属主、大小、时间、数据位置（**不含文件名**） | 与文件共存；缓存于内存                  |
| **dentry** | `struct dentry`      | **目录项**：文件名 ↔ inode 的映射，以及目录树中的位置（父子关系）     | 路径查找时按需创建，缓存（dcache）         |
| **file**   | `struct file`        | **一次打开**：当前偏移、打开标志、指向 dentry/inode          | 每次 `open` 创建，`close` 引用归零时销毁 |

``` mermaid
flowchart LR
    FD["进程文件描述符表 fd 3"] --> F["struct file：偏移 flags f_op"]
    F --> D["struct dentry：名字 parent"]
    D --> I["struct inode：mode size i_op 数据块位置"]
    I --> S["struct super_block：所属文件系统 s_op"]
```

图中：

  - 进程的**文件描述符**（整数）指向内核的 `struct file`（一次打开的状态），再指向 `dentry`（名字）与
    `inode`（真实文件），最后是所属**超级块**（文件系统）。
  - **同一个文件被多次 `open`** 会产生多个 `struct file`（各有独立偏移），但共享同一个
    `inode`；`dup`/`fork` 则让多个 fd 共享**同一个** `struct file`（共享偏移），见 [fork
    exec clone](0368_Linux_Kernel_ForkExecClone.md)。
  - 文件名属于 dentry，不属于 inode：这就是**硬链接**（多个 dentry 指向同一 inode）能够存在的原因，见
    [inode 与
    dentry](0392_Linux_Kernel_InodeDentry.md)、[ln](0033_Tools_File_ln.md)。

## 操作表：多态

每类对象带一个函数指针表，由具体文件系统填充：

| 操作表                        | 典型成员                                                                                               | 作用                                                                                |
| -------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `super_operations`         | `alloc_inode`、`write_inode`、`sync_fs`、`statfs`、`evict_inode`                                       | 文件系统级操作                                                                           |
| `inode_operations`         | `lookup`、`create`、`link`、`unlink`、`mkdir`、`rename`、`getattr`、`setattr`                             | 对目录/文件元数据的操作                                                                      |
| `file_operations`          | `read_iter`、`write_iter`、`mmap`、`llseek`、`unlocked_ioctl`、`fsync`、`poll`、`iterate_shared`（readdir） | 对**已打开文件**的操作；字符设备驱动也实现它，见 [file\_operations](0429_Driver_Char_FileOperations.md) |
| `dentry_operations`        | `d_revalidate`、`d_hash`、`d_compare`                                                                | 目录项行为（NFS、大小写不敏感文件系统用）                                                            |
| `address_space_operations` | `read_folio`、`readahead`、`writepages`、`dirty_folio`                                                | 页缓存与存储的交互                                                                         |

``` c
static const struct file_operations my_fops = {
    .owner  = THIS_MODULE,
    .read   = my_read,
    .write  = my_write,
    .llseek = default_llseek,
};
```

这样 `read()` 到了内核，只需调用 `file->f_op->read_iter(...)`，不必知道底层是 ext4 还是管道还是
`/proc` 文件。

## 一次 read 的路径

``` mermaid
flowchart TD
    A["read fd buf n"] --> B["ksys_read：fd 到 struct file"]
    B --> C["vfs_read：检查权限与可读 调用 file->f_op->read_iter"]
    C --> D["ext4_file_read_iter → generic_file_read_iter"]
    D --> E["在页缓存里查找 命中则 copy_to_user"]
    E --> F["未命中：a_ops->read_folio 或 readahead 经块层读盘 再复制"]
```

图中：

  - VFS 通过 `f_op` 分发到 ext4 的实现，ext4 通常再调用**通用页缓存读路径**，未命中才经
    `address_space_operations` 与块层访问磁盘，见
    [页缓存](0384_Linux_Kernel_Memory_PageCache.md)、[系统调用路径](0364_Linux_Kernel_Syscall.md)。
  - 写、`fsync`、`mmap` 路径类似，只是调用不同的操作。

## 路径名解析（lookup）

`open("/home/alice/a.txt")` 要把路径变成 dentry/inode：

1.  从**根**（绝对路径）或**当前目录**（相对路径，`cwd`）开始。
2.  对每个路径分量，先在 **dcache**（dentry 缓存，哈希表）里查找；命中直接得到 dentry（`rcu-walk`
    无锁快速路径）。
3.  未命中则调用父目录 inode 的 `->lookup()`，由文件系统读取目录并构造 inode/dentry，放入缓存（**含"负
    dentry"**，缓存"该名字不存在"的结果）。
4.  遇到**挂载点**则切换到被挂载文件系统的根；遇到**符号链接**则展开（有嵌套深度限制，约 40）。
5.  每一步检查**搜索（x）权限**；最后检查目标文件的打开权限，见 [权限](0184_Linux_Permission.md)。

<!-- end list -->

``` bash
strace -e trace=openat,stat cat /etc/hostname           # 见 strace 文章
sudo cat /proc/sys/fs/dentry-state                      # dcache 统计
```

## 挂载与命名空间

  - 每次挂载创建一个 `struct mount` 与 `super_block`，把文件系统接到目录树的某个 dentry 上，见
    [mount 与 fstab](0260_Tools_OS_mount.md)。
  - **挂载命名空间**让不同进程看到不同的挂载视图（容器的基础），`chroot`/`pivot_root` 改变根，见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)、[chroot 与
    pivot\_root](0414_Linux_Kernel_Container_chroot.md)。
  - **overlayfs** 等**叠加**文件系统在 VFS 之上组合多个目录（容器镜像层），见
    [镜像与容器](0296_Linux_Container_Docker_Image.md)。
  - **FUSE** 把文件系统实现放到用户态进程（sshfs、ntfs-3g），VFS 通过 `/dev/fuse` 与它通信。

## 观察

``` bash
cat /proc/filesystems                          # 内核注册的文件系统类型（nodev 表示无需块设备）
cat /proc/self/mountinfo                       # 本进程视图的挂载信息，见 proc 与 sys 文件系统
findmnt -o TARGET,SOURCE,FSTYPE,OPTIONS
sudo ls -l /proc/<pid>/fd                      # 进程打开的文件
cat /proc/<pid>/fdinfo/3                       # pos（偏移）、flags、mnt_id
sudo cat /proc/sys/fs/file-nr                  # 已分配 / 已使用 / 系统上限的文件对象数
sudo bpftrace -e 'kprobe:vfs_read { @[comm] = count(); }'          # 谁在读，见 eBPF 与 bpftrace
sudo opensnoop-bpfcc                           # 见 BCC 工具集
```

## 注册一个新文件系统（概念）

``` c
static struct file_system_type my_fs_type = {
    .owner    = THIS_MODULE,
    .name     = "myfs",
    .mount    = myfs_mount,           // 或 init_fs_context（新式）
    .kill_sb  = kill_litter_super,
};
register_filesystem(&my_fs_type);     // 之后 mount -t myfs 即可
```

实现要点是：提供超级块初始化、根 inode/dentry，以及各 `*_operations` 表。简单的内存文件系统可参考
`ramfs`；内核文档 `Documentation/filesystems/vfs.rst` 有完整说明。

## 常见问题

1.  **`Too many open files`**：进程 fd 上限（`ulimit -n`）或系统 `fs.file-max`，见
    [ulimit](0041_Tools_OS_ulimit.md)、[lsof](0252_Tools_Process_lsof.md)。
2.  **删除文件后空间没释放**：还有打开的 `struct file` 引用其 inode，关闭后才真正释放，见 [inode 与
    dentry](0392_Linux_Kernel_InodeDentry.md)。
3.  **同一文件两个进程各自偏移**：各自 `open` 得到独立 `struct file`；`fork`/`dup` 才共享。
4.  **不同文件系统间 `mv` 很慢**：跨文件系统（跨超级块）无法 `rename`，退化为复制再删除，见 [cp mv rm
    mkdir](0222_Tools_File_CopyMove.md)。
5.  **想知道某文件属于哪种文件系统**：`stat -f file`、`findmnt -T file`。

## 相关文章

  - [File System](0064_FileSystem.md)
  - [inode 与 dentry](0392_Linux_Kernel_InodeDentry.md)
  - [页缓存](0384_Linux_Kernel_Memory_PageCache.md)
  - [mount 与 fstab](0260_Tools_OS_mount.md)
