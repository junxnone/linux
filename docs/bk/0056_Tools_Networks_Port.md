-----

| Title     | Tools Networks Port                                 |
| --------- | --------------------------------------------------- |
| Created @ | `2021-03-04T03:10:46Z`                              |
| Updated @ | `2026-12-01T07:55:03Z`                              |
| Labels    | \`\`                                                |
| Edit @    | [here](https://github.com/junxnone/linux/issues/56) |

-----

# 查看端口

端口是**传输层（TCP/UDP）用来区分同一台主机上不同服务的 16
位编号**（0–65535）。常见的需求有两类：**谁占用了这个端口**，以及**这台机器对外开放了哪些端口
/ 某个端口通不通**。

  - lsof
  - netstat
  - [nmap](./nmap)

## 端口范围

| 范围                    | 名称               | 说明                                                  |
| --------------------- | ---------------- | --------------------------------------------------- |
| 0–1023                | 知名端口（well-known） | 系统服务使用，绑定需要 root（如 22 ssh、53 DNS、80 HTTP、443 HTTPS） |
| 1024–49151            | 注册端口             | 应用程序注册使用（如 3306 MySQL、5432 PostgreSQL、6379 Redis）   |
| 32768–60999（Linux 默认） | 临时端口（ephemeral）  | 客户端发起连接时系统自动分配的源端口                                  |

表中三列：「范围」，「名称」，「说明」。Linux 的临时端口范围可以这样查看和修改：

``` bash
cat /proc/sys/net/ipv4/ip_local_port_range      # 如 32768 60999
sudo sysctl -w net.ipv4.ip_local_port_range="10000 65000"
```

大量短连接时临时端口可能耗尽，表现为 `Cannot assign requested address`。

## lsof

| UseCase | Command      |
| ------- | ------------ |
| 查看指定端口  | lsof -i:1200 |
| 查看使用的端口 | lsof -i      |

更多：

``` bash
sudo lsof -i :80                  # 谁在用 80 端口（输出里有 PID 和进程名）
sudo lsof -iTCP -sTCP:LISTEN -P -n  # 所有 TCP 监听端口，-P 不把端口翻译成服务名，-n 不解析主机名
sudo lsof -i -a -p 1234           # 某个进程打开的所有网络连接
```

## netstat

| UseCase | Command                        |
| ------- | ------------------------------ |
| 查看指定端口  | `sudo netstat -anp\|grep 6015` |

`netstat` 属于 `net-tools`，已被 `ss` 取代，新系统默认可能没有安装。常用选项：`-a` 所有、`-n`
数字显示、`-p` 显示进程、`-t` TCP、`-u` UDP、`-l` 仅监听。

## ss（推荐）

``` bash
sudo ss -tlnp                     # TCP 监听端口和进程
sudo ss -ulnp                     # UDP 监听
ss -tan state established         # 已建立的 TCP 连接
sudo ss -tlnp 'sport = :22'       # 过滤指定端口
```

`ss` 更快、信息更多，详见《[ss](/0266_Tools_Networks_ss)》《[ss
详解](/0328_Tools_Networks_ss_Detail)》。

## 其他方法

| 目的             | 命令                                        |
| -------------- | ----------------------------------------- |
| 看哪个进程占用端口      | `sudo fuser -v 8080/tcp`                  |
| 结束占用端口的进程      | `sudo fuser -k 8080/tcp`                  |
| 本机 TCP 端口是否能连通 | `nc -zv 127.0.0.1 8080`                   |
| 远程主机的端口是否开放    | `nc -zv host 22`、`nmap -p 22,80,443 host` |
| 扫描远程主机的开放端口    | `nmap host`、`nmap -p- host`（全端口，较慢）       |
| 看内核当前所有监听      | `cat /proc/net/tcp`（十六进制，一般用 ss 即可）       |

表中两列：「目的」，「命令」。注意：`nmap` 扫描他人主机可能违反使用规定，只扫描自己有权限的机器。

## 常见问题

  - **`Address already in use`**：端口被占用，用上面的方法找到占用进程；或者连接处于
    `TIME_WAIT`，服务端 socket 需要设置
    `SO_REUSEADDR`，见《[Socket](https://junxnone.github.io/xwiki/#/0109_Programing_Socket)》；
  - **监听在 127.0.0.1 而不是 0.0.0.0**：外部访问不到，看 `ss -tlnp` 的本地地址列；
  - **防火墙拦截**：端口在监听但外部连不上，检查《[防火墙](/0271_Tools_Networks_Firewall)》；
  - **`sudo` 才能看到进程名**：普通用户看不到其他用户进程的信息。

## Reference

  - [Linux
    查看端口占用情况](https://www.runoob.com/w3cnote/linux-check-port-usage.html)
  - [IANA
    端口号分配](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml)
