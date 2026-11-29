-----

| Title     | Ubuntu Download wget                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:41Z`                               |
| Updated @ | `2026-11-29T16:23:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/241) |

-----

# wget

wget 是 GNU 的非交互式下载工具，擅长**下载文件、断点续传和递归抓取网站**，即使你退出登录它也能在后台继续。与
[curl](0240_Ubuntu_Download_curl.md) 相比，wget 更像"下载器"，curl 更像"请求工具"。

## 基本用法

``` bash
wget https://example.com/a.tar.gz           # 下载到当前目录
wget -O out.tar.gz https://example.com/a.tar.gz   # 指定输出文件名
wget -P ~/Downloads URL                     # 指定保存目录
wget -q URL                                 # 安静模式
wget -nv URL                                # 精简输出
wget -c URL                                 # 断点续传
wget -b URL                                 # 后台下载，日志写入 wget-log
wget -i urls.txt                            # 批量下载列表中的 URL
wget -O - URL | tar -xz                     # 输出到 stdout，配合管道
```

| 选项                | 含义                         |
| ----------------- | -------------------------- |
| `-O file`         | 输出文件名；`-O -` 输出到标准输出       |
| `-P dir`          | 保存目录前缀                     |
| `-c`              | 断点续传（continue）             |
| `-b`              | 后台运行                       |
| `-q` / `-nv`      | 静默 / 精简输出                  |
| `-i file`         | 从文件读取 URL 列表               |
| `-t N`            | 重试次数（默认 20）                |
| `-T sec`          | 超时                         |
| `--limit-rate=1m` | 限速                         |
| `-N`              | 仅在远程文件更新时才下载（timestamping） |

## 断点续传与重试

``` bash
wget -c --tries=0 --retry-connrefused --waitretry=5 https://example.com/big.iso
```

其中：

  - `-c`：从已下载的部分继续，不重头开始。
  - `--tries=0`：无限重试。
  - `--retry-connrefused`：连接被拒绝也视为可重试的错误（默认不重试）。
  - `--waitretry=5`：重试间隔最多等待 5 秒。

适合网络不稳定时下载大文件；要多线程加速，使用 [aria2](0091_Ubuntu_Download_aria2.md)。

## 认证、头与代理

``` bash
wget --user=alice --password='secret' URL         # 密码会出现在进程列表中，慎用
wget --header='Authorization: Bearer TOKEN' URL
wget --user-agent='Mozilla/5.0' URL
wget --no-check-certificate URL                   # 不校验证书，仅测试
wget -e use_proxy=yes -e https_proxy=http://proxy:8080 URL
export https_proxy=http://proxy:8080              # 或环境变量，见环境变量文章
```

持久化配置在 `~/.wgetrc`，例如：

``` text
use_proxy = on
https_proxy = http://proxy:8080
tries = 5
timeout = 30
```

## 递归下载与镜像

``` bash
wget -r -np -nH --cut-dirs=1 https://example.com/docs/      # 递归，不上溯，不建主机名目录
wget -m https://example.com                                 # 镜像网站（-r -N -l inf）
wget -r -l 2 -A '*.pdf' https://example.com/papers/         # 递归 2 层，仅下载 PDF
wget -r -R 'index.html*' URL                                # 排除某些文件
wget -k -p -E URL                                           # 保存单页：转换链接、下载页面资源
```

| 选项                         | 含义               |
| -------------------------- | ---------------- |
| `-r`                       | 递归下载             |
| `-l N`                     | 递归深度（`inf` 为无限）  |
| `-np`                      | 不进入父目录           |
| `-nH`                      | 不创建以主机名命名的顶层目录   |
| `--cut-dirs=N`             | 忽略路径前 N 层目录      |
| `-A` / `-R`                | 只接受 / 拒绝的文件后缀或模式 |
| `-k`                       | 把链接转换为本地可浏览的相对链接 |
| `-p`                       | 下载页面所需的图片、CSS 等  |
| `-w sec` / `--random-wait` | 请求间隔，减少对服务器的压力   |

递归抓取时请遵守网站的 robots.txt 与使用条款，并设置合理的等待时间，避免给服务器造成压力。

``` mermaid
flowchart TD
    A[起始 URL] --> B[下载页面]
    B --> C{解析链接}
    C -->|符合规则：深度、域名、后缀| D[加入队列]
    C -->|不符合| E[忽略]
    D --> B
    B --> F[保存到本地目录结构]
```

图中：

  - wget 从起始页开始，解析其中的链接，满足规则（`-l` 深度、`-np`、`-A/-R`）的加入下载队列，直到队列为空。
  - 关键结论：用 `-np` 和 `-l` 限制范围，否则可能一路抓取到整个站点甚至外链。

## 下载 FTP

``` bash
wget ftp://user:pass@host/path/file
wget -r ftp://host/pub/                         # 递归下载目录
```

## wget 与 curl 对比

| 项目   | wget           | curl           |
| ---- | -------------- | -------------- |
| 定位   | 下载、镜像          | 通用传输与 API 调试   |
| 递归下载 | 支持             | 不支持            |
| 断点续传 | `-c`           | `-C -`         |
| 重定向  | 默认跟随           | 需 `-L`         |
| 协议   | HTTP/HTTPS/FTP | 几十种，含上传、SFTP 等 |
| 输出默认 | 保存文件           | 输出到 stdout     |
| 作库使用 | 否              | libcurl        |

## 常见问题

1.  **`ERROR: The certificate ... is not trusted`**：安装
    `ca-certificates`，或确认系统时间正确。
2.  **`403 Forbidden`**：服务器拒绝默认的 User-Agent，用 `--user-agent` 设置。
3.  **文件名带 `?` 参数**：用 `-O` 指定名字，或 `--content-disposition`。
4.  **下载结果是 HTML 页面**：链接需要登录或跳转，检查 `-S` 输出的响应头。
5.  **磁盘写满**：`-P` 指向有空间的目录，并用 [du df](0226_Tools_File_DiskUsage.md) 监控。
6.  **后台下载看进度**：`tail -f wget-log`，见 [cat less head
    tail](0223_Tools_File_View.md)。

## 相关文章

  - [curl](0240_Ubuntu_Download_curl.md)
  - [aria2](0091_Ubuntu_Download_aria2.md)
  - [下载工具总览](0014_Ubuntu_Download.md)
  - [磁力链接](0055_Ubuntu_Download_magnetW.md)
