-----

| Title     | Linux Permission Troubleshooting                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:59Z`                               |
| Updated @ | `2026-12-06T02:47:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/492) |

-----

# 权限排错思路

`Permission denied`
是最常见的错误之一，但根因可能是权限位、目录搜索权限、ACL、SELinux、挂载选项或容器限制。按固定顺序排查最快。基础见
[权限位 rwx](0184_Linux_Permission.md)。

## 排查流程

``` mermaid
flowchart TD
    A["Permission denied"] --> B["id 看当前用户与组"]
    B --> C["namei -l 路径 逐级检查 x 权限"]
    C --> D["ls -l 看文件 属主 属组 权限位"]
    D --> E["getfacl 看 ACL"]
    E --> F["lsattr 看 i a 属性"]
    F --> G["mount 看 ro noexec nosuid"]
    G --> H["SELinux AppArmor 日志"]
    H --> I["容器 用户命名空间 capabilities"]
```

图中：从内到外，先排除最简单的用户/权限位问题，再检查扩展机制；每步都用对应命令确认。

## 逐步命令

``` bash
id                              # uid gid 附加组
namei -l /var/www/html/index.html   # 逐级显示权限
ls -ld /var/www /var/www/html
getfacl file
lsattr file
findmnt -T /path                # 所在挂载点与选项
sudo -u www-data test -r file && echo ok   # 以目标用户测试
sudo ausearch -m avc -ts recent # SELinux 拒绝
sudo journalctl -k | grep -i apparmor
```

## 常见根因

| 现象             | 根因                   | 解决                                          |
| -------------- | -------------------- | ------------------------------------------- |
| 能 `ls` 不能 `cd` | 目录缺 `x`              | `chmod +x dir`                              |
| 新加入组仍无权限       | 会话没刷新                | 重新登录或 `newgrp`                              |
| 脚本无法执行         | 无 `x` 或 `noexec` 挂载  | `chmod +x`；换挂载点                             |
| root 也不能改      | `chattr +i` / 只读挂载   | 见 [chattr](0491_Linux_Permission_chattr.md) |
| 服务读不到文件        | SELinux 上下文          | `restorecon -Rv`                            |
| NFS 上权限异常      | root\_squash、uid 不一致 | 统一 uid                                      |
| 容器内无权限         | 用户映射或 volume 属主      | `--user`、`chown`                            |

表中现象为排错时的入口症状，根因为最常见原因。

## 修复原则

  - 最小权限，避免 `chmod 777`。
  - 用组共享，而非放宽 `other`；用 setgid 目录继承组。
  - 修改后用目标用户验证，而不是 root。

## Reference

  - `man namei`、`man 5 acl`
