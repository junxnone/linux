-----

| Title     | Linux Container Compose                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:17:42Z`                               |
| Updated @ | `2026-12-07T03:42:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/611) |

-----

# Docker Compose

Docker Compose 用一个 `compose.yaml`
描述**多容器应用**（服务、网络、卷、依赖），一条命令启动整套环境。适合本地开发、测试和单机部署。单容器基础见
[Docker 基础](0295_Linux_Container_Docker.md)。

## 示例

``` yaml
# compose.yaml
services:
  web:
    image: nginx:1.27
    ports: ["8080:80"]
    volumes: ["./html:/usr/share/nginx/html:ro"]
    depends_on:
      db: { condition: service_healthy }
    restart: unless-stopped
  app:
    build: ./app
    environment:
      DB_HOST: db
      DB_PASSWORD_FILE: /run/secrets/db_pw
    secrets: [db_pw]
    networks: [backend]
  db:
    image: postgres:16
    volumes: ["pgdata:/var/lib/postgresql/data"]
    environment: { POSTGRES_PASSWORD_FILE: /run/secrets/db_pw }
    secrets: [db_pw]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 10
    networks: [backend]
volumes: { pgdata: {} }
networks: { backend: {} }
secrets:
  db_pw: { file: ./db_pw.txt }
```

## 常用命令

``` bash
docker compose up -d                   # 后台启动
docker compose ps
docker compose logs -f app
docker compose exec db psql -U postgres
docker compose build --no-cache
docker compose pull && docker compose up -d      # 更新镜像
docker compose down                    # 停止并删除容器与网络
docker compose down -v                 # 同时删除卷（数据！）
docker compose config                  # 检查展开后的配置
docker compose --profile debug up      # 启用 profile
```

## 要点

| 概念           | 说明                                                                                  |
| ------------ | ----------------------------------------------------------------------------------- |
| 服务名即 DNS 名   | 同一网络内用 `db` 访问数据库，网络见 [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md) |
| `depends_on` | 只保证启动顺序，配合 `healthcheck` 才保证就绪                                                      |
| `.env`       | 变量替换，`${VAR:-default}`                                                              |
| 多文件覆盖        | `compose.yaml` + `compose.override.yaml`；`-f a.yaml -f b.yaml`                      |
| 项目名          | 目录名，`-p` 指定，影响网络与卷名前缀                                                               |

``` mermaid
flowchart LR
    A["compose.yaml"] --> B["docker compose up"]
    B --> C["创建网络与卷"]
    C --> D["按依赖顺序构建 启动容器"]
    D --> E["服务互相通过服务名通信"]
```

图中：Compose 先创建项目专属网络和卷，再按 `depends_on` 顺序启动，所有服务加入同一网络并可用服务名互访。

## 注意

  - 生产多机编排用 Kubernetes，见 [Kubernetes
    入门](0617_Linux_Container_Kubernetes.md)。
  - 不要把密码写进 yaml，使用 secrets/环境文件并排除出版本库。
  - 写法最佳实践见 [Dockerfile 最佳实践](0612_Linux_Container_Dockerfile.md)。

## Reference

  - [Compose 文档](https://docs.docker.com/compose/)
