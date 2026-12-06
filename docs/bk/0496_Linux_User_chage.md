-----

| Title     | Linux User chage                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:48:27Z`                               |
| Updated @ | `2026-12-06T02:48:27Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/496) |

-----

# 密码策略与 chage

企业环境要求密码**定期更换、复杂度达标、错误次数受限**。Linux 通过
`chage`（密码有效期）、`/etc/login.defs`、PAM
模块（`pam_pwquality`、`pam_faillock`）实现。字段含义见 [passwd 与 shadow
文件](0495_Linux_User_Shadow.md)。

## chage：密码老化

``` bash
sudo chage -l alice              # 查看策略
sudo chage -M 90 -m 1 -W 7 alice # 最长 90 天，最短 1 天，提前 7 天警告
sudo chage -d 0 alice            # 强制下次登录改密码
sudo chage -E 2026-12-31 alice   # 帐户过期日
sudo chage -I 14 alice           # 过期后 14 天锁定
```

| 选项   | 含义     | shadow 字段 |
| ---- | ------ | --------- |
| `-m` | 最短使用天数 | 4         |
| `-M` | 最长使用天数 | 5         |
| `-W` | 警告天数   | 6         |
| `-I` | 不活动天数  | 7         |
| `-E` | 帐户过期日期 | 8         |
| `-d` | 最后修改日  | 3         |

新建用户的默认值在
`/etc/login.defs`：`PASS_MAX_DAYS`、`PASS_MIN_DAYS`、`PASS_WARN_AGE`。

## 复杂度：pam\_pwquality

编辑 `/etc/security/pwquality.conf`：

``` text
minlen = 12
minclass = 3
maxrepeat = 3
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1
retry = 3
```

负数表示"至少需要多少个该类字符"。

## 登录失败锁定：pam\_faillock

``` text
# /etc/security/faillock.conf
deny = 5
unlock_time = 600
fail_interval = 900
```

``` bash
faillock --user alice          # 查看失败次数
sudo faillock --user alice --reset
```

## 策略生效流程

``` mermaid
flowchart TD
    A["用户修改密码 passwd"] --> B["PAM password 阶段 pwquality 检查复杂度"]
    B --> C["写入 shadow 并记录日期"]
    D["用户登录"] --> E["PAM account 阶段 检查是否过期 faillock 是否锁定"]
```

图中：改密码走 PAM 的 password 栈，登录走 auth 与 account 栈，见 [PAM
认证](0065_Security_PAM.md)。

## 提示

  - 现代指南（NIST 800-63B）倾向于**长度优先、不强制定期更换**，可结合多因素认证。
  - 对服务账号设置 `chage -M -1` 避免意外过期。

## Reference

  - `man chage`、`man pwquality.conf`
