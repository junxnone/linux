-----

| Title     | Tools Remote lftp                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:52Z`                               |
| Updated @ | `2026-12-06T03:01:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/543) |

-----

# lftp

lftp 是功能强大的命令行文件传输客户端，支持
**FTP、FTPS、SFTP、HTTP(S)**，特色是**断点续传、并行下载、目录镜像（mirror）、脚本化和后台队列**，比传统
`ftp` 好用得多。

## 连接

``` bash
sudo apt install lftp
lftp ftp://user@host
lftp -u user,pass sftp://host
lftp -e 'set ssl:verify-certificate no' ftps://host
```

连接后的命令类似 shell：

| 命令                        | 含义               |
| ------------------------- | ---------------- |
| `ls` / `cd` / `pwd`       | 远端列表 / 切换 / 当前目录 |
| `lcd`                     | 切换本地目录           |
| `get file` / `mget *.zip` | 下载               |
| `put file` / `mput *.log` | 上传               |
| `pget -n 5 big.iso`       | **多连接**分段下载      |
| `get -c file`             | 断点续传             |
| `rm` / `mkdir`            | 删除 / 创建          |
| `queue` / `jobs`          | 后台队列 / 任务        |
| `bookmark add name`       | 保存站点             |

## mirror：目录同步

``` bash
lftp -u user,pass sftp://host -e "mirror --verbose --parallel=4 /remote/dir /local/dir; quit"
# 上传方向：-R（reverse）
lftp -u user,pass sftp://host -e "mirror -R --only-newer --delete ./site /var/www/html; quit"
```

| 选项                       | 含义         |
| ------------------------ | ---------- |
| `-R`                     | 本地 → 远端    |
| `--only-newer`           | 只传更新的      |
| `--delete`               | 删除目标多余文件   |
| `--parallel=N`           | 并行传输 N 个文件 |
| `-c`                     | 续传         |
| `--exclude-glob '*.tmp'` | 排除         |
| `--dry-run`              | 试运行        |

## 脚本化

``` bash
cat > sync.lftp <<'EOF'
set net:max-retries 3
set net:timeout 15
set sftp:auto-confirm yes
open -u deploy,"$PASS" sftp://example.com
mirror -R --only-newer --delete --verbose dist/ /var/www/site
bye
EOF
PASS=secret lftp -f sync.lftp
```

密钥认证 SFTP 时用 `set sftp:connect-program "ssh -a -x -i
~/.ssh/id_ed25519"`。

## 并行与续传原理

``` mermaid
flowchart LR
    A["pget -n 5 大文件"] --> B["按 Range 切 5 段"]
    B --> C["5 个并行连接 各下载一段"]
    C --> D["合并到本地文件"]
    D --> E["中断后读取 .lftp-pget-status 继续"]
```

图中：把大文件按字节范围分成多段并行下载，能跑满带宽；状态文件记录进度，因此断线可续传。

## 注意

  - 明文 FTP 不加密，优先使用 SFTP/FTPS。
  - 密码不要写入命令行（会出现在 `ps`），用 `~/.netrc`（权限 600）或密钥。
  - 同类工具对比：[rsync](0044_Tools_Remote_rsync.md) 适合 ssh 目标的增量同步；lftp 适合只有
    FTP 的老服务。

## Reference

  - [lftp 手册](https://lftp.yar.ru/lftp-man.html)
