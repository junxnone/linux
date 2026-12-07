-----

| Title     | Linux Cloud ImageCI                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:55Z`                               |
| Updated @ | `2026-12-07T03:41:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/900) |

-----

# 镜像构建 CI

在 CI 中**构建、扫描、签名并推送容器镜像**是交付流水线的关键。核心问题：**如何在没有特权 Docker daemon 的 CI
环境里构建**、**如何缓存加速**、**如何保证安全与可追溯**。Dockerfile 优化见 [Dockerfile
最佳实践](0612_Linux_Container_Dockerfile.md)。

## 构建工具

| 工具                                     | 特点                                                           | 适合                                                          |
| -------------------------------------- | ------------------------------------------------------------ | ----------------------------------------------------------- |
| **Docker Buildx / BuildKit**           | 多平台、缓存导出、`--secret`、`--mount=type=cache`                     | 通用，托管 runner                                                |
| **Kaniko**                             | **无 daemon、无特权**，在容器/K8s 里构建                                 | K8s CI、Jenkins Pod，见 [Jenkins](0899_Linux_Cloud_Jenkins.md) |
| **Buildah / Podman**                   | 无 daemon、rootless，见 [Podman](0613_Linux_Container_Podman.md) | RHEL 系、rootless                                             |
| **BuildKit rootless / buildkitd 服务**   | 远程构建服务，多个 CI 共享缓存                                            | 大型                                                          |
| **Jib / ko / Cloud Native Buildpacks** | **无需 Dockerfile**（Java/Go/多语言）                               | 标准化                                                         |
| `docker build` + DinD                  | 简单但**需要特权**，风险高                                              | 避免                                                          |

## 典型流水线

``` mermaid
flowchart LR
    A["代码提交"] --> B["单元测试 lint"]
    B --> C["构建镜像 buildx 缓存 多架构"]
    C --> D["漏洞扫描 Trivy 与 SBOM Syft"]
    D --> E{"高危漏洞"}
    E -->|有| F["失败 阻断"]
    E -->|无| G["签名 cosign 推送 Harbor"]
    G --> H["更新 GitOps 配置仓库 触发部署"]
```

图中：**构建 → 扫描 → 签名 → 推送 → 更新部署配置**，每一步都可自动阻断；扫描与签名见 [Trivy
镜像扫描](0916_Linux_Security_Trivy.md)、[cosign
签名](0917_Linux_Security_cosign.md)、[SBOM](0918_Security_SBOM.md)。

## 示例

Buildx（GitHub Actions 片段，缓存复用）：

``` yaml
- uses: docker/setup-qemu-action@v3
- uses: docker/setup-buildx-action@v3
- uses: docker/build-push-action@v6
  with:
    platforms: linux/amd64,linux/arm64
    push: true
    tags: ghcr.io/org/app:${{ github.sha }}
    cache-from: type=registry,ref=ghcr.io/org/app:buildcache
    cache-to: type=registry,ref=ghcr.io/org/app:buildcache,mode=max
    provenance: true
    sbom: true
```

Kaniko（K8s 内）：

``` bash
/kaniko/executor --context git://github.com/org/app.git#refs/heads/main --dockerfile Dockerfile \
  --destination harbor.example.com/proj/app:$TAG --cache=true --cache-repo harbor.example.com/proj/cache --snapshot-mode=redo
```

## 加速与缓存

| 手段          | 说明                                                                           |
| ----------- | ---------------------------------------------------------------------------- |
| **层缓存**     | 依赖安装层稳定（先 COPY 依赖清单），见 [Dockerfile 最佳实践](0612_Linux_Container_Dockerfile.md) |
| 外部缓存        | `--cache-from/--cache-to`（registry、`type=gha`、`local`、`s3`）                  |
| 包管理器缓存      | `RUN --mount=type=cache,target=/root/.cache/pip pip install ...`             |
| 多阶段 + 并行    | BuildKit 自动并行无依赖阶段                                                           |
| 常驻 BuildKit | 自建 buildkitd 共享缓存                                                            |
| 基础镜像        | 内部镜像仓库代理/缓存，见 [镜像仓库 Harbor](0893_Linux_Cloud_Harbor.md)                      |
| 避免大上下文      | `.dockerignore`                                                              |

## 安全要点

| 项             | 说明                                                                                                |
| ------------- | ------------------------------------------------------------------------------------------------- |
| **不要在镜像里放密钥** | 用 `--mount=type=secret`，历史层可被提取                                                                   |
| 基础镜像          | 固定 digest（`@sha256:`），使用 distroless/slim，定期重建                                                     |
| 非 root 运行、只读根 | `USER`，见 [seccomp profile](0922_Security_seccompProfile.md)                                       |
| 扫描阻断门禁        | CRITICAL/HIGH 失败；允许例外需审批                                                                          |
| **签名与证明**     | cosign 签名 + SLSA provenance，部署端校验（Kyverno/admission），见 [cosign 签名](0917_Linux_Security_cosign.md) |
| **可重现构建**     | 固定版本、锁文件、`SOURCE_DATE_EPOCH`                                                                      |
| CI 凭据         | OIDC 短期令牌，最小权限的 registry robot 账号                                                                 |
| 隔离            | 构建 runner 临时（ephemeral），公开仓库不用自托管特权 runner                                                        |

## 标签策略

| 标签                | 用途                              |
| ----------------- | ------------------------------- |
| `:<git sha>`      | **不可变**，部署用                     |
| `:v1.2.3`         | 发布版本                            |
| `:main`/`:latest` | 浮动指针，**不要用于部署**                 |
| digest 部署         | `image: repo/app@sha256:...` 最稳 |

## 常见问题

| 现象               | 原因                                                                                                    |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| DinD 构建失败/慢      | 特权、存储驱动；改用 Kaniko/Buildx                                                                              |
| 缓存总不命中           | 基础层变化、`COPY . .` 过早、时间戳/文件顺序                                                                          |
| 多架构构建慢           | QEMU 模拟：使用原生 arm64 runner 或交叉编译（`--platform=$BUILDPLATFORM`），见 [交叉编译](0550_Tools_Dev_CrossCompile.md) |
| 推送限流（Docker Hub） | 登录、镜像缓存代理                                                                                             |
| 镜像过大             | 多阶段、清理缓存，见 [Alpine Linux](0480_Linux_Distro_Alpine.md)                                                |

自托管 CI 见 [自建 CI 服务器](0953_Linux_Practice_CIServer.md)；部署交付见 [GitOps
ArgoCD](0897_Linux_Cloud_GitOps.md)。

## Reference

  - [Docker Build](https://docs.docker.com/build/)
  - [Kaniko](https://github.com/GoogleContainerTools/kaniko)
