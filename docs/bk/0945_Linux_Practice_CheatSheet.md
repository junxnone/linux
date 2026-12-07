-----

| Title     | Linux Practice CheatSheet                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:08Z`                               |
| Updated @ | `2026-12-07T04:00:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/945) |

-----

# 命令速查表

按任务分类的常用命令一页纸，方便快速检索。

## 系统与资源

| 目的    | 命令                                                                       |
| ----- | ------------------------------------------------------------------------ |
| 系统信息  | `uname -a`、`cat /etc/os-release`、`hostnamectl`、`lscpu`、`free -h`、`lsblk` |
| 进程    | \`ps aux --sort=-%mem                                                    |
| 负载与瓶颈 | `uptime`、`vmstat 1`、`iostat -x 1`、`sar`、`pidstat 1`                      |
| 服务    | `systemctl status/start/stop/enable --now`、`journalctl -u x -f`          |
| 开机时间  | `systemd-analyze blame`                                                  |

## 文件与文本

``` bash
find / -name '*.log' -mtime +7 -size +100M
du -sh * | sort -h ; ncdu /var
grep -rnE 'error|fail' /var/log --include='*.log'
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head
sed -i 's/old/new/g' file
tar czf a.tgz dir ; tar xzf a.tgz -C /tmp
rsync -avzP src/ host:/dst/
```

## 网络

| 目的    | 命令                                                        |
| ----- | --------------------------------------------------------- |
| 地址/路由 | `ip a`、`ip r`、`ip neigh`                                  |
| 端口连接  | `ss -tlnp`、`ss -s`、`lsof -i :80`                          |
| DNS   | `dig +short example.com`、`resolvectl query`               |
| 连通性   | `ping`、`mtr`、`curl -v`、`nc -zv host 80`                   |
| 抓包    | `tcpdump -i eth0 -nn port 53 -w a.pcap`                   |
| 防火墙   | `nft list ruleset`、`firewall-cmd --list-all`、`ufw status` |

## 磁盘与权限

``` bash
lsblk -f ; blkid ; mount | column -t
chmod 750 f ; chown u:g f ; setfacl -m u:bob:rx dir
useradd -m -s /bin/bash u ; passwd u ; usermod -aG sudo u
visudo ; id ; last ; w
```

## 排错组合

  - 磁盘满：`df -h` → `du -xh / --max-depth=1 | sort -h` → `lsof +L1`。
  - 谁占端口：`ss -tlnp | grep :8080`。
  - 为什么被杀：`dmesg -T | grep -i 'killed process'`。

完整排查顺序见 [排错速查流程图](0946_Linux_Practice_TroubleFlow.md)。

## Reference

  - man 手册、`tldr`
