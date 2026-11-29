-----

| Title     | Linux Container Docker Image                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T17:00:05Z`                               |
| Updated @ | `2026-11-29T17:00:05Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/296) |

-----

# 镜像与容器

Docker
镜像（image）是**分层的、只读的**应用模板；容器（container）是镜像加一层**可写层**之后的运行实例。理解分层和构建缓存，才能写出体积小、构建快、安全的镜像。基本概念和命令见
[Docker 基础](0295_Linux_Container_Docker.md)。

## 镜像的分层结构

``` mermaid
flowchart TD
    C["容器可写层 Container layer 读写"] --> L3["层 3：COPY app/ /app（只读）"]
    L3 --> L2["层 2：RUN pip install -r requirements.txt（只读）"]
    L2 --> L1["层 1：基础镜像 python:3.12-slim（只读）"]
```

图中：

  - 镜像由多个只读层叠加，每条 Dockerfile
    指令（`RUN`、`COPY`、`ADD`）产生一层；层可以在不同镜像之间**共享**，节省磁盘与下载。
  - 运行容器时，Docker
    用联合文件系统（overlay2）把这些层叠起来，再在最上方加一个可写层；写操作采用**写时复制**，修改的文件被复制到可写层。
  - 关键结论：容器删除，可写层随之删除；层越多、越大，镜像越大，所以要尽量减少无用的层和文件。

<!-- end list -->

``` bash
docker history nginx                       # 查看每层及大小
docker image inspect nginx | jq '.[0].RootFS.Layers'    # 层的摘要，见 jq 文章
sudo ls /var/lib/docker/overlay2            # 层的实际存储位置
```

## Dockerfile 基础

``` dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1
WORKDIR /app

# 先复制依赖清单，利用构建缓存
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 再复制源码（改动频繁，放在后面）
COPY . .

RUN useradd -r app && chown -R app /app
USER app

EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s CMD curl -f http://localhost:8000/health || exit 1
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

| 指令             | 含义                                  |
| -------------- | ----------------------------------- |
| `FROM`         | 基础镜像（起点）                            |
| `WORKDIR`      | 设置工作目录                              |
| `COPY` / `ADD` | 复制文件到镜像（`ADD` 还能解压和下载，推荐优先用 `COPY`） |
| `RUN`          | 构建时执行命令，产生新层                        |
| `ENV` / `ARG`  | 环境变量 / 构建期参数                        |
| `USER`         | 之后的指令和运行时使用的用户                      |
| `EXPOSE`       | 声明容器监听的端口（仅文档作用，不会自动发布）             |
| `CMD`          | 容器的**默认**启动命令，可被 `docker run` 参数覆盖  |
| `ENTRYPOINT`   | 固定的入口程序，`CMD` 作为其默认参数               |
| `HEALTHCHECK`  | 健康检查                                |
| `VOLUME`       | 声明挂载点                               |

`CMD` 与 `ENTRYPOINT` 推荐使用 **exec 形式**（JSON 数组，如
`["python","app.py"]`），让应用成为 PID 1 并正确接收信号；用 Shell 形式（字符串）时，PID
1 是 `/bin/sh`，`docker stop` 的 SIGTERM 到不了应用，见
[信号详解](0249_Tools_Process_Signal.md)。

## 构建与缓存

``` bash
docker build -t myapp:1.0 .                 # 构建
docker build -t myapp:1.0 -f Dockerfile.prod .
docker build --no-cache -t myapp:1.0 .      # 不使用缓存
docker build --build-arg VERSION=2 -t myapp .
docker buildx build --platform linux/amd64,linux/arm64 -t myapp --push .   # 多架构
```

**构建缓存规则**：从上到下，某条指令或其输入（如 `COPY` 的文件内容）变化，**该层及之后的所有层缓存失效**。因此：

  - 把**变化少**的指令（安装系统依赖、依赖清单）放前面，**变化多**的（源码）放后面。
  - 先 `COPY requirements.txt`，再 `RUN pip install`，最后 `COPY .
    .`：源码改动不会重新安装依赖。
  - 合并相关的 `RUN` 并在同一层清理缓存，避免临时文件留在镜像里：

<!-- end list -->

``` dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
```

软件包安装见 [APT 包管理](0015_Ubuntu_APT.md)。

## 多阶段构建：缩小镜像

编译需要完整工具链，运行只需要产物：

``` dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/server ./cmd/server

