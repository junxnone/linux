-----

| Title     | Linux Kernel Inotify                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:51:21Z`                               |
| Updated @ | `2026-12-06T03:51:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/748) |

-----

# inotify 与 fanotify

Linux 有两套**文件系统事件通知**接口：**inotify**（监视具体文件/目录的增删改）与
**fanotify**（可监视**整个挂载点/文件系统**，且能**拦截并放行/拒绝**访问，用于杀毒、HSM、审计）。用户层用法见
[inotify 文件监控](0522_Tools_File_inotify.md)。

## 对比

| 项目   | inotify                 | fanotify                                                                        |
| ---- | ----------------------- | ------------------------------------------------------------------------------- |
| 监视对象 | 单个 inode（文件/目录，**不递归**） | inode、**挂载点（mark mount）、整个文件系统**                                                |
| 事件   | 创建、修改、删除、移动、属性、打开、关闭    | 打开、访问、修改、关闭，**以及权限事件（`FAN_OPEN_PERM` 等，可拒绝）**；5.1+ 增加创建/删除/移动（`FAN_REPORT_FID`） |
| 事件信息 | 文件名（相对被监视目录）            | 文件描述符（可直接读文件）、PID、或 file handle                                                 |
| 阻塞决策 | 无                       | **有**：权限事件需响应 `FAN_ALLOW/DENY`                                                  |
| 权限   | 普通用户可用                  | 大部分需 `CAP_SYS_ADMIN`                                                            |
| 用途   | 同步工具、IDE、热加载、日志监视       | 杀毒扫描、文件审计、备份、HSM                                                                |

``` mermaid
flowchart LR
    A["应用 文件操作 open write unlink"] --> B["VFS fsnotify 钩子"]
    B --> C["inotify 实例 watch 事件队列"]
    B --> D["fanotify 组 mark 事件队列 与 权限响应"]
    C --> E["监视进程 read 事件"]
    D --> F["监视进程 read 事件 并对权限事件 write 响应"]
```

图中：二者都挂在 VFS 的 **fsnotify** 框架上；inotify 只**通知**，fanotify
的权限事件会**阻塞访问者**直到用户态答复。

## inotify 内部

``` c
int fd = inotify_init1(IN_NONBLOCK);
int wd = inotify_add_watch(fd, "/etc", IN_CREATE | IN_MODIFY | IN_DELETE | IN_MOVED_TO);
char buf[4096];
ssize_t n = read(fd, buf, sizeof buf);               // struct inotify_event：wd mask cookie len name[]
```

  - 每个 watch 对应一个 inode 上的 `fsnotify_mark`，占用内核内存（约 1KB/个）。
  - 限制：`fs.inotify.max_user_watches`（默认
    8192–524288）、`max_user_instances`、`max_queued_events`，见
    [sysctl 参数](0357_Linux_Kernel_sysctl.md)。
  - **不递归**：监视整棵树要为每个子目录加 watch，并处理新建目录的竞态。
  - `IN_Q_OVERFLOW`：队列满，事件丢失，需要重新扫描。
  - 对 **NFS/FUSE** 远程修改、overlayfs 下层修改**可能收不到事件**，见 [OverlayFS
    实现](0745_Linux_Kernel_OverlayFS.md)。

## fanotify 示例

``` c
int fan = fanotify_init(FAN_CLOEXEC | FAN_CLASS_CONTENT | FAN_NONBLOCK, O_RDONLY | O_LARGEFILE);
fanotify_mark(fan, FAN_MARK_ADD | FAN_MARK_MOUNT, FAN_OPEN_PERM | FAN_CLOSE_WRITE, AT_FDCWD, "/home");
struct fanotify_event_metadata ev;
while (read(fan, &ev, sizeof ev) > 0) {
    if (ev.mask & FAN_OPEN_PERM) {
        /* 用 ev.fd 读取文件内容做扫描 */
        struct fanotify_response r = { .fd = ev.fd, .response = FAN_ALLOW };   // 或 FAN_DENY
        write(fan, &r, sizeof r);
    }
    close(ev.fd);
}
```

| 类（class）                | 说明                    |
| ----------------------- | --------------------- |
| `FAN_CLASS_NOTIF`       | 仅通知                   |
| `FAN_CLASS_CONTENT`     | 在内容访问前拿到事件，可做权限决策（杀毒） |
| `FAN_CLASS_PRE_CONTENT` | 在内容填充前（HSM，延迟加载）      |

`FAN_MARK_FILESYSTEM`（整个文件系统）、`FAN_REPORT_FID/DFID_NAME`（事件带文件句柄与目录名，不再需要
fd，便于监视大量文件）。

## 选择

| 需求                 | 使用                                        |
| ------------------ | ----------------------------------------- |
| 编辑器/IDE 监视项目目录     | inotify（注意 `max_user_watches`）            |
| 监视整个文件系统、杀毒/DLP/审计 | **fanotify**                              |
| 要拦截（拒绝）访问          | fanotify 权限事件                             |
| 容器/命名空间内审计         | fanotify（mount/fs mark），或 eBPF、auditd     |
| 超大规模目录树            | fanotify FID 或 eBPF，避免 inotify 的 watch 爆炸 |

## 观察

``` bash
cat /proc/sys/fs/inotify/{max_user_watches,max_user_instances}
for p in /proc/[0-9]*/fd/*; do readlink $p 2>/dev/null | grep -q inotify && echo $p; done | wc -l   # 谁占用 inotify 实例
sudo ls -l /proc/<PID>/fdinfo/<fd>                # 每个 watch 的 inode 与 mask
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_inotify_add_watch { @[comm] = count(); }'
```

## 注意

  - 事件合并与顺序保证有限；写入过程中被中断的**部分写**需配合 `IN_CLOSE_WRITE` 判断完成。
  - fanotify 权限事件若用户态**不响应**，访问者会一直阻塞（需看门狗与超时设计）。
  - 相关：[页缓存与写回](0393_Linux_Kernel_Writeback.md)、[VFS](0391_Linux_Kernel_VFS.md)。

## Reference

  - `man 7 inotify`、`man 7 fanotify`
  - [内核文档 fsnotify](https://docs.kernel.org/filesystems/inotify.html)
