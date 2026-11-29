-----

| Title     | Security ACL                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:31Z`                               |
| Updated @ | `2026-11-29T16:53:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/287) |

-----

# ACL

传统的 Unix 权限只有"属主 / 属组 / 其他人"三类，没法表达"让 alice 能读写、bob
只读、其余人不能访问"这类需求。**ACL（Access Control
List，访问控制列表）**在基本权限之外，允许给**任意指定的用户或组**单独设置权限。基础权限见
[权限](0184_Linux_Permission.md)。

## 为什么需要 ACL

| 需求                    | 传统权限          | ACL                         |
| --------------------- | ------------- | --------------------------- |
| 让多个无关用户分别拥有不同的权限      | 需要创建多个组，组合复杂  | 直接对每个用户设置                   |
| 让某个目录新建的文件自动继承权限      | 只能用 SGID 继承属组 | 默认 ACL（default ACL）继承用户/组权限 |
| 精细共享：项目目录给开发组读写、测试组只读 | 难以实现          | 容易                          |

## 启用与检查

现代 ext4、XFS、Btrfs 默认已启用 ACL。

``` bash
sudo apt install acl                       # 安装 getfacl / setfacl 工具
mount | grep -E ' / |/data'                # 查看挂载选项（旧系统可能需要 acl 选项）
sudo tune2fs -l /dev/sda2 | grep -i 'default mount options'    # 应包含 acl
ls -l file                                 # 带 ACL 的文件权限末尾有 + 号：-rw-rw-r--+
```

## getfacl 与 setfacl

``` bash
getfacl file                               # 查看 ACL
setfacl -m u:alice:rw file                 # 给用户 alice 读写权限（-m modify）
setfacl -m g:dev:rx dir                    # 给组 dev 读+执行
setfacl -m u:alice:rw,g:qa:r file          # 同时设置多项
setfacl -x u:alice file                    # 删除 alice 的条目
setfacl -b file                            # 清除全部扩展 ACL
setfacl -R -m u:alice:rwX dir              # 递归（大写 X：仅对目录和已有执行位的文件加 x）
getfacl -R dir > acl.bak                   # 备份 ACL
setfacl --restore=acl.bak                  # 恢复
```

`getfacl` 输出示例：

``` text
# file: report.txt
# owner: root
# group: staff
user::rw-
user:alice:rw-
user:bob:r--
group::r--
group:qa:r--
mask::rw-
other::---
```

| 条目               | 含义                                    |
| ---------------- | ------------------------------------- |
| `user::rw-`      | 文件属主的权限                               |
| `user:alice:rw-` | 命名用户 alice 的权限                        |
| `group::r--`     | 文件属组的权限                               |
| `group:qa:r--`   | 命名组 qa 的权限                            |
| `mask::rw-`      | **有效权限掩码**：命名用户、命名组和属组的权限都会与 mask 取交集 |
| `other::---`     | 其他人的权限                                |

## mask 的作用

``` mermaid
flowchart LR
    A["命名用户 alice: rwx"] --> M{"mask: r-x"}
    B["属组: rwx"] --> M
    C["命名组 qa: rw-"] --> M
    M --> D["有效权限 alice: r-x 属组: r-x qa: r--"]
```

图中：

  - mask 是命名用户、命名组和属组权限的**上限**；有效权限 = 条目权限 AND mask。
  - 对带 ACL 的文件执行 `chmod g=...` 时，修改的是 **mask** 而不是属组权限，这常常让人困惑：设置了 ACL
    的权限被 chmod "压低"了。
  - 关键结论：看有效权限时，`getfacl` 会在被 mask 限制的条目后面显示 `#effective:r-x`。

<!-- end list -->

``` bash
setfacl -m m::rwx file               # 显式设置 mask
```

## 默认 ACL：让新文件继承

在**目录**上设置 `default:` ACL，之后在该目录里新建的文件/子目录自动获得这些权限：

``` bash
setfacl -d -m u:alice:rwx /srv/project         # -d 设置默认 ACL
setfacl -d -m g:dev:rwx /srv/project
setfacl -m g:dev:rwx /srv/project              # 目录自身的权限也要设置
getfacl /srv/project
# default:user:alice:rwx
# default:group:dev:rwx
```

