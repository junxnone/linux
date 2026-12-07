-----

| Title     | Linux Container Dockerfile                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:17:49Z`                               |
| Updated @ | `2026-12-07T03:42:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/612) |

-----

# Dockerfile 最佳实践

写好 Dockerfile 决定了镜像的**大小、构建速度、安全性与可复现性**。镜像分层原理见
[镜像与容器](0296_Linux_Container_Docker_Image.md)，编排见 [Docker
Compose](0611_Linux_Container_Compose.md)。

## 优化示例（多阶段构建）

``` dockerfile
# syntax=docker/dockerfile:1
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN --mount=type=cache,target=/go/pkg/mod go mod download      # 依赖层单独缓存
COPY . .
RUN CGO_ENABLED=0 go build -ldflags="-s -w" -o /out/app ./cmd/app

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /out/app /app
USER nonroot
EXPOSE 8080
HEALTHCHECK --interval=30s CMD ["/app", "-health"]
ENTRYPOINT ["/app"]
```

## 实践清单

| 实践                     | 原因                                                                                              |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| **多阶段构建**              | 构建工具不进最终镜像，体积小、攻击面小                                                                             |
| 选小基础镜像                 | `alpine`（见 [Alpine Linux](0480_Linux_Distro_Alpine.md)）、`-slim`、distroless                      |
| 固定版本标签/摘要              | `python:3.12-slim`，避免 `latest` 漂移                                                               |
| **按变化频率排序层**           | 先 `COPY requirements.txt` 并安装依赖，再 `COPY .`，充分利用缓存                                               |
| 合并 RUN、清理缓存            | `apt-get update && apt-get install -y --no-install-recommends x && rm -rf /var/lib/apt/lists/*` |
| `.dockerignore`        | 排除 `.git`、`node_modules`、`*.log`，减小上下文                                                          |
| 非 root 运行              | `USER app`，配合只读根文件系统                                                                            |
| `COPY` 优于 `ADD`        | 行为更明确                                                                                           |
| `ENTRYPOINT` 用 exec 形式 | `["app"]` 才能正确接收信号，见 [信号详解](0249_Tools_Process_Signal.md)                                       |
| 一个容器一个进程               | 日志写 stdout/stderr                                                                               |
| 不放密钥                   | 用 `--secret` 构建密钥、运行时注入                                                                         |
| 加 `HEALTHCHECK`        | 供编排系统判断                                                                                         |

## 层缓存

``` mermaid
flowchart TD
    A["FROM 基础镜像"] --> B["COPY 依赖清单 很少变"]
    B --> C["RUN 安装依赖 缓存命中"]
    C --> D["COPY 源码 经常变"]
    D --> E["RUN 编译"]
    E --> F["只有变化的层及其后层重建"]
```

图中：某一层的输入（指令、文件）变化，它之后的所有层缓存都失效；所以把"最不常变"的放前面。

## 安全与扫描

``` bash
docker build --pull -t app:1.0 .
docker history app:1.0 ; docker image ls
trivy image app:1.0                    # 漏洞扫描，见 [Trivy 镜像扫描](0916_Linux_Security_Trivy.md)
hadolint Dockerfile                    # Dockerfile 静态检查
docker run --read-only --cap-drop ALL --security-opt no-new-privileges app:1.0
```

capabilities 见
[capabilities](0413_Linux_Kernel_Container_Capabilities.md)。

## 常见反模式

  - `RUN apt-get update` 单独一行（缓存导致装包失败）。
  - `COPY . .` 放在依赖安装之前。
  - 在镜像里放 `.ssh` 密钥、`.env`。
  - 用 root 运行、安装 sshd。
  - 镜像数 GB 的"全家桶"。

## Reference

  - [Dockerfile
    最佳实践](https://docs.docker.com/build/building/best-practices/)
