-----

| Title     | Tools Misc expect                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:05:13Z`                               |
| Updated @ | `2026-12-06T03:05:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/554) |

-----

# expect

expect 用于**自动化交互式程序**：监视程序输出，匹配预期文本后自动发送输入。典型场景是自动输入 ssh/su/passwd
的密码、配置路由器交换机、自动化需要终端的安装向导。

## 基本脚本

``` tcl
#!/usr/bin/expect -f
set timeout 20
spawn ssh user@host
expect {
    "yes/no"      { send "yes\r"; exp_continue }
    "password:"   { send "$env(SSH_PASS)\r" }
}
expect "$ "
send "uptime\r"
expect "$ "
send "exit\r"
expect eof
```

| 命令                 | 含义                         |
| ------------------ | -------------------------- |
| `spawn cmd`        | 启动要控制的程序                   |
| `expect "pattern"` | 等待输出匹配（可用 glob 或 `-re` 正则） |
| `send "text\r"`    | 发送输入，`\r` 相当于回车            |
| `exp_continue`     | 继续匹配（不重置超时）                |
| `set timeout N`    | 超时秒数，-1 无限                 |
| `interact`         | 把控制权交还给用户                  |
| `expect eof`       | 等待程序结束                     |

## 一行用法

``` bash
sudo apt install expect
expect -c 'spawn passwd alice; expect "New password:"; send "pw\r"; expect "Retype"; send "pw\r"; expect eof'
```

## autoexpect

``` bash
autoexpect -f recorded.exp ./installer.sh      # 记录交互过程，生成 expect 脚本
```

## 工作原理

``` mermaid
flowchart LR
    A["expect 脚本"] --> B["spawn 创建 伪终端 PTY"]
    B --> C["目标程序以为在与用户交互"]
    C --> D["expect 读取输出 做模式匹配"]
    D --> E["send 写入输入"]
    E --> C
```

图中：expect 为目标程序分配一个**伪终端**，所以连 `ssh`、`passwd` 这类拒绝从管道读取密码的程序也能被控制。

## 更好的替代

| 需求         | 更推荐                                                            |
| ---------- | -------------------------------------------------------------- |
| ssh 登录免交互  | 密钥认证，见 [ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md)；批量用 Ansible |
| 密码登录一次性任务  | `sshpass`（同样不安全）                                               |
| Python 自动化 | `pexpect` 库                                                    |
| 软件安装       | 使用其静默参数（`-y`、`--unattended`）或应答文件                              |

## 注意

  - 不要把明文密码写入脚本，使用环境变量或受限权限文件。
  - 匹配模式要足够具体，避免因误匹配而发送错位。
  - 设置合理的 `timeout`，避免脚本永远卡住。

## Reference

  - [Expect 官网](https://core.tcl-lang.org/expect/index)
  - 《Exploring Expect》