典型的团队共享目录配方：

``` bash
sudo mkdir /srv/project
sudo chgrp dev /srv/project
sudo chmod 2770 /srv/project                   # SGID，继承属组，见特殊权限文章
sudo setfacl -m g:qa:rx /srv/project           # 测试组只读
sudo setfacl -d -m g:dev:rwx /srv/project      # 新文件开发组可写
sudo setfacl -d -m g:qa:rx /srv/project        # 新文件测试组只读
```

SGID 见 [特殊权限](0203_Linux_Permission_Special.md)，用户与组见 [用户组与
id](0205_Linux_Group.md)。

## ACL 的判定顺序

``` mermaid
flowchart TD
    A[进程访问文件] --> B{"是属主 user::"}
    B -->|是| P1["使用属主权限（不受 mask 限制）"]
    B -->|否| C{"匹配命名用户 user:name:"}
    C -->|是| P2["权限 AND mask"]
    C -->|否| D{"属于属组或命名组"}
    D -->|是 任一匹配即可| P3["权限 AND mask"]
    D -->|否| P4["使用 other:: 权限"]
```

图中：

  - 判定从上到下，第一个匹配的类别决定结果：属主 → 命名用户 → 属组/命名组 → 其他人。
  - 属组与命名组：只要进程属于其中**任何一个**，且该组授予了所需权限就允许；都不满足才拒绝。
  - 属主权限和 other 权限不受 mask 影响。

## 与其他机制的配合

| 场景          | 注意                                                                     |
| ----------- | ---------------------------------------------------------------------- |
| `cp` / `mv` | `cp -a` 保留 ACL；`mv` 在同一文件系统保留；跨文件系统可能丢失                                |
| `tar`       | 需 `--acls` 选项才备份 ACL，见 [tar](0189_Tools_File_tar.md)                   |
| `rsync`     | `-A`（`--acls`）保留 ACL，见 [rsync](0044_Tools_Remote_rsync.md)             |
| NFS / Samba | 需要服务端和协议支持，Samba 可映射 Windows ACL，见 [Samba](0046_Tools_Remote_Samba.md) |
| 备份          | 使用 `getfacl -R` 另外保存，见 [tar 备份](0292_Linux_Backup_tar.md)              |
| `ls -l`     | 看到末尾 `+` 说明有 ACL，需要 `getfacl` 才能看全                                     |

## 与 SELinux/AppArmor、capabilities 的区别

ACL 属于**自主访问控制（DAC）**：由文件属主决定谁可访问；SELinux/AppArmor
是**强制访问控制（MAC）**，由系统策略强制执行，对 root 也适用，见
[SELinux 与 AppArmor](0288_Security_SELinux.md)。两者叠加生效，任意一个拒绝即拒绝。

## 常见问题

1.  **设置了 ACL 但用户仍无法访问**：检查 mask 是否限制了有效权限；目录的**每一级**父目录都需要 `x` 权限才能进入。
2.  **`setfacl: Operation not supported`**：文件系统未启用 ACL（旧系统挂载加 `acl`
    选项）或不支持（如 FAT）。
3.  **新文件没有继承 ACL**：没有设置 default ACL；或程序创建文件时显式指定了 mode，会与 mask 交互。
4.  **`chmod` 后权限变得奇怪**：chmod 修改了 mask；用 `setfacl -m m::rwx` 调回，或重新设置。
5.  **ACL 太多难以维护**：优先使用组管理，ACL 用于特例；文档化并用脚本统一管理。
6.  **复制到 U 盘后 ACL 丢了**：FAT/exFAT 不支持 ACL 与 Unix 权限。

## 相关文章

  - [权限](0184_Linux_Permission.md)、[特殊权限](0203_Linux_Permission_Special.md)
  - [Security 总览](0123_Security.md)
  - [用户管理](0104_Ubuntu_UserAdd.md)
  - [PAM 认证](0065_Security_PAM.md)
