-----

| Title     | Security auditd                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:51Z`                               |
| Updated @ | `2026-11-29T16:53:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/291) |

-----

# auditd

Linux 审计系统（Linux
Audit）在**内核层面**记录安全相关事件：谁在什么时候访问了哪个文件、执行了什么命令、修改了哪些系统配置、发起了哪些系统调用。日志由用户态守护进程
**auditd** 写入
`/var/log/audit/audit.log`。合规（PCI-DSS、等保、CIS）和入侵事后调查都会用到它。与
[rsyslog](0275_Tools_OS_rsyslog.md)/[journalctl](0257_Tools_OS_journalctl.md)
的区别：普通日志由应用主动写出，审计日志由内核在**系统调用层**强制记录，应用无法绕过。

## 架构

``` mermaid
flowchart LR
    A["进程执行系统调用 open / execve / chmod ..."] --> K["内核审计子系统 按规则匹配"]
    K -->|"通过 netlink"| D["auditd 守护进程"]
    D --> L["/var/log/audit/audit.log"]
    L --> T["ausearch 搜索 aureport 报表"]
    D -.-> P["audispd 插件：转发到远程"]
```

图中：

  - 内核审计子系统根据**规则**判断某次系统调用是否要记录，命中后通过 netlink 发给 auditd。
  - auditd 负责写文件、轮转，也可通过插件把事件转发到集中日志服务器。
  - 用 `ausearch` 查询原始记录，`aureport` 生成汇总报表。
  - 关键结论：**规则决定记录什么**，规则太宽会产生海量日志并拖慢系统，要有针对性。

## 安装与服务

``` bash
sudo apt install auditd audispd-plugins      # Debian/Ubuntu（RedHat 系预装）
sudo systemctl enable --now auditd           # 见 systemctl 文章
sudo auditctl -s                             # 审计子系统状态
sudo auditctl -l                             # 当前加载的规则
```

配置：`/etc/audit/auditd.conf`（日志大小、轮转、满盘动作）、`/etc/audit/rules.d/*.rules`（规则，用
`augenrules --load` 载入）。

## 规则

### 文件/目录监视（watch）

``` bash
sudo auditctl -w /etc/passwd -p wa -k identity       # 监视写入(w)和属性变更(a)
sudo auditctl -w /etc/ssh/sshd_config -p wa -k sshd
sudo auditctl -w /etc/sudoers -p wa -k sudoers
sudo auditctl -w /var/log/audit/ -p wa -k audit-log
```

| 参数           | 含义                   |
| ------------ | -------------------- |
| `-w PATH`    | 监视的文件或目录             |
| `-p r/w/x/a` | 要记录的访问类型：读、写、执行、属性变更 |
| `-k KEY`     | 给规则起一个**键**（标签），便于搜索 |

### 系统调用规则

``` bash
# 记录所有 execve（命令执行）
sudo auditctl -a always,exit -F arch=b64 -S execve -k exec
# 记录删除文件的操作，仅限真实用户（auid>=1000，排除未设置的 4294967295）
sudo auditctl -a always,exit -F arch=b64 -S unlink,unlinkat,rename -F auid>=1000 -F auid!=4294967295 -k delete
# 记录修改时间、主机名等
sudo auditctl -a always,exit -F arch=b64 -S adjtimex,settimeofday,sethostname -k system-config
```

其中：

  - `-a always,exit`：在系统调用**退出时**总是记录。
  - `-F arch=b64`：只匹配 64 位调用（32 位另需 `b32` 规则）。
  - `-S`：系统调用名。
  - `-F auid>=1000`：`auid`（audit uid，登录 UID）是**用户最初登录时的 UID**，即使之后
    `su`/`sudo` 到 root 也保持不变，这是审计"谁干的"的关键。
  - `-k`：规则标签。

### 持久化规则

`/etc/audit/rules.d/99-custom.rules`：

``` text
-D
-b 8192
-f 1
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k sudoers
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=4294967295 -k exec
-e 2            # 锁定规则（需要重启才能改变，生产环境按需使用）
```

``` bash
sudo augenrules --load                       # 生成并加载
sudo auditctl -l
```

## 查询日志

原始日志格式：

``` text
type=SYSCALL msg=audit(1732900000.123:456): arch=c000003e syscall=257 success=yes exit=3 a0=... auid=1000 uid=0 gid=0 comm="vim" exe="/usr/bin/vim" key="identity"
type=PATH msg=audit(1732900000.123:456): item=0 name="/etc/passwd" ...
```

| 字段                  | 含义                                                             |
| ------------------- | -------------------------------------------------------------- |
| `type`              | 记录类型：`SYSCALL`、`PATH`、`EXECVE`、`USER_LOGIN`、`AVC`（SELinux 拒绝）等 |
| `msg=audit(时间戳:序号)` | 事件时间与序列号；同一事件的多条记录共用序号                                         |
| `auid`              | 原始登录用户                                                         |
| `uid`               | 执行时的有效用户（可能是 root）                                             |
| `comm` / `exe`      | 命令名 / 可执行文件路径                                                  |
| `key`               | 匹配的规则标签                                                        |
| `success`           | 是否成功                                                           |

