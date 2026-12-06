-----

| Title     | Linux Permission umaskLab                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:48:06Z`                               |
| Updated @ | `2026-12-06T02:48:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/493) |

-----

# umask 与默认权限实验

新建文件和目录的默认权限由**创建模式**与 **umask** 共同决定。本文用一组小实验建立直觉。权限位见 [权限位
rwx](0184_Linux_Permission.md)，命令见 [chmod chown
umask](0184_Linux_Permission.md)。

## 计算规则

| 对象 | 最大模式 | 公式             |
| -- | ---- | -------------- |
| 文件 | 666  | `666 & ~umask` |
| 目录 | 777  | `777 & ~umask` |

即**从最大权限里把 umask 里的位去掉**。文件默认不带执行位。

$$mode = base ,&, \\lnot umask$$

其中：

  - $mode$ 为最终权限；
  - $base$ 为文件的 666 或目录的 777；
  - $umask$ 为屏蔽位，如 022。

## 实验

``` bash
umask                  # 0022
umask 077; touch a; mkdir d; ls -ld a d    # -rw------- , drwx------
umask 002; touch b; mkdir e; ls -ld b e    # -rw-rw-r-- , drwxrwxr-x
umask 022; touch c; ls -l c                # -rw-r--r--
```

结果对照：

| umask | 文件  | 目录  | 场景         |
| ----- | --- | --- | ---------- |
| 022   | 644 | 755 | 默认，组和其他人只读 |
| 002   | 664 | 775 | 同组协作       |
| 077   | 600 | 700 | 私有数据       |
| 027   | 640 | 750 | 组可读，其他人无权  |

## 实验：setgid 目录配合 umask

``` bash
sudo mkdir /srv/team && sudo chgrp dev /srv/team
sudo chmod 2775 /srv/team          # setgid，新文件继承组 dev
umask 002
touch /srv/team/x; ls -l /srv/team/x   # 属组为 dev，组可写
```

`setgid` 见 [SUID SGID Sticky](0203_Linux_Permission_Special.md)。

## 永久设置

  - 用户级：`~/.bashrc` 或 `~/.profile` 里写 `umask 027`。
  - 系统级：`/etc/login.defs` 的 `UMASK`，或 PAM 的 `pam_umask`。
  - systemd 服务：unit 中 `UMask=0027`。

## 注意

  - umask 只对**新建**文件生效，不修改已有文件。
  - 程序可用 `open(path, flags, mode)` 指定更严的模式，不会比 umask 更宽。
  - 用 [ACL](0287_Security_ACL.md) 默认 ACL 时，ACL mask 会取代 umask。

## Reference

  - `man 2 umask`、`man umask`
