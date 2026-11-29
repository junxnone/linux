-----

| Title     | Tools Process lsof                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:34:27Z`                               |
| Updated @ | `2026-11-29T16:34:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/252) |

-----

# lsof

lsof（list open files）列出系统中所有**已打开的文件**。Linux
的哲学是"一切皆文件"：普通文件、目录、设备、管道、网络套接字都是文件，所以
lsof 能回答大量排查问题——"谁占用了这个端口""哪个进程还握着已删除的文件""为什么 U 盘卸载不了"。

## 输出格式

``` text
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF   NODE NAME
nginx    1234 root  cwd    DIR    8,1     4096      2 /
nginx    1234 root    6u  IPv4  55123      0t0    TCP *:80 (LISTEN)
python3  5678 alice  3w    REG    8,1 10485760 131090 /var/log/app.log
```

| 列                    | 含义                                                                             |
| -------------------- | ------------------------------------------------------------------------------ |
| COMMAND / PID / USER | 进程名 / PID / 属主                                                                 |
| FD                   | 文件描述符：`cwd` 当前目录、`txt` 程序本身、`mem` 内存映射、数字+模式（`3r` 读、`3w` 写、`3u` 读写）            |
| TYPE                 | `REG` 普通文件、`DIR` 目录、`IPv4`/`IPv6` 套接字、`unix` Unix 套接字、`FIFO` 管道、`CHR`/`BLK` 设备 |
| DEVICE / NODE        | 设备号 / inode 号                                                                  |
| SIZE/OFF             | 文件大小或当前偏移                                                                      |
| NAME                 | 路径，或网络连接的地址端口及状态                                                               |

## 常用选项

``` bash
lsof                              # 全部（很长，通常配合筛选）
sudo lsof -u alice                # 某用户打开的文件
sudo lsof -p 1234                 # 某进程打开的文件
sudo lsof -c nginx                # 命令名以 nginx 开头的进程
lsof /var/log/syslog              # 谁在使用这个文件
lsof +D /mnt/usb                  # 目录下所有被打开的文件（递归，较慢）
lsof +d /mnt/usb                  # 仅该目录一层
lsof -t /var/log/app.log          # 只输出 PID，便于脚本
```

选项的组合规则：**多个选项默认是"或"关系**，加 `-a` 才是"与"：

``` bash
lsof -a -u alice -c python        # alice 的 python 进程
lsof -u ^root                     # 排除 root
```

## 查看网络连接

``` bash
sudo lsof -i                      # 所有网络连接
sudo lsof -i :80                  # 80 端口
sudo lsof -i tcp:22               # TCP 22
sudo lsof -iTCP -sTCP:LISTEN -P -n    # 所有监听的 TCP 端口（-P 不转换端口名，-n 不解析主机名）
sudo lsof -i @192.168.1.10        # 与某主机的连接
sudo lsof -i 4                    # 仅 IPv4
```

`-P -n` 可以避免 DNS 反查导致的缓慢；端口占用的更多工具见
[端口](0133_Tools_OS_Port.md)、[端口工具](0056_Tools_Networks_Port.md)
和 [ss](0266_Tools_Networks_ss.md)。

## 典型场景

``` mermaid
flowchart TD
    A["故障现象"] --> B{类型}
    B -->|"端口被占用 Address already in use"| C["lsof -i :PORT 找到占用的进程"]
    B -->|"卸载失败 target is busy"| D["lsof +D 挂载点 找到占用的进程"]
    B -->|"rm 后磁盘空间没释放"| E["lsof +L1 找到已删除但仍打开的文件"]
    B -->|"进程打开文件过多 Too many open files"| F["lsof -p PID 统计 FD 数量"]
```

图中：

  - 每个故障现象对应一种 lsof 用法，核心都是"通过文件找到进程"。
  - 找到进程后再决定：终止、重启，或排查该进程的行为。

### 1\. 端口被占用

``` bash
sudo lsof -i :8080
# COMMAND  PID USER FD TYPE ... NAME
# java    4321 bob  45u IPv6 ... *:8080 (LISTEN)
```

### 2\. 卸载 U 盘或分区失败

``` bash
umount /mnt/usb         # target is busy
lsof +D /mnt/usb        # 找出占用者，关闭或杀掉后再卸载
fuser -vm /mnt/usb      # 类似功能的命令
```

挂载与卸载见 [mount 与 fstab](0260_Tools_OS_mount.md)。

### 3\. 已删除文件仍占用空间

删除文件时若有进程仍打开着，空间要等进程关闭才释放，现象是 `df` 显示满、`du` 却找不到大文件：

``` bash
sudo lsof +L1                         # 链接数小于 1（已删除）的打开文件
sudo lsof | grep '(deleted)'
# 释放空间且不重启进程：清空该文件
: > /proc/<pid>/fd/<fd>
```

配合 [du df](0226_Tools_File_DiskUsage.md) 使用。日志文件被 `rm`
而服务没重开，是最常见的原因，正确做法是用
[logrotate](0276_Tools_OS_logrotate.md) 或 `truncate`。

### 4\. 文件描述符泄漏

``` bash
ls /proc/<pid>/fd | wc -l             # 进程当前打开的 FD 数
lsof -p <pid> | awk '{print $5}' | sort | uniq -c | sort -rn      # 按类型统计
ulimit -n                             # 当前限制，见 ulimit 文章
cat /proc/<pid>/limits | grep 'open files'
```

统计方法见 [uniq 与 wc](0229_Tools_Text_uniq.md)，限制见
[ulimit](0041_Tools_OS_ulimit.md)。

## 重复模式与输出控制

``` bash
lsof -r 2 -i :80                  # 每 2 秒重复一次
lsof -F pcn -p 1234               # 机器可读格式：p 进程、c 命令、n 名称
lsof -nP -iTCP -sTCP:ESTABLISHED  # 已建立的连接
```

## lsof 与 /proc

lsof 的数据来自 `/proc/<pid>/fd/`、`/proc/<pid>/maps`、`/proc/net/` 等，见 [proc 与
sys 文件系统](0358_Linux_Kernel_ProcSys.md)。普通用户只能看到自己的进程，**要查看全部必须使用
sudo**。

## 常见问题

1.  **输出为空**：权限不足，加 `sudo`。
2.  **运行很慢**：全盘 `+D` 遍历目录或 DNS 反查，加 `-n -P` 并缩小范围。
3.  **看不到容器里的进程**：容器有独立的命名空间，进入容器或使用宿主机的 PID。
4.  **`lsof: WARNING: can't stat() fuse.gvfsd-fuse`**：FUSE 文件系统的警告，可加
    `-w` 忽略。
5.  **NFS 挂载点上的 lsof 卡住**：NFS 服务器失联，见 [NFS](0238_Tools_Remote_NFS.md)。

## 相关文章

  - [进程管理总览](0032_Tools_Process.md)
  - [ps 与 pstree](0246_Tools_Process_ps.md)
  - [kill](0019_Tools_Process_kill.md)