``` bash
sudo ausearch -k identity                    # 按键搜索
sudo ausearch -k identity -i                 # -i 解释数字为名称（用户名、系统调用名）
sudo ausearch -f /etc/passwd -ts today
sudo ausearch -ua alice -ts yesterday -te today
sudo ausearch -m USER_LOGIN --success no     # 登录失败
sudo ausearch -m avc -ts recent              # SELinux 拒绝，见 SELinux 文章
sudo aureport --summary                      # 汇总报告
sudo aureport -au                            # 认证报告
sudo aureport -x --summary                   # 各可执行文件的事件数
sudo aureport -f -i --failed                 # 失败的文件访问
```

时间参数：`-ts`（start）`-te`（end），可写 `today`、`yesterday`、`recent`（过去 10
分钟）、`this-week`、`09:00:00`。

## 典型使用场景

``` mermaid
flowchart TD
    A["事件：配置文件被改动，不知道是谁"] --> B["事先监视：auditctl -w 文件 -p wa -k 键"]
    B --> C["发生变动后 ausearch -k 键 -i"]
    C --> D["从 auid 得知登录用户 从 exe 和 comm 得知所用工具 从时间对照登录记录"]
    D --> E["结合 last / journalctl 还原现场"]
```

图中：

  - 审计必须**事先配置**：没有规则，就不会有记录。
  - 找到记录后，`auid` 能回答"是谁"，`exe`/`comm` 回答"用什么做的"，时间戳用于对照 [last 与
    lastb](0278_Tools_OS_last.md) 与
    [journalctl](0257_Tools_OS_journalctl.md) 还原完整经过。

## 与合规基线

常见基线（CIS、STIG）要求审计的内容：

| 类别      | 例子                                                      |
| ------- | ------------------------------------------------------- |
| 身份与认证文件 | `/etc/passwd`、`/etc/shadow`、`/etc/group`、`/etc/sudoers` |
| 登录与会话   | 登录/注销、`/var/log/lastlog`、`/var/run/utmp`                |
| 时间与系统配置 | 修改时间、主机名、网络配置、内核模块加载（`init_module`、`delete_module`）     |
| 特权命令    | `sudo`、`su`、`mount`、setuid 程序执行                         |
| 文件删除    | `unlink`、`rename`                                       |
| 访问失败    | `EACCES`、`EPERM` 失败的文件访问                                |

示例规则集可在 `/usr/share/audit/sample-rules/` 或
`/usr/share/doc/auditd/examples/` 找到，据此调整。

## 日志管理

`/etc/audit/auditd.conf` 关键项：

``` ini
max_log_file = 50                 # 单个日志文件大小（MB）
num_logs = 10                     # 保留文件数
max_log_file_action = ROTATE      # 到达大小后的动作
space_left_action = email         # 磁盘空间不足时的动作
admin_space_left_action = halt    # 极端情况下停机（谨慎，会影响业务）
disk_full_action = SUSPEND
```

审计日志增长很快，需要监控磁盘，见 [du df](0226_Tools_File_DiskUsage.md)；集中转发到远程，见
[rsyslog](0275_Tools_OS_rsyslog.md)。

## 性能注意

  - `execve` 或 `open` 的**全局**规则在繁忙系统会产生大量日志，加 `-F auid>=1000` 限制到真实用户、加
    `-F exit=-EACCES` 限制到失败事件。
  - 规则越多、`-b`（缓冲区）越小，越可能出现事件丢失（`lost` 计数），查看 `auditctl -s`。
  - 对容器环境，可用 `-F cgroup=` 或在宿主机审计。

## 常见问题

1.  **日志里全是数字**：`ausearch -i` 或 `aureport -i`。
2.  **规则重启后消失**：`auditctl` 添加的规则是临时的，需写入 `/etc/audit/rules.d/` 并
    `augenrules --load`。
3.  **`-e 2` 锁定后无法修改规则**：只能重启；调试阶段不要启用。
4.  **auditd 无法用 systemctl restart**：由于内核审计的特殊性，部分发行版要求用 `service auditd
    restart` 或 `augenrules` 方式。
5.  **磁盘被审计日志写满**：调整 `max_log_file`、`num_logs`，缩小规则范围。
6.  **看不到 SELinux 的 AVC 拒绝**：确认 auditd 运行；AVC 事件在审计日志中。
7.  **与 `snoopy`、`sysmon for Linux`**：可作为命令记录的补充或替代，但内核审计更不易绕过。

## 相关文章

  - [Security 总览](0123_Security.md)
  - [系统加固](0290_Security_Hardening.md)
  - [SELinux 与 AppArmor](0288_Security_SELinux.md)
  - [系统 log](0127_Tools_OS_log.md)
