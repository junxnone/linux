-----

| Title     | Linux User LockDelete                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:48:34Z`                               |
| Updated @ | `2026-12-06T02:48:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/497) |

-----

# 锁定与删除用户

员工离职或账号被盗时，需要**先锁定、后审计、再删除**。直接 `userdel -r` 可能丢失数据，还会留下孤儿文件和进程。

## 锁定方式

| 方式       | 命令                                   | 效果                       |
| -------- | ------------------------------------ | ------------------------ |
| 锁密码      | `passwd -l alice`                    | shadow 哈希前加 `!`，但密钥登录仍可用 |
| 设置过期     | `chage -E 0 alice`                   | 账号过期，所有认证方式都拒绝           |
| 禁用 Shell | `usermod -s /usr/sbin/nologin alice` | 不能交互登录                   |
| 全面禁用     | 上述组合 + 删除 `~/.ssh/authorized_keys`   | 彻底                       |

``` bash
sudo usermod -L -e 1 -s /usr/sbin/nologin alice
sudo pkill -KILL -u alice          # 结束其进程
sudo passwd -S alice               # 状态：L 表示锁定
```

> 仅 `passwd -l` 无法阻止 ssh 公钥登录，因为 sshd 在密码之前就验证了密钥。

## 删除流程

``` mermaid
flowchart TD
    A["锁定账号"] --> B["终止进程 loginctl terminate-user"]
    B --> C["备份家目录与邮件"]
    C --> D["查找该用户的其他文件 find -user"]
    D --> E["转移或删除 crontab at 任务"]
    E --> F["userdel -r 删除"]
```

图中：先隔离，再保留证据与数据，最后清理；`find` 一步避免日后出现只有数字 UID 的"孤儿文件"。

## 命令

``` bash
sudo tar czf /backup/alice-home.tgz /home/alice
sudo find / -xdev -user alice 2>/dev/null     # 属于该用户的所有文件
sudo crontab -r -u alice
sudo userdel -r alice                          # 删除用户与家目录
sudo userdel -f alice                          # 强制，即使在线（谨慎）
sudo deluser --remove-home alice               # Debian 系
sudo groupdel dev                              # 删除空组
```

## 数据转交

``` bash
sudo chown -R bob:bob /home/alice/project
sudo find /srv -xdev -user 1001 -exec chown bob {} +   # 用 UID 找孤儿文件
```

## 注意

  - 保留 UID 不复用，防止新用户继承旧文件权限。
  - 检查 `sudoers`、`authorized_keys`、系统服务中是否引用该账号。
  - 合规场景保留账号日志，见 [last 与 lastb](0278_Tools_OS_last.md)。

## Reference

  - `man userdel`、`man usermod`
