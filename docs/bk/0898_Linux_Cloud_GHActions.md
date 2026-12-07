-----

| Title     | Linux Cloud GHActions                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:40Z`                               |
| Updated @ | `2026-12-07T03:41:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/898) |

-----

# GitHub Actions

**GitHub Actions** 是 GitHub 内置的 **CI/CD**：工作流用 **YAML**
定义，由**事件（push、PR、定时、手动）**触发，在 **runner**（GitHub
托管或自托管）上运行 **Job → Step**，并有庞大的**可复用 Action 生态**。

## 工作流示例

``` yaml
# .github/workflows/ci.yml
name: CI
on:
  push: { branches: [main] }
  pull_request:
  workflow_dispatch:
  schedule: [{ cron: "0 3 * * 1" }]       # 每周一 03:00 UTC
concurrency: { group: ci-${{ github.ref }}, cancel-in-progress: true }
permissions: { contents: read }           # 最小权限
jobs:
  test:
    runs-on: ubuntu-latest
    strategy: { matrix: { python: ["3.11", "3.12"] } }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "${{ matrix.python }}", cache: pip }
      - run: pip install -r requirements.txt && pytest -q
  docker:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions: { contents: read, packages: write, id-token: write }
    steps:
      - uses: actions/checkout@v4
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with: { registry: ghcr.io, username: "${{ github.actor }}", password: "${{ secrets.GITHUB_TOKEN }}" }
      - uses: docker/build-push-action@v6
        with: { push: true, tags: "ghcr.io/${{ github.repository }}:${{ github.sha }}", cache-from: type=gha, cache-to: "type=gha,mode=max" }
```

## 概念

| 概念                | 说明                                                                                  |
| ----------------- | ----------------------------------------------------------------------------------- |
| workflow          | `.github/workflows/*.yml` 的一个流程                                                     |
| event（`on`）       | `push`、`pull_request`、`release`、`schedule`、`workflow_dispatch`、`workflow_call`（可复用） |
| job               | 一组 step，在同一 runner；默认**并行**，`needs` 定义依赖                                            |
| step              | `uses:`（Action）或 `run:`（shell）                                                      |
| runner            | `ubuntu-latest` 等托管虚拟机；**自托管 runner**（自己的机器/K8s ARC）                                |
| matrix            | 多版本/多平台并行                                                                           |
| artifacts / cache | 产物传递 / 依赖缓存（`actions/cache`）                                                        |
| secrets / vars    | 密钥与变量，`environments`（审批、保护规则）                                                       |
| `GITHUB_TOKEN`    | 自动生成的短期令牌，权限由 `permissions` 控制                                                      |

``` mermaid
flowchart LR
    E["事件 push PR 定时"] --> W["工作流 yaml"]
    W --> J1["job test 矩阵并行"]
    W --> J2["job build needs test"]
    J2 --> J3["job deploy 环境审批"]
    J1 -.产物 缓存.-> J2
```

图中：事件触发工作流；job 默认并行，`needs` 形成 DAG；`environment` 可加人工审批与分支保护后再部署。

## 安全最佳实践

| 实践                           | 说明                                                                                                                  |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **最小权限**                     | 顶层 `permissions: contents: read`，按 job 提升                                                                           |
| **固定 Action 版本到 commit SHA** | `uses: actions/checkout@<sha>`，防供应链攻击                                                                               |
| **OIDC 联合身份**                | `id-token: write` 向云平台换**短期凭据**，不存长期云密钥                                                                             |
| 不信任 PR 输入                    | `pull_request_target` 与 `${{ github.event.pull_request.title }}` 注入脚本风险；用环境变量传入                                     |
| fork PR                      | 默认无 secrets；自托管 runner 不要用于公开仓库                                                                                     |
| 签名与溯源                        | cosign、`actions/attest-build-provenance`，见 [cosign 签名](0917_Linux_Security_cosign.md)、[SBOM](0918_Security_SBOM.md) |
| 依赖更新                         | Dependabot/Renovate 更新 Action 版本                                                                                    |

## 自托管 Runner

``` bash
./config.sh --url https://github.com/org/repo --token <TOKEN> --labels linux,gpu ; sudo ./svc.sh install && sudo ./svc.sh start
# Kubernetes：Actions Runner Controller（ARC）按需弹性创建 runner pod
```

适合：内网部署、GPU/ARM 构建、缓存本地化。**临时（ephemeral）runner**、隔离容器，见 [自建 CI
服务器](0953_Linux_Practice_CIServer.md)。

## 本地与调试

``` bash
act -j test                                  # nektos/act 本地运行（Docker）
gh workflow list ; gh run list ; gh run view --log-failed ; gh workflow run ci.yml -f env=prod
# 调试：ACTIONS_STEP_DEBUG=true（secret）、tmate 会话
```

## 常见问题

| 现象                                       | 处理                                                         |
| ---------------------------------------- | ---------------------------------------------------------- |
| `Resource not accessible by integration` | `permissions` 不足                                           |
| 缓存没命中                                    | key 不稳定；`restore-keys`                                     |
| 运行慢/排队                                   | 并发限制、矩阵过大；使用缓存、自托管                                         |
| 秘密泄露到日志                                  | 自动掩码仅对已知 secret；避免 `echo`、`set -x`                         |
| 定时任务不触发                                  | 仓库 60 天无活动会被禁用                                             |
| 部署到 K8s                                  | 推荐 GitOps 拉取，见 [GitOps ArgoCD](0897_Linux_Cloud_GitOps.md) |

## Reference

  - [GitHub Actions 文档](https://docs.github.com/actions)
