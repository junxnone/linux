-----

| Title     | Linux Deploy Gitea                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:20Z`                               |
| Updated @ | `2026-12-06T03:19:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/625) |

-----

# Gitea 自建 Git 服务

**Gitea** 是轻量的自托管 Git 服务（Go 单一二进制）：仓库、Issue、Pull Request、Wiki、CI（Gitea
Actions，兼容 GitHub Actions 语法）、包仓库。资源占用低，几百 MB 内存即可运行，适合团队内网代码托管。

## 部署（Docker Compose）

``` yaml
services:
  gitea:
    image: gitea/gitea:1.22
    restart: unless-stopped
    environment:
      - USER_UID=1000
      - USER_GID=1000
      - GITEA__database__DB_TYPE=postgres
      - GITEA__database__HOST=db:5432
      - GITEA__database__NAME=gitea
      - GITEA__database__USER=gitea
      - GITEA__database__PASSWD=gitea_pw
      - GITEA__server__ROOT_URL=https://git.example.com/
    volumes: ["./gitea:/data", "/etc/localtime:/etc/localtime:ro"]
    ports: ["3000:3000", "2222:22"]
    depends_on: [db]
  db:
    image: postgres:16
    environment: { POSTGRES_USER: gitea, POSTGRES_PASSWORD: gitea_pw, POSTGRES_DB: gitea }
    volumes: ["./postgres:/var/lib/postgresql/data"]
```

``` bash
docker compose up -d
# 浏览器打开 http://host:3000 完成安装向导，第一个注册用户为管理员
git clone ssh://git@git.example.com:2222/team/repo.git
```

Compose 用法见 [Docker Compose](0611_Linux_Container_Compose.md)。

## 反向代理

``` nginx
server {
    server_name git.example.com;
    client_max_body_size 512M;
    location / { proxy_pass http://127.0.0.1:3000; proxy_set_header Host $host; proxy_set_header X-Real-IP $remote_addr; }
}
```

见 [Nginx 反向代理](0584_Tools_Networks_Nginx.md)、[Let's Encrypt 与
certbot](0601_Security_LetsEncrypt.md)。SSH 端口 22 被宿主 sshd 占用时，映射为
2222，或使用 SSH 直通方案。

## 架构

``` mermaid
flowchart LR
    A["浏览器 git 客户端"] -->|HTTPS| B["Nginx"]
    A -->|SSH 2222| C["Gitea 内置 SSH"]
    B --> C
    C --> D["数据库 Postgres SQLite MySQL"]
    C --> E["仓库目录 /data/git"]
    C --> F["Actions Runner act_runner"]
```

图中：Gitea 一个进程提供 Web、Git over HTTP/SSH；元数据在数据库，仓库在磁盘；CI 由独立的 `act_runner`
执行。

## CI（Actions）

``` bash
# 在 Gitea 管理界面获取 registration token
docker run -d --name runner -v /var/run/docker.sock:/var/run/docker.sock \
  -e GITEA_INSTANCE_URL=https://git.example.com -e GITEA_RUNNER_REGISTRATION_TOKEN=xxxx gitea/act_runner
```

`.gitea/workflows/ci.yaml` 语法与 GitHub Actions 基本一致。

## 运维

``` bash
docker exec -u git gitea gitea admin user create --username admin --password 'pw' --email a@b.c --admin
docker exec -u git gitea gitea dump -c /data/gitea/conf/app.ini        # 完整备份
```

备份 `/data`（含 `gitea/conf/app.ini`、仓库、附件）与数据库，见
[数据库备份与恢复](0610_Linux_Backup_Database.md)。同类：GitLab（功能全、重）、Forgejo（Gitea
社区分支）、cgit/gitolite（极简）。

## Reference

  - [Gitea 文档](https://docs.gitea.com/)
