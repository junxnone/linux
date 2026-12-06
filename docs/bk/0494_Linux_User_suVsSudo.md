-----

| Title     | Linux User suVsSudo                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:48:13Z`                               |
| Updated @ | `2026-12-06T02:48:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/494) |

-----

# su 与 sudo 的区别

`su`（substitute user）切换到另一个用户，`sudo` 以另一个用户（默认
root）的身份执行单条命令。二者都用于提权，但**认证对象、审计与权限粒度**不同。sudo
配置见 [sudo 与 sudoers](0204_Tools_OS_sudo.md)。

## 对比

| 项目        | su              | sudo               |
| --------- | --------------- | ------------------ |
| 认证密码      | 目标用户的密码（如 root） | 当前用户自己的密码          |
| 权限粒度      | 整个会话变成目标用户      | 按命令、用户、主机细粒度授权     |
| 审计        | 只记录 su 本身       | 每条命令写日志 `auth.log` |
| root 密码   | 必须共享            | 不需要共享              |
| 配置        | PAM `su`        | `/etc/sudoers`     |
| Ubuntu 默认 | root 无密码，su 不可用 | 默认方式               |

## 用法

``` bash
su                 # 切到 root，保留当前环境
su -               # 登录式切换，加载目标用户环境（推荐）
su - alice         # 切到 alice
su -c 'ls /root'   # 执行一条命令
sudo ls /root
sudo -i            # 以 root 登录 Shell，类似 su -
sudo -u alice cmd  # 以 alice 执行
sudo -l            # 列出自己的 sudo 权限
```

`su` 与 `su -` 的区别在于是否重置环境变量、`HOME` 与当前目录。

## 流程

``` mermaid
flowchart LR
    A["su root"] --> B["输入 root 密码"] --> C["进入 root 会话"]
    D["sudo cmd"] --> E["检查 sudoers 授权"] --> F["输入自己的密码"] --> G["以 root 执行这一条 命令并记录"]
```

图中：su 以"身份"为单位，sudo 以"命令授权"为单位，这就是 sudo 更安全的原因。

## 实践建议

  - 日常使用 `sudo`，不要共享 root 密码。
  - 限制 `su`：在 `/etc/pam.d/su` 启用 `pam_wheel.so use_uid`，仅 wheel/sudo
    组成员可以 su。
  - 用 `visudo` 编辑 sudoers，避免语法错误导致无法提权。
  - 查看谁执行了什么：`sudo journalctl _COMM=sudo`。

## Reference

  - `man su`、`man sudo`