FROM gcr.io/distroless/static-debian12
COPY --from=build /out/server /server
USER nonroot
ENTRYPOINT ["/server"]
```

最终镜像只包含最后一个 `FROM` 之后的内容，编译器、源码、构建缓存都不进入。可以把几百 MB 的镜像缩小到几十 MB。

## .dockerignore

排除不需要发送给构建的文件（减小上下文、避免泄露、提高缓存命中）：

``` text
.git
node_modules
*.log
.env
**/__pycache__
```

## 基础镜像选择

| 镜像                  | 大小        | 特点                        |
| ------------------- | --------- | ------------------------- |
| `ubuntu` / `debian` | 70–120 MB | 兼容性好，工具齐全                 |
| `*-slim`            | 30–80 MB  | 精简的 Debian，推荐起点           |
| `alpine`            | 5–10 MB   | 极小，使用 musl libc，个别软件兼容性问题 |
| `distroless`        | 2–20 MB   | 只有运行时，无 Shell，攻击面小，调试困难   |
| `scratch`           | 0         | 空镜像，只能放静态链接程序             |

## 镜像管理

``` bash
docker tag myapp:1.0 registry.example.com/team/myapp:1.0
docker login registry.example.com
docker push registry.example.com/team/myapp:1.0
docker save -o myapp.tar myapp:1.0          # 导出镜像（离线传输）
docker load -i myapp.tar                    # 导入
docker image prune                          # 删除悬空镜像（无标签）
docker image prune -a                       # 删除所有未被容器使用的镜像
```

标签（tag）是可变的：`latest` 会漂移，生产环境用**固定版本或摘要**（`image@sha256:...`）保证可复现。

## 容器与镜像的关系

``` bash
docker commit web web-snapshot:1        # 把容器当前状态保存为镜像（不推荐，不可复现）
docker diff web                         # 查看容器相对镜像的文件变化
docker cp web:/etc/nginx/nginx.conf .   # 容器与宿主机互拷文件
docker export web > web.tar             # 导出容器文件系统（扁平，无层历史）
```

可复现的做法是**写 Dockerfile**，而不是 commit。

## 最佳实践

1.  一个容器一个主进程；日志输出到 stdout/stderr，由 Docker 收集，见
    [journalctl](0257_Tools_OS_journalctl.md)。
2.  使用非 root 用户；只复制需要的文件；不在镜像里保存密钥（用环境变量、secret 或运行时挂载）。
3.  固定基础镜像版本；定期重建以获得安全更新；使用漏洞扫描。
4.  使用多阶段构建和 `.dockerignore`；合并并清理 `RUN`。
5.  为长期运行的容器配置健康检查与 `--restart`，见
    [开机自启](0256_Linux_systemd_Autostart.md)。

## 常见问题

1.  **镜像体积很大**：层里留有缓存/编译产物，`docker history` 找出大层；多阶段构建、slim/alpine。
2.  **构建总是不走缓存**：`COPY . .` 过早，或上下文中有每次变化的文件（如日志、`.git`）。
3.  **容器里没有 `bash`/`curl`**：精简镜像不带，用 `sh`，或临时 `docker exec` 安装；调试可用
    `docker debug` 或 ephemeral 容器。
4.  **`standard_init_linux.go: exec user process caused: exec format
    error`**：架构不匹配（arm64 镜像跑在 amd64），或脚本缺少 shebang/CRLF 换行，见
    [脚本基础](0214_Tools_Shell_Script_Basic.md)。
5.  **`docker stop` 很慢（10 秒）**：应用没处理 SIGTERM，用 exec 形式 CMD 并处理信号，或
    `--init`。
6.  **私有仓库拉取需认证**：`docker login`；在 Kubernetes 中使用 imagePullSecrets。

## 相关文章

  - [Docker 基础](0295_Linux_Container_Docker.md)
  - [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)
  - [namespace](0411_Linux_Kernel_Container_Namespace.md)
  - [chroot 与 pivot\_root](0414_Linux_Kernel_Container_chroot.md)
