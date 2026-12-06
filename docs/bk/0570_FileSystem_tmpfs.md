-----

| Title     | FileSystem tmpfs                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:08:31Z`                               |
| Updated @ | `2026-12-06T03:08:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/570) |

-----

# tmpfs 与 ramfs

**tmpfs** 与 **ramfs** 都是基于内存的文件系统：读写极快，重启后内容消失。区别在于 tmpfs 有**大小限制并可使用
swap**，ramfs 不限大小、不会换出，有耗尽内存的风险。通常用 tmpfs。

## 对比

| 项目       | tmpfs                       | ramfs         |
| -------- | --------------------------- | ------------- |
| 大小限制     | 有（`size=`，默认内存的一半）          | 无             |
| 使用 swap  | 可以                          | 不可以           |
| 内存耗尽风险   | 受限                          | 高             |
| 显示在 `df` | 是                           | 是（但大小为 0）     |
| 典型用途     | `/tmp`、`/run`、`/dev/shm`、缓存 | initramfs 早期根 |

## 使用

``` bash
df -h -t tmpfs
mount | grep tmpfs
sudo mkdir /mnt/ram
sudo mount -t tmpfs -o size=2G,mode=1777,noexec,nosuid tmpfs /mnt/ram
sudo mount -o remount,size=4G /mnt/ram          # 动态调整大小
sudo umount /mnt/ram
```

`/etc/fstab`：

``` text
tmpfs  /tmp   tmpfs  defaults,noatime,size=2G,mode=1777  0 0
tmpfs  /var/cache/app  tmpfs  size=256M,uid=app,gid=app  0 0
```

常见系统目录：

| 目录              | 说明                                                  |
| --------------- | --------------------------------------------------- |
| `/dev/shm`      | POSIX 共享内存，见 [共享内存](0087_Linux_IPC_SharedMemory.md) |
| `/run`          | 运行时数据（pid、socket）                                   |
| `/run/user/UID` | 用户运行时目录                                             |
| `/tmp`          | 部分发行版默认是 tmpfs（Fedora、Arch）                         |

## 内存与 swap 的关系

``` mermaid
flowchart LR
    A["写入 tmpfs"] --> B["占用页缓存 属于 Shmem"]
    B --> C{"内存紧张"}
    C -->|有 swap| D["可被换出到 swap"]
    C -->|无 swap| E["无法回收 触发 OOM"]
```

图中：tmpfs 数据以**共享内存页**的形式存在，计入 `free` 的 `shared`，不能像普通页缓存那样直接丢弃，只能
swap；所以限制 `size` 并监控很重要，见 [free 与
available](0316_Tools_OS_free.md)。

## 用途与实践

  - **加速临时 IO**：编译中间文件、测试数据库、排序临时文件（`sort -T /dev/shm`）。
  - **保护 SSD**：把高频写的日志、缓存放内存（但断电丢失）。
  - **安全**：敏感临时数据放 tmpfs，关机即消失（`noexec,nosuid,nodev` 加固）。
  - 注意：`/tmp` 放 tmpfs 后，大文件会占内存；`systemd-tmpfiles` 控制清理。

## 查看占用

``` bash
grep -E 'Shmem|ShmemHugePages' /proc/meminfo
du -sh /dev/shm /tmp /run
```

## Reference

  - [内核文档 tmpfs](https://docs.kernel.org/filesystems/tmpfs.html)
  - `man 5 tmpfs`
