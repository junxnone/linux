-----

| Title     | Linux Permission chattr                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:52Z`                               |
| Updated @ | `2026-12-06T02:47:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/491) |

-----

# chattr 与 lsattr

除了 rwx 权限位，ext2/3/4、xfs、btrfs 等文件系统还支持**文件属性**（attribute）。它们由 `chattr`
设置、`lsattr` 查看，可以做到"连 root 都不能删"。常用于保护关键配置和日志。权限基础见 [权限位
rwx](0184_Linux_Permission.md)。

## 常用属性

| 属性              | 含义                  | 典型用途                           |
| --------------- | ------------------- | ------------------------------ |
| `i` immutable   | 不可修改、删除、重命名、链接      | 保护 `/etc/passwd`、`resolv.conf` |
| `a` append only | 只能追加                | 保护日志                           |
| `A`             | 访问时不更新 atime        | 减少 IO                          |
| `c`             | 压缩（部分文件系统）          |                                |
| `d`             | dump 时忽略            |                                |
| `e`             | 使用 extents（ext4 默认） |                                |
| `C`             | 禁止写时复制（btrfs）       | 数据库、虚拟机镜像                      |
| `s` / `u`       | 安全删除 / 可恢复          | 多数文件系统未实现                      |

## 用法

``` bash
lsattr file                   # 查看
lsattr -d dir                 # 查看目录本身
sudo chattr +i /etc/resolv.conf   # 加上不可变
sudo chattr -i /etc/resolv.conf   # 取消
sudo chattr +a /var/log/app.log   # 仅追加
sudo chattr -R +i /srv/protected  # 递归
```

加 `i` 之后：

``` bash
$ sudo rm /etc/resolv.conf
rm: cannot remove '/etc/resolv.conf': Operation not permitted
```

## 排错线索

``` mermaid
flowchart TD
    A["Operation not permitted 但是 root"] --> B["lsattr 查看是否有 i 或 a"]
    B -->|有| C["chattr -i 或 -a"]
    B -->|无| D["检查 SELinux 只读挂载 capabilities"]
```

图中：root 仍报 `Operation not permitted` 时，先看文件属性；再看
[SELinux](0288_Security_SELinux.md) 或挂载选项。

## 注意

  - 需要 `CAP_LINUX_IMMUTABLE` 才能修改 `i`/`a`。
  - 安全加固常对 `/etc/shadow`、审计日志加 `a`，防止入侵后被篡改。
  - 备份还原时 `rsync -X`/`tar --xattrs` 并不一定带属性。
  - 与 [ACL](0287_Security_ACL.md) 不同：ACL 扩展"谁"的权限，attr 扩展"文件本身的行为"。

## Reference

  - `man chattr`、`man lsattr`
