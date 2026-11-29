-----

| Title     | Linux Group                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:08:55Z`                               |
| Updated @ | `2026-11-29T16:08:55Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/205) |

-----

# 用户组

Linux 用 UID 标识用户、GID 标识组。用户组让你把权限授给"一类人"，而不是逐个用户设置。`id` 命令是查看身份最直接的工具。

## 基本概念

| 概念                        | 说明                                        |
| ------------------------- | ----------------------------------------- |
| UID                       | 用户 ID。root 为 0；系统账号通常 \< 1000；普通用户 ≥ 1000 |
| GID                       | 组 ID                                      |
| 主组（primary group）         | 用户创建文件时默认使用的属组，记录在 `/etc/passwd` 第 4 字段   |
| 附加组（supplementary groups） | 用户额外加入的组，用来获得更多权限，记录在 `/etc/group`        |
| 用户私有组                     | Ubuntu、Fedora 默认为每个用户创建同名同 ID 的主组         |

## 相关文件

| 文件             | 内容                         |
| -------------- | -------------------------- |
| `/etc/passwd`  | 用户名:x:UID:GID:注释:家目录:Shell |
| `/etc/shadow`  | 密码哈希（仅 root 可读）            |
| `/etc/group`   | 组名:x:GID:成员列表              |
| `/etc/gshadow` | 组密码与管理员                    |

``` bash
getent passwd alice          # 查询用户（含 LDAP 等来源）
getent group docker          # 查询组
grep alice /etc/group
```

## id 命令

``` bash
$ id
uid=1000(alice) gid=1000(alice) groups=1000(alice),27(sudo),999(docker)
id -u            # 只显示 UID
id -g            # 主组 GID
id -Gn           # 所有组名
id bob           # 查看其他用户
groups alice     # 简洁的组列表
whoami           # 当前有效用户名
```

输出说明：

  - `uid`：当前用户的 UID 与用户名。
  - `gid`：主组。
  - `groups`：所有所属组，含主组和附加组，权限检查时会使用全部这些组。

## 权限判定

文件访问时，内核按顺序判断：是否为属主 → 是否属于属组（主组或任一附加组） → 其他人，只取**第一个匹配**的那组权限。参见
[权限](0184_Linux_Permission.md)。

``` mermaid
flowchart TD
    A[访问文件] --> B{进程有效 UID 等于文件属主}
    B -->|是| C[使用属主权限]
    B -->|否| D{进程的任一组等于文件属组}
    D -->|是| E[使用属组权限]
    D -->|否| F[使用其他人权限]
```

图中：

  - 只会采用一个分支的权限：如果你是属主，即使"属组权限"更宽，也只看属主那一组。
  - 判断"属组"时会考虑用户的所有附加组，所以加入组是共享文件的主要手段。

## 管理组

``` bash
sudo groupadd dev                    # 创建组
sudo groupadd -g 2001 dev            # 指定 GID
sudo groupdel dev                    # 删除组
sudo groupmod -n newname dev         # 改名

sudo usermod -aG dev alice           # 把 alice 加入附加组 dev（-a 追加，千万别漏）
sudo usermod -g dev alice            # 修改主组
sudo gpasswd -d alice dev            # 把 alice 从 dev 中移出
sudo gpasswd -a alice dev            # 加入（同样可用）
sudo adduser alice dev               # Debian 系封装命令
```

**常见错误：`usermod -G dev alice` 缺少 `-a`，会把 alice 其他附加组全部替换掉**（例如丢掉 sudo
组）。

## 让组变更立即生效

组成员关系在**登录时**读取，所以加入新组后，已有会话不生效：

``` bash
newgrp dev        # 临时用新组开一个子 Shell
su - alice        # 或重新登录
```

## 常用的系统组

| 组                            | 用途                                                 |
| ---------------------------- | -------------------------------------------------- |
| `sudo` / `wheel`             | 可使用 sudo，见 [sudo 与 sudoers](0204_Tools_OS_sudo.md) |
| `docker`                     | 访问 Docker 守护进程（等同 root 权限，谨慎授予）                    |
| `adm`                        | 读取系统日志                                             |
| `video` / `audio` / `render` | 访问显卡、摄像头、声卡设备                                      |
| `dialout`                    | 访问串口                                               |
| `plugdev`                    | 访问可插拔设备                                            |

驱动和设备访问被拒绝时（如 `/dev/ttyUSB0 Permission denied`），先用 `ls -l`
查看设备所属组，再把用户加入该组。

## 相关文章

  - [用户管理](0104_Ubuntu_UserAdd.md)、[adduser](0069_Tools_OS_adduser.md)
  - [权限](0184_Linux_Permission.md)
  - [PAM 认证](0065_Security_PAM.md)
