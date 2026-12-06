-----

| Title     | Linux Kernel FUSE                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:50:52Z`                               |
| Updated @ | `2026-12-06T03:50:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/744) |

-----

# FUSE

**FUSE（Filesystem in Userspace）** 允许在**用户态**实现文件系统：内核的 FUSE 模块把 VFS
请求转发给用户态守护进程，由它处理并返回。sshfs、s3fs、rclone mount、NTFS-3G、GlusterFS
客户端、`gocryptfs`、`AppImage`（squashfuse）都基于它。无需写内核代码，调试方便、更安全。

## 架构

``` mermaid
flowchart LR
    A["应用 read open stat"] --> B["VFS"]
    B --> C["内核 fuse 模块 /dev/fuse"]
    C -->|请求队列 通过 /dev/fuse 读取| D["用户态 FUSE 守护进程 libfuse"]
    D -->|处理 访问网络 本地文件 等| E["后端 存储"]
    D -->|回复 写回 /dev/fuse| C
    C --> B
    B --> A
```

图中：应用的文件操作经 VFS 进入 fuse 内核模块，模块把请求放入队列，**守护进程从 `/dev/fuse`
读取请求、处理后写回应答**，内核再唤醒应用。每次操作多了**两次上下文切换与数据拷贝**。

## 最小示例（libfuse3，C）

``` c
#define FUSE_USE_VERSION 31
#include <fuse3/fuse.h>
#include <string.h>
#include <errno.h>
static const char *msg = "hello fuse\n";
static int hello_getattr(const char *p, struct stat *st, struct fuse_file_info *fi) {
    memset(st, 0, sizeof *st);
    if (!strcmp(p, "/")) { st->st_mode = S_IFDIR | 0755; st->st_nlink = 2; }
    else if (!strcmp(p, "/hello")) { st->st_mode = S_IFREG | 0444; st->st_nlink = 1; st->st_size = strlen(msg); }
    else return -ENOENT;
    return 0;
}
static int hello_readdir(const char *p, void *buf, fuse_fill_dir_t fill, off_t off, struct fuse_file_info *fi, enum fuse_readdir_flags fl) {
    fill(buf, ".", NULL, 0, 0); fill(buf, "..", NULL, 0, 0); fill(buf, "hello", NULL, 0, 0); return 0;
}
static int hello_read(const char *p, char *buf, size_t size, off_t off, struct fuse_file_info *fi) {
    size_t len = strlen(msg); if (off >= len) return 0; if (off + size > len) size = len - off;
    memcpy(buf, msg + off, size); return size;
}
static const struct fuse_operations ops = { .getattr = hello_getattr, .readdir = hello_readdir, .read = hello_read };
int main(int argc, char *argv[]) { return fuse_main(argc, argv, &ops, NULL); }
```

``` bash
sudo apt install libfuse3-dev fuse3
gcc hello.c -o hello $(pkg-config --cflags --libs fuse3)          # pkg-config 见 [pkg-config](0546_Tools_Dev_pkgconfig.md)
mkdir mnt && ./hello -f mnt &
cat mnt/hello ; ls -l mnt ; fusermount3 -u mnt
```

Python 可用 `fusepy`、`pyfuse3`；Go 用 `bazil.org/fuse`、`go-fuse`；Rust 用
`fuser`。

## 常用选项

``` bash
./fs -o allow_other,default_permissions,max_read=131072,auto_unmount mnt
# 挂载选项：allow_other（其他用户可访问，需 /etc/fuse.conf user_allow_other）
#          entry_timeout attr_timeout（内核缓存元数据时间）
#          direct_io（绕过页缓存） kernel_cache（保留页缓存）
#          writeback_cache（合并写）、max_background、splice
cat /sys/fs/fuse/connections/*/waiting             # 等待中的请求数（排查卡死）
echo 1 | sudo tee /sys/fs/fuse/connections/<n>/abort   # 强制中止卡死的挂载
```

## 性能

| 开销                      | 说明                                                                    |
| ----------------------- | --------------------------------------------------------------------- |
| 上下文切换 + 拷贝              | 小 IO 延迟大，吞吐低于内核文件系统                                                   |
| 缓存                      | 用 `entry/attr_timeout`、页缓存、`writeback_cache` 缓解                       |
| 并发                      | libfuse 多线程；`max_background`                                          |
| **passthrough**（6.9+）   | 打开文件直通内核，绕过用户态读写路径（性能接近原生）                                            |
| **io\_uring 通道**（6.14+） | 降低与内核的通信开销                                                            |
| virtiofs                | 虚拟机共享宿主目录，基于 FUSE 协议，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md) |

## 典型使用与注意

| 场景      | 说明                                                                                                                    |
| ------- | --------------------------------------------------------------------------------------------------------------------- |
| 云存储挂载   | `sshfs`（见 [sshfs](0542_Tools_Remote_sshfs.md)）、`rclone mount`（见 [rclone](0523_Tools_File_rclone.md)）、`s3fs`、`gcsfuse` |
| 加密      | `gocryptfs`、`encfs`                                                                                                   |
| 容器      | rootless 的 `fuse-overlayfs`、`squashfuse`                                                                              |
| 安全      | 守护进程崩溃/卡死会让访问挂起（`D` 状态，见 [进程状态 D 与 Z](0560_Tools_Process_State.md)）；`allow_other` 风险                                  |
| 文件系统一致性 | 实现者要处理并发、`flush/fsync` 语义，见 [fsync 与数据持久性](0659_Linux_Perf_fsync.md)                                                  |
| 对比内核实现  | 原型快、安全；极致性能仍用内核文件系统，见 [VFS](0391_Linux_Kernel_VFS.md)                                                                 |

## Reference

  - [内核文档 FUSE](https://docs.kernel.org/filesystems/fuse.html)
  - [libfuse](https://github.com/libfuse/libfuse)
