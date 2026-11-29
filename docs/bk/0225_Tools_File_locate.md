-----

| Title     | Tools File locate                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:18:07Z`                               |
| Updated @ | `2026-11-29T16:18:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/225) |

-----

# locate

`locate` 通过**预先建好的文件名索引**查找文件，速度极快（毫秒级），适合"我记得有个叫 xxx 的文件，在哪？"这类问题。与
[find](0043_Tools_File_find.md) 实时遍历磁盘不同，locate
查的是索引，所以有两个特点：快，但可能不是最新的。

## 原理

``` mermaid
flowchart LR
    A[updatedb 定期扫描文件系统] --> B[(索引数据库 /var/lib/plocate/plocate.db)]
    C[locate pattern] --> B
    B --> D[返回匹配的路径]
```

图中：

  - `updatedb` 遍历文件系统，把所有路径写入数据库，通常由 systemd timer 或 cron **每天执行一次**。
  - `locate` 只读数据库，不触碰磁盘上的实际目录，所以不会看到刚创建的文件，也可能列出已被删除的文件。
  - 关键结论：新创建的文件先 `sudo updatedb` 再查；确认文件是否真实存在用 `-e`。

## 安装

``` bash
sudo apt install plocate            # 新系统推荐，更快更省内存
# 或 sudo apt install mlocate       # 旧版本
sudo dnf install plocate            # RedHat 系
sudo updatedb                       # 首次手动建立索引
```

## 常用选项

``` bash
locate nginx.conf                   # 路径中包含该字符串的所有文件
locate -i readme                    # 忽略大小写
locate -b '\passwd'                 # 只匹配文件名（basename），不匹配目录部分
locate -c '*.log'                   # 只显示匹配数量
locate -n 10 '*.conf'               # 最多 10 条
locate -e '*.pdf'                   # 只显示当前仍然存在的文件
locate -r '/home/.*\.py$'           # 使用正则表达式（POSIX 基本正则）
locate -0 '*.tmp' | xargs -0 ls -l  # 以 NUL 分隔输出，处理空格文件名
```

匹配规则：

  - 参数不含通配符时，等价于 `*pattern*`（路径中任意位置包含）。
  - 含 `* ? []` 时，要求匹配**整条路径**；因此查找所有 `.conf` 写 `locate '*.conf'`，记得加引号避免
    Shell 提前展开，见 [通配符与引号](0210_Tools_Shell_Glob.md)。

## updatedb 的配置

配置文件 `/etc/updatedb.conf`：

``` text
PRUNE_BIND_MOUNTS="yes"
PRUNEFS="NFS nfs nfs4 proc tmpfs sysfs devtmpfs"      # 不索引的文件系统类型
PRUNENAMES=".git .svn"                                # 不索引的名字
PRUNEPATHS="/tmp /var/spool /media /mnt"              # 不索引的路径
```

``` bash
sudo updatedb                           # 立即更新
systemctl list-timers | grep -i locate  # 查看定时更新任务，见 systemd timer
```

出于安全考虑，普通用户只能查到自己有权限访问的路径（mlocate/plocate 会检查权限）。

## locate 与 find 对比

| 项目     | locate             | find                |
| ------ | ------------------ | ------------------- |
| 速度     | 极快（查索引）            | 较慢（遍历磁盘）            |
| 实时性    | 取决于 updatedb（常为每日） | 实时                  |
| 条件     | 仅按文件名/路径           | 名称、大小、时间、权限、属主等     |
| 能否执行动作 | 否                  | 可 `-exec`、`-delete` |
| 适用     | 找"文件在哪"            | 精细筛选并批量处理           |

## 其他快速查找手段

| 工具                           | 用途                                                   |
| ---------------------------- | ---------------------------------------------------- |
| `which cmd` / `type -a cmd`  | 命令在 PATH 的位置，见 [环境变量与 PATH](0202_Tools_Shell_Env.md) |
| `whereis cmd`                | 命令的二进制、源码、手册位置                                       |
| `fd`（fd-find）                | 现代的 find 替代，默认忽略 .gitignore，速度快                      |
| `dpkg -S /path`              | 某文件由哪个包提供，见 [dpkg](0206_Tools_OS_dpkg.md)            |
| `find / -name x 2>/dev/null` | 实时全盘查找                                               |

## 常见问题

1.  **找不到刚创建的文件**：先 `sudo updatedb`。
2.  **列出了已删除的文件**：用 `locate -e`。
3.  **`locate: can not stat () /var/lib/mlocate/mlocate.db`**：数据库未建立，执行
    `sudo updatedb`。
4.  **想搜到被 PRUNE 的目录**：修改 `/etc/updatedb.conf` 后重新 `updatedb`，或直接用
    `find`。
5.  **结果太多**：使用 `-b` 只匹配文件名，或加 `-r` 用正则收紧。

## 相关文章

  - [find](0043_Tools_File_find.md)
  - [文件工具总览](0077_Tools_File.md)
  - [FHS](0199_Linux_FHS.md)
