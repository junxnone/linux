-----

| Title     | Linux User Shadow                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:48:20Z`                               |
| Updated @ | `2026-12-06T02:48:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/495) |

-----

# passwd 与 shadow 文件

Linux 用户信息保存在 `/etc/passwd`、`/etc/shadow` 和 `/etc/group`。passwd
公开可读，密码哈希被拆到只有 root 可读的 shadow，防止被离线破解。用户管理命令见
[用户管理](0104_Ubuntu_UserAdd.md) 与
[adduser](0069_Tools_OS_adduser.md)。

## /etc/passwd

每行 7 个字段，以冒号分隔：

``` text
alice:x:1001:1001:Alice,,,:/home/alice:/bin/bash
```

| 字段         | 含义                         |
| ---------- | -------------------------- |
| 1 用户名      | alice                      |
| 2 密码占位     | `x` 表示密码在 shadow           |
| 3 UID      | 0 为 root，普通用户通常 ≥1000      |
| 4 GID      | 主组                         |
| 5 GECOS    | 全名等备注                      |
| 6 家目录      | `/home/alice`              |
| 7 登录 Shell | `/usr/sbin/nologin` 表示禁止登录 |

## /etc/shadow

每行 9 个字段：

``` text
alice:$y$j9T$salt$hash:19800:0:99999:7:::
```

| 字段       | 含义                                     |
| -------- | -------------------------------------- |
| 1 用户名    |                                        |
| 2 密码哈希   | `$id$salt$hash`；以 `!` 或 `*` 开头表示锁定/无密码 |
| 3 最后修改日期 | 自 1970-01-01 起的天数                      |
| 4 最短使用天数 | 0 表示无限制                                |
| 5 最长使用天数 | 99999 表示不过期                            |
| 6 提前警告天数 | 过期前几天提醒                                |
| 7 不活动天数  | 过期后多少天锁定                               |
| 8 失效日期   | 帐户过期日期                                 |
| 9 保留     |                                        |

## 哈希算法标识

| 标识    | 算法             |
| ----- | -------------- |
| `$1$` | MD5（不安全）       |
| `$5$` | SHA-256        |
| `$6$` | SHA-512        |
| `$y$` | yescrypt（新版默认） |

``` mermaid
flowchart LR
    A["登录输入密码"] --> B["PAM 读取 shadow"]
    B --> C["用相同 salt 与算法计算哈希"]
    C --> D{"与存储哈希一致"}
    D -->|是| E["登录成功"]
    D -->|否| F["拒绝"]
```

图中：系统从不保存明文密码，只比较哈希；认证流程见 [PAM 认证](0065_Security_PAM.md)。

## 常用操作

``` bash
sudo passwd alice            # 修改密码
sudo passwd -l alice         # 锁定
sudo vipw / sudo vipw -s     # 安全编辑 passwd / shadow
sudo pwck                    # 检查一致性
getent passwd alice          # 包含 LDAP 等来源
openssl passwd -6 'pw'       # 生成 SHA-512 哈希
```

忘记 root 密码的处理见 [忘记密码](0093_Ubuntu_ForgetPassword.md)。

## Reference

  - `man 5 passwd`、`man 5 shadow`
