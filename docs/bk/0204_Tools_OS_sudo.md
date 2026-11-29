-----

| Title     | Tools OS sudo                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:08:50Z`                               |
| Updated @ | `2026-11-29T16:08:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/204) |

-----

# sudo

`sudo`（superuser do）让授权的普通用户以 root 或其他用户的身份执行单条命令，并记录日志。它取代了直接使用 root
登录，是 Linux 日常提权的标准方式。

## 基本用法

``` bash
sudo apt update              # 以 root 身份执行
sudo -u postgres psql        # 以指定用户执行
sudo -i                      # 登录式 root shell（加载 root 环境）
sudo -s                      # 以 root 运行 shell，保持当前环境
sudo -l                      # 列出当前用户可执行的 sudo 命令
sudo -k                      # 清除密码缓存时间戳
sudo !!                      # 用 sudo 重新执行上一条命令（bash）
```

首次使用 sudo 需要输入**自己的密码**（不是 root 密码），之后一段时间内（默认 15 分钟）无需再输入。

## 谁能使用 sudo

  - Debian/Ubuntu：加入 `sudo` 组；RedHat 系：加入 `wheel` 组。

<!-- end list -->

``` bash
sudo usermod -aG sudo alice      # Debian 系
sudo usermod -aG wheel alice     # RedHat 系
id alice                         # 验证
```

用户创建和管理参考 [用户管理](0104_Ubuntu_UserAdd.md)。

## /etc/sudoers 配置

主配置文件是 `/etc/sudoers`，**必须用 `visudo` 编辑**（保存时检查语法，避免写错导致无法提权）；推荐在
`/etc/sudoers.d/` 下为每项授权单独建文件。

``` bash
sudo visudo                       # 编辑主文件
sudo visudo -f /etc/sudoers.d/dev # 编辑片段文件
```

规则格式：

``` text
user    host=(runas_user:runas_group)   [options]   commands
```

其中：

  - `user`：用户名，或 `%group` 表示用户组。
  - `host`：规则适用的主机，常写 `ALL`。
  - `(runas_user:runas_group)`：可以切换成的身份，`(ALL)` 表示任意用户。
  - `options`：如 `NOPASSWD:` 表示不需要输入密码。
  - `commands`：允许执行的命令，须写绝对路径，`ALL` 表示全部。

示例：

``` text
alice   ALL=(ALL:ALL) ALL                       # 完全权限（需密码）
%dev    ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
bob     ALL=(root) /usr/bin/apt update, /usr/bin/apt upgrade
Defaults timestamp_timeout=5                    # 密码缓存 5 分钟
Defaults logfile="/var/log/sudo.log"
```

## 授权流程

``` mermaid
flowchart TD
    A[用户执行 sudo cmd] --> B{在 sudoers 中有匹配规则}
    B -->|否| X[拒绝并记录日志]
    B -->|是| C{需要密码且缓存已过期}
    C -->|是| D[验证用户自己的密码]
    C -->|否| E
    D -->|失败| X
    D -->|成功| E[以目标身份执行命令]
    E --> F[记录到日志 auth.log 或 journal]
```

图中：

  - sudo 先在 sudoers 里匹配用户、主机、目标身份和命令，任何一项不匹配都会拒绝。
  - 通过后再根据 `NOPASSWD` 与缓存时间决定是否要输入密码。
  - 无论成功与否，都会写入日志，便于审计（Debian 系在 `/var/log/auth.log`，或用 `journalctl
    _COMM=sudo`，见 [系统 log](0127_Tools_OS_log.md)）。

## 最佳实践

1.  **最小授权**：只给必要的命令，而不是 `ALL`；避免给 `vim`、`less`、`find` 这类可以 shell 逃逸的命令。
2.  **慎用 NOPASSWD**：只用于自动化账号和受限命令。
3.  **用 `sudoedit`（`sudo -e`）修改受保护文件**：以普通用户的编辑器编辑副本，比 `sudo vim` 更安全。
4.  **通配符危险**：`/usr/bin/cp *` 之类的规则很容易被绕过。
5.  **脚本中使用绝对路径**，因为 sudo 会重置 `PATH`（`secure_path`）。

## 常见问题

1.  **`user is not in the sudoers file`**：该用户不在 sudo/wheel 组，也没有规则；用
    root 或恢复模式添加。忘记密码时的处理见 [忘记密码](0093_Ubuntu_ForgetPassword.md)。
2.  **`sudo: unable to resolve host`**：`/etc/hosts` 缺少主机名条目，把主机名加到
    `127.0.1.1` 一行。
3.  **重定向不生效**：`sudo echo x > /root/f` 中重定向由当前用户完成，用 `echo x | sudo tee
    /root/f`，见 [重定向](0183_Tools_Shell_Redirect.md)。
4.  **`sudo` 之后环境变量丢失**：默认会清理环境，使用 `sudo -E` 或在 sudoers 里设置 `env_keep`，见
    [环境变量与 PATH](0202_Tools_Shell_Env.md)。

## 相关文章

  - [权限](0184_Linux_Permission.md)、[特殊权限](0203_Linux_Permission_Special.md)
  - [用户组与 id](0205_Linux_Group.md)
  - [PAM 认证](0065_Security_PAM.md)
  - [adduser](0069_Tools_OS_adduser.md)
