-----

| Title     | Ubuntu Download curl                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:23:37Z`                               |
| Updated @ | `2026-11-29T16:23:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/240) |

-----

# curl

curl 是命令行下的万能 URL 传输工具，支持 HTTP/HTTPS、FTP、SFTP、SCP 等几十种协议。日常用途：下载文件、调用
REST API、调试网络请求、上传数据。它是 API 调试和脚本里最常用的网络命令。

## 基本用法

``` bash
curl https://example.com                 # GET，响应体输出到终端
curl -o page.html https://example.com    # 保存为指定文件名
curl -O https://example.com/a.tar.gz     # 使用 URL 中的文件名保存
curl -L https://short.url/x              # 跟随重定向（301/302）
curl -s https://example.com              # 静默，不显示进度
curl -sS https://example.com             # 静默，但仍显示错误
curl -f https://example.com/404          # HTTP 4xx/5xx 时返回失败退出码（不输出错误页）
curl -fsSL https://example.com/install.sh | bash     # 脚本中常见的组合（注意安全）
```

| 选项               | 含义                |
| ---------------- | ----------------- |
| `-o file` / `-O` | 输出到文件 / 使用远程文件名   |
| `-L`             | 跟随重定向             |
| `-s` / `-S`      | 静默 / 静默时仍显示错误     |
| `-f`             | HTTP 错误时失败        |
| `-v`             | 显示请求与响应的详细过程      |
| `-I`             | 只请求响应头（HEAD）      |
| `-i`             | 输出包含响应头           |
| `-k`             | 不校验证书（仅测试，不要用于生产） |

## 请求方法与数据

``` bash
curl -X POST https://api.example.com/users \
     -H 'Content-Type: application/json' \
     -d '{"name":"alice","age":30}'

curl -d 'a=1&b=2' https://example.com/form          # 表单 POST（-d 默认就是 POST）
curl --data-urlencode 'q=hello world' https://example.com/search
curl -X PUT -d @body.json -H 'Content-Type: application/json' https://api/x/1
curl -X DELETE https://api.example.com/users/1
curl -F 'file=@photo.jpg' -F 'desc=test' https://example.com/upload   # 上传文件（multipart）
curl -T backup.tar.gz ftp://host/dir/                # 上传
curl -G -d 'q=linux' -d 'page=2' https://example.com/search   # 把 -d 拼接为查询字符串
```

要点：`-d @file` 从文件读取请求体；`-H` 添加请求头，可多次使用；JSON 需要 `Content-Type:
application/json`。JSON 响应用 [jq](0232_Tools_Text_jq.md) 解析。

## 认证与头

``` bash
curl -u alice:secret https://example.com           # Basic 认证
curl -H "Authorization: Bearer $TOKEN" https://api.example.com/me
curl -A 'Mozilla/5.0' https://example.com          # 自定义 User-Agent
curl -e https://google.com https://example.com     # Referer
curl -b 'sid=abc' https://example.com              # 发送 Cookie
curl -c cookies.txt -b cookies.txt https://example.com   # 保存并复用 Cookie
```

避免把密码/令牌写进命令行（会被 `ps`、Shell 历史看到），用环境变量、`-K` 配置文件或 `--netrc`，见
[history](0049_Tools_history.md)。

## 调试请求

``` bash
curl -v https://example.com                        # 请求头、响应头、TLS 握手
curl -I https://example.com                        # 仅响应头
curl -w '%{http_code} %{time_total}s\n' -o /dev/null -s https://example.com
curl --resolve example.com:443:1.2.3.4 https://example.com    # 指定 IP，绕过 DNS
curl --trace-ascii - https://example.com           # 完整数据追踪
```

`-w` 的常用变量：

| 变量                      | 含义            |
| ----------------------- | ------------- |
| `%{http_code}`          | HTTP 状态码      |
| `%{time_namelookup}`    | DNS 解析耗时      |
| `%{time_connect}`       | TCP 连接耗时      |
| `%{time_appconnect}`    | TLS 握手完成耗时    |
| `%{time_starttransfer}` | 首字节到达耗时（TTFB） |
| `%{time_total}`         | 总耗时           |
| `%{size_download}`      | 下载字节数         |

``` mermaid
flowchart LR
    A[DNS 解析] --> B[TCP 连接] --> C[TLS 握手] --> D[发送请求] --> E[首字节 TTFB] --> F[下载完成]
```

图中：

  - 对应 `-w` 的各个耗时变量，每个值是**从开始累计**的时间，相邻相减得到各阶段耗时。
  - 例如 `time_connect - time_namelookup` 是 TCP 连接耗时；用它定位慢在 DNS、连接、TLS
    还是服务端处理。

## 下载与续传

``` bash
curl -C - -O https://example.com/big.iso           # 断点续传
curl --limit-rate 1m -O https://...                # 限速
curl --retry 5 --retry-delay 2 --retry-connrefused -fsSL https://...
curl -Z -O https://a/1 -O https://a/2              # 并行下载（新版本）
curl --connect-timeout 5 --max-time 60 https://...    # 超时
```

大文件、多线程下载推荐 [aria2](0091_Ubuntu_Download_aria2.md)，也可参考
[wget](0241_Ubuntu_Download_wget.md)。

## 代理

``` bash
curl -x http://proxy:8080 https://example.com
curl --socks5-hostname 127.0.0.1:1080 https://example.com      # 经 ssh -D 或代理客户端的 SOCKS
export https_proxy=http://proxy:8080                            # 环境变量，curl 自动识别
curl --noproxy '*' https://internal.example.com
```

环境变量见 [环境变量与 PATH](0202_Tools_Shell_Env.md)，代理方案见
[代理总览](0080_Tools_Networks_Proxy.md)、[ssh
端口转发](0236_Tools_Remote_ssh_Forward.md)。

## 常见问题

1.  **`curl: (60) SSL certificate problem`**：证书不受信任，安装 CA
    证书（`ca-certificates`），不要随意 `-k`。
2.  **`curl: (6) Could not resolve host`**：DNS 问题，检查 [DNS 配置与
    dig](0269_Tools_Networks_DNS.md)。
3.  **`curl: (7) Failed to connect`**：目标端口不通或服务未监听，见
    [端口](0133_Tools_OS_Port.md)。
4.  **输出乱码或二进制**：加 `-o` 保存，或 `--compressed` 处理压缩响应。
5.  **POST JSON 被服务器拒绝**：缺少 `Content-Type` 头。
6.  **`curl | bash` 的风险**：下载的脚本会立即执行，先保存审查再运行。

## 相关文章

  - [下载工具总览](0014_Ubuntu_Download.md)
  - [wget](0241_Ubuntu_Download_wget.md)
  - [网络工具总览](0060_Tools_Networks.md)
