-----

| Title     | Linux Permission                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T15:50:12Z`                               |
| Updated @ | `2026-11-29T15:50:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/184) |

-----

# 权限

Linux 用"属主 / 属组 / 其他人"三类身份加"读 / 写 / 执行"三种权限控制对文件的访问。

## 查看权限

``` bash
$ ls -l /etc/passwd /usr/bin/ssh
-rw-r--r-- 1 root root 2917 Jan  1 10:00 /etc/passwd
-rwxr-xr-x 1 root root 1.2M Jan  1 10:00 /usr/bin/ssh
```

第一列 10 个字符的含义：

| 位置   | 含义                                                          | 示例    |
| ---- | ----------------------------------------------------------- | ----- |
| 1    | 文件类型：`-` 普通文件，`d` 目录，`l` 符号链接，`c`/`b` 字符/块设备，`s` 套接字，`p` 管道 | `-`   |
| 2–4  | 属主（user）权限                                                  | `rw-` |
| 5–7  | 属组（group）权限                                                 | `r--` |
| 8–10 | 其他人（other）权限                                                | `r--` |

表后说明：每组三位依次是 r（读）、w（写）、x（执行），`-` 表示没有该权限。

## rwx 对文件和目录的含义

| 权限    | 对普通文件  | 对目录                |
| ----- | ------ | ------------------ |
| r (4) | 读取内容   | 列出目录项（`ls`）        |
| w (2) | 修改内容   | 在目录中创建、删除、重命名条目    |
| x (1) | 作为程序执行 | 进入目录（`cd`）、访问其中的文件 |

表后说明：括号内是数字模式的权重。**删除文件取决于所在目录的 w 权限，不是文件本身**；没有目录的 x 权限，即使对文件有 r 也无法读取。

## 数字模式

三组权限各自求和得到 3 位八进制数：

$$ \\text{mode} = 100 \\cdot (r\_u\\cdot4 + w\_u\\cdot2 + x\_u) + 10
\\cdot (r\_g\\cdot4 + w\_g\\cdot2 + x\_g) + (r\_o\\cdot4 + w\_o\\cdot2 +
x\_o) $$

其中：

  - $r\_u, w\_u, x\_u$：属主是否拥有读/写/执行，取值 0 或 1
  - $r\_g, w\_g, x\_g$：属组的对应权限
  - $r\_o, w\_o, x\_o$：其他人的对应权限
  - 例：`rwxr-xr-x` = 7、5、5，即 `755`；`rw-r--r--` 即 `644`

## chmod

``` bash
chmod 644 file          # 数字模式
chmod u+x script.sh     # 符号模式：给属主加执行
chmod g-w,o-rwx file    # 属组去写，其他人去全部
chmod a+r file          # a = all
chmod -R 755 dir        # 递归（注意文件与目录需要的权限不同）
chmod -R u=rwX,go=rX dir  # X：仅对目录或已有执行位的文件加 x
```

## chown 与 chgrp

``` bash
sudo chown alice file         # 改属主
sudo chown alice:dev file     # 同时改属主与属组
sudo chown -R :dev dir        # 只改属组
chgrp dev file                # 改属组（需为该组成员）
```

仅 root 可改变属主；普通用户只能把属组改为自己所在的组。

## umask

umask 决定新建文件的默认权限，从"最大权限"中**去掉** umask 位：

$$ \\text{perm} = \\text{base} ;&; \\sim\\text{umask} $$

其中：

  - $\\text{base}$：新建文件为 `666`，新建目录为 `777`
  - $\\text{umask}$：权限屏蔽掩码，默认 `022`（普通用户常见），表示去掉属组和其他人的写权限
  - $\\sim$：按位取反；$&$：按位与
  - 例：`umask 022` 时，新文件 `666 & ~022 = 644`，新目录 `777 & ~022 = 755`

<!-- end list -->

``` bash
umask          # 查看
umask 077      # 仅自己可访问（当前 Shell 有效）；永久生效写入 ~/.bashrc
```

## 常见坑

1.  **`chmod -R 777` 是危险习惯**：它给所有人写权限，并让普通文件变成可执行；应定位具体缺什么权限。
2.  **ssh 拒绝密钥**：`~/.ssh` 必须是 `700`，私钥 `600`，否则 sshd/ssh 会忽略（见 [ssh
    问题](0132_Ubuntu_Issues_sshd.md)）。
3.  **脚本没有执行权限**：`Permission denied` 时先 `ls -l`，再 `chmod +x`；挂载为
    `noexec` 的分区上即使有 x 也无法执行。
4.  **目录有 r 无 x**：能 `ls` 看到名字但无法访问内容。
5.  **特殊权限位**（SUID/SGID/Sticky）与 ACL 不在本文范围，后续文章单独介绍。

## 相关文章

  - [用户管理](0104_Ubuntu_UserAdd.md)、[adduser](0069_Tools_OS_adduser.md)
  - [PAM 认证](0065_Security_PAM.md)
  - [ls](0023_Tools_File_ls.md)
