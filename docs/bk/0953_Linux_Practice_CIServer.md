-----

| Title     | Linux Practice CIServer                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:36:07Z`                               |
| Updated @ | `2026-12-07T03:36:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/953) |

-----

# 自建 CI 服务器

在自己的 Linux 机器上搭建 CI（持续集成），常见方案：**Jenkins**、**GitLab CI +
Runner**、**Gitea Actions / Act Runner**、**GitHub Actions self-hosted
runner**。相关内容见 [Jenkins](0899_Linux_Cloud_Jenkins.md)、[GitHub
Actions](0898_Linux_Cloud_GHActions.md)、[Gitea](0625_Linux_Deploy_Gitea.md)。

## 方案对比

| 方案                        | 特点                           | 资源        |
| ------------------------- | ---------------------------- | --------- |
| Jenkins                   | 插件丰富，Pipeline as Code        | 较重（Java）  |
| GitLab CI                 | 与 GitLab 一体，`.gitlab-ci.yml` | Runner 轻量 |
| Gitea Actions             | 兼容 GitHub Actions 语法，轻量      | 很轻        |
| GitHub self-hosted runner | 复用 GitHub 的工作流，机器自管          | 轻量        |

## 以 Docker 部署 Runner 为例

``` bash
# GitLab Runner
docker run -d --name gitlab-runner --restart always \
  -v /srv/gitlab-runner/config:/etc/gitlab-runner \
  -v /var/run/docker.sock:/var/run/docker.sock gitlab/gitlab-runner:latest
docker exec -it gitlab-runner gitlab-runner register
# GitHub self-hosted runner：下载后
./config.sh --url https://github.com/ORG/REPO --token TOKEN
sudo ./svc.sh install && sudo ./svc.sh start
```

## 设计要点

1.  **隔离**：构建放在容器/临时 VM 中，避免污染宿主；挂载 docker.sock 等同于 root，生产环境用 rootless
    或 Kaniko/BuildKit。
2.  **缓存**：依赖缓存（`~/.cache`、Docker layer）、构建产物仓库（Nexus、Harbor）。
3.  **凭据**：使用 secrets 管理，不写进仓库；runner 专用低权限账号。
4.  **并发与容量**：按 CPU/内存设定并发数；清理旧镜像 `docker system prune`。
5.  **可观测与备份**：保留构建日志，备份 Jenkins home 或 Runner 配置。
6.  外网仓库的 self-hosted runner 不要运行不可信 PR 的代码。

## Pipeline 示例

``` yaml
# .gitlab-ci.yml
stages: [build, test]
build:
  stage: build
  image: golang:1.22
  script: [go build ./...]
test:
  stage: test
  image: golang:1.22
  script: [go test ./...]
```

## Reference

  - Jenkins、GitLab Runner、Gitea Actions 官方文档
