-----

| Title     | Linux Ops ScriptCollection                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:20:25Z`                               |
| Updated @ | `2026-12-06T03:20:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/634) |

-----

# Shell 运维脚本集

一组经常用到的运维脚本片段。均遵循
[脚本最佳实践与模板](0517_Tools_Shell_Script_Template.md)：严格模式、变量加引号、可复用函数。

## 1 磁盘使用率告警

``` bash
#!/usr/bin/env bash
set -euo pipefail
threshold=${1:-85}
df -hP -x tmpfs -x devtmpfs | awk -v t="$threshold" 'NR>1 {gsub("%","",$5); if ($5+0 >= t) printf "%s %s%% mounted on %s\n",$1,$5,$6}'
```

## 2 批量执行命令（多主机）

``` bash
#!/usr/bin/env bash
set -euo pipefail
cmd=$*
while read -r host; do
  { echo "== $host"; ssh -o BatchMode=yes -o ConnectTimeout=5 "$host" "$cmd" 2>&1; } &
done < hosts.txt
wait
```

规模变大时改用 [Ansible](0627_Linux_Ops_Ansible.md) 或 [并行执行
parallel](0518_Tools_Shell_Script_Parallel.md)。

## 3 服务健康检查与自动重启

``` bash
#!/usr/bin/env bash
svc=nginx url=http://127.0.0.1/healthz
if ! curl -fsS --max-time 3 "$url" >/dev/null; then
  logger -t healthcheck "$svc unhealthy, restarting"
  systemctl restart "$svc"
fi
```

放入 `crontab` 或 [systemd timer](0253_Tools_TaskSchedule_SystemdTimer.md)。

## 4 日志清理与轮转

``` bash
find /var/log/app -type f -name '*.log' -mtime +14 -delete
find /var/log/app -type f -name '*.log' -mtime +1 ! -name '*.gz' -exec gzip -9 {} +
```

规范做法使用 [logrotate](0276_Tools_OS_logrotate.md)。

## 5 备份并保留 N 份

``` bash
#!/usr/bin/env bash
set -euo pipefail
src=/srv/data dst=/backup keep=7
tmp=$(mktemp -d); trap 'rm -rf "$tmp"' EXIT
name=data-$(date +%F_%H%M).tar.zst
tar --zstd -cf "$tmp/$name" -C "$src" .
mv "$tmp/$name" "$dst/"
ls -1t "$dst"/data-*.tar.zst | tail -n +$((keep+1)) | xargs -r rm -f
```

更完善见 [restic](0606_Linux_Backup_restic.md)、[3-2-1
备份策略](0609_Linux_Backup_321Rule.md)。

## 6 TCP 状态与连接数 Top IP

``` bash
ss -tan | awk 'NR>1 {c[$1]++} END{for(s in c) print s,c[s]}'
ss -tn state established '( sport = :443 )' | awk 'NR>1 {split($4,a,":"); print a[1]}' | sort | uniq -c | sort -rn | head
```

## 7 TLS 证书到期检查

``` bash
for d in example.com api.example.com; do
  end=$(echo | openssl s_client -servername "$d" -connect "$d:443" 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
  days=$(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 ))
  echo "$d: $days days left"
done
```

见 [openssl 与证书](0600_Security_openssl.md)。

## 8 找占用端口/磁盘的进程

``` bash
sudo ss -ltnp | grep ':8080'
sudo lsof +L1                         # 已删除仍占用空间
sudo du -xh / --max-depth=2 | sort -rh | head -20
```

## 9 用户批量创建

``` bash
while IFS=, read -r user group; do
  id "$user" &>/dev/null || sudo useradd -m -G "$group" -s /bin/bash "$user"
done < users.csv
```

## 10 一键信息收集（排错）

``` bash
{ date; uname -a; uptime; free -m; df -hP; ip -br a; ss -s; ps aux --sort=-%cpu | head; dmesg -T | tail -50; } > "report-$(hostname)-$(date +%F).txt"
```

## 使用建议

``` mermaid
flowchart LR
    A["脚本 放入 git 仓库"] --> B["ShellCheck 检查"]
    B --> C["测试环境验证"]
    C --> D["以 cron timer 或 Ansible 调度"]
    D --> E["输出到日志 与 监控"]
```

图中：运维脚本也要走**版本管理、静态检查、验证、调度、观测**的完整流程，避免"祖传脚本"。检查工具见
[ShellCheck](0221_Tools_Shell_Script_ShellCheck.md)。

## Reference

  - [Google Shell
    风格指南](https://google.github.io/styleguide/shellguide.html)
