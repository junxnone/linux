-----

| Title     | Tools File inotify                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:56:19Z`                               |
| Updated @ | `2026-12-07T04:03:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/522) |

-----

# inotify 文件监控

**inotify**
是内核提供的文件系统事件通知机制：应用订阅某个文件/目录，发生创建、修改、删除、移动等事件时内核主动通知，避免定时轮询扫描。IDE
自动刷新、`tail -f`、同步工具（syncthing、lsyncd）、热加载、构建监视器都用它。内核层见 [inotify 与
fanotify](0748_Linux_Kernel_Inotify.md)。

## 事件类型

| 事件                              | 含义                          |
| ------------------------------- | --------------------------- |
| `IN_CREATE`                     | 目录内创建文件                     |
| `IN_MODIFY`                     | 文件内容被修改                     |
| `IN_CLOSE_WRITE`                | 以写方式打开的文件被关闭（"写完了"，最适合触发处理） |
| `IN_DELETE`                     | 删除                          |
| `IN_MOVED_FROM` / `IN_MOVED_TO` | 移出 / 移入                     |
| `IN_ATTRIB`                     | 元数据（权限、时间）变化                |
| `IN_OPEN` / `IN_ACCESS`         | 打开 / 读取                     |

## inotify-tools

``` bash
sudo apt install inotify-tools
inotifywait -m -r -e create,modify,delete /srv/data         # 持续监视目录
inotifywait -e close_write --format '%w%f' /srv/upload      # 单次等待，打印路径
```

## 实用：监控目录并自动处理

``` bash
inotifywait -m -e close_write --format '%w%f' /srv/upload | while read -r f; do
  echo "new file: $f"
  gzip -k "$f"
done
```

用 `close_write` 而非 `create`，避免文件还在写入时被处理。

## 实用：配置变化自动重载

``` bash
while inotifywait -e modify,move_self /etc/nginx/nginx.conf; do
  nginx -t && systemctl reload nginx
done
```

## 编程接口

``` python
import inotify_simple          # pip install inotify_simple
i = inotify_simple.INotify()
i.add_watch('/tmp', inotify_simple.flags.CREATE)
for e in i.read():
    print(e)
```

## 内核限制

``` bash
cat /proc/sys/fs/inotify/max_user_watches     # 每个用户最多监视数量
cat /proc/sys/fs/inotify/max_user_instances
sudo sysctl fs.inotify.max_user_watches=524288   # 增大，IDE 报 ENOSPC 时常用
```

每个 watch 约占用 1 KB 内核内存。监视大目录需要递归 watch 每个子目录。

## 流程

``` mermaid
flowchart LR
    A["应用 inotify_init 创建实例"] --> B["inotify_add_watch 订阅路径"]
    B --> C["内核文件操作触发事件"]
    C --> D["事件写入队列 read 读取"]
    D --> E["应用处理 同步 重载 构建"]
```

图中：应用通过文件描述符 `read` 阻塞等待事件，可配合 `epoll` 复用，见
[epoll](0401_Linux_Kernel_Network_epoll.md)。

## 局限

  - 不能监控网络文件系统（NFS）上其他客户端的修改。
  - 事件可能合并或丢失（队列溢出 `IN_Q_OVERFLOW`）。
  - 需要监视整个文件系统用 `fanotify`。

## Reference

  - `man 7
    inotify`、[inotify-tools](https://github.com/inotify-tools/inotify-tools)
