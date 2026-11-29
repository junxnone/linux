-----

| Title     | Linux Permission Special                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:08:45Z`                               |
| Updated @ | `2026-11-29T16:08:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/203) |

-----

# 特殊权限

除了常规的 rwx，Linux
还有三个特殊权限位：**SUID、SGID、Sticky**。它们控制"以谁的身份运行"和"谁能删除文件"，用错会带来严重的安全风险。基础权限见
[权限](0184_Linux_Permission.md)。

## 三种特殊位

| 特殊位                | 数字值  | 符号表示           | 作用于文件             | 作用于目录                      |
| ------------------ | ---- | -------------- | ----------------- | -------------------------- |
| SUID（Set User ID）  | 4000 | 属主 x 位显示为 `s`  | 执行时以**文件属主**的身份运行 | 无效                         |
| SGID（Set Group ID） | 2000 | 属组 x 位显示为 `s`  | 执行时以**文件属组**的身份运行 | 新建的文件继承该目录的属组              |
| Sticky             | 1000 | 其他人 x 位显示为 `t` | 现代系统无效            | 目录内的文件只能被其属主（或目录属主、root）删除 |

表后说明：位置的完整数字模式是 4 位，如 `4755`；前一位就是特殊位之和。若对应位置本来没有 x，则显示为大写 `S` 或
`T`，通常表示配置有问题。

## SUID：以属主身份运行

经典例子 `passwd`：普通用户要修改自己的密码，需要写 root 才能写的 `/etc/shadow`，因此 `passwd` 带
SUID：

``` bash
$ ls -l /usr/bin/passwd
-rwsr-xr-x 1 root root 59976 ... /usr/bin/passwd
```

下图说明运行时身份的变化。

``` mermaid
sequenceDiagram
    participant U as 用户 alice
    participant P as passwd 进程
    participant F as /etc/shadow（仅 root 可写）
    U->>P: 执行 passwd
    Note over P: 真实 UID = alice<br/>有效 UID = root（因 SUID）
    P->>F: 以 root 的有效身份写入
    F-->>P: 允许
    P-->>U: 密码已修改
```

图中：

  - 进程有"真实 UID"（谁启动的）和"有效 UID"（按谁的权限检查）两个身份。
  - SUID 使有效 UID 变成文件属主（这里是 root），因此可以写 shadow。
  - 程序必须自己严格限制能做什么，否则等于把 root 权限交给了用户。

## SGID

  - 对**可执行文件**：以文件属组身份运行。
  - 对**目录**：目录内新建的文件和子目录属组自动变成该目录的属组，常用于团队共享目录：

<!-- end list -->

``` bash
sudo mkdir /srv/team
sudo chgrp dev /srv/team
sudo chmod 2775 /srv/team     # rwxrwsr-x，团队成员新建的文件自动属于 dev 组
```

## Sticky

`/tmp` 是所有人可写的目录，但你不能删别人的文件，原因就是 Sticky 位：

``` bash
$ ls -ld /tmp
drwxrwxrwt 20 root root 4096 ... /tmp
```

末尾的 `t` 即 Sticky。没有它，任何人对 `/tmp` 有写权限就能删除别人的文件。

## 设置与查看

``` bash
chmod u+s file          # 设置 SUID
chmod g+s dir           # 设置 SGID
chmod +t dir            # 设置 Sticky
chmod 4755 file         # 数字方式
chmod u-s,g-s file      # 清除

# 全盘查找带特殊位的文件（安全审计常用）
find / -xdev -perm -4000 -type f 2>/dev/null     # SUID
find / -xdev -perm -2000 -type f 2>/dev/null     # SGID
```

## 安全注意事项

1.  **脚本上的 SUID 被内核忽略**：解释型脚本带 SUID 在 Linux 上不生效（也不应使用），需要提权请用 `sudo`，见
    [sudo 与 sudoers](0204_Tools_OS_sudo.md)。
2.  **定期审计 SUID 文件**：新增的不明 SUID 程序（尤其在用户可写目录中）是常见的入侵痕迹。
3.  **挂载选项 `nosuid`**：对 `/tmp`、`/home`、U 盘等挂载点使用，使其中文件的 SUID 失效，见
    [系统加固](0290_Security_Hardening.md)。
4.  **最小权限**：能用 capabilities 精细授权的，就不要用 SUID root，见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。

## 相关文章

  - [权限](0184_Linux_Permission.md)
  - [PAM 认证](0065_Security_PAM.md)
  - [find](0043_Tools_File_find.md)
