-----

| Title     | Linux Cloud GitOps                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:33Z`                               |
| Updated @ | `2026-12-07T03:41:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/897) |

-----

# GitOps ArgoCD

**GitOps** 把 **Git 仓库作为唯一事实来源**：期望状态（K8s 清单/Helm/Kustomize）存于
Git，**控制器持续把集群状态调和到 Git**。**Argo CD** 与 **Flux** 是主流实现。所有变更经
**Pull Request 评审**，天然带来**审计、回滚、一致性**。

## 原则与对比

| 传统 CI/CD（push）               | **GitOps（pull）**       |
| ---------------------------- | ---------------------- |
| CI 流水线持有集群凭据，`kubectl apply` | **集群内控制器拉取 Git**，凭据不外泄 |
| 状态漂移无人发现                     | **持续调和**，漂移自动修复/告警     |
| 回滚靠重新跑流水线                    | **`git revert`** 即回滚   |
| 审计分散                         | Git 历史即审计              |

``` mermaid
flowchart LR
    D["开发者 PR 修改 manifests 或 Helm values"] --> G["Git 仓库 评审 合并"]
    CI["CI 构建镜像 推送 Harbor 更新 镜像 tag 提交到 配置仓库"] --> G
    G --> A["Argo CD 控制器 拉取 渲染 对比 live 状态"]
    A -->|Sync 自动或手动| K["Kubernetes 集群"]
    K -->|状态 健康 OutOfSync| A
```

图中：CI 只负责**构建镜像并更新 Git**，Argo CD 在集群内**检测差异并同步**；分离了"构建"和"部署"，见 [GitHub
Actions](0898_Linux_Cloud_GHActions.md)、[镜像构建
CI](0900_Linux_Cloud_ImageCI.md)、[镜像仓库
Harbor](0893_Linux_Cloud_Harbor.md)。

## Argo CD 使用

``` bash
kubectl create ns argocd ; kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d
argocd login argocd.example.com ; argocd app list ; argocd app sync web ; argocd app diff web ; argocd app rollback web <id>
```

``` yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: web, namespace: argocd }
spec:
  project: default
  source: { repoURL: https://git.example.com/ops/apps.git, targetRevision: main, path: web/overlays/prod }   # Kustomize / Helm / 纯 YAML
  destination: { server: https://kubernetes.default.svc, namespace: web }
  syncPolicy:
    automated: { prune: true, selfHeal: true }          # 自动同步、删除多余资源、自愈（手工改动被还原）
    syncOptions: [CreateNamespace=true]
```

| 概念                           | 说明                                                |
| ---------------------------- | ------------------------------------------------- |
| Application / ApplicationSet | 一个应用 / 模板批量生成（多集群、多环境、目录/PR 生成器）                  |
| Sync / Health / OutOfSync    | 同步状态与资源健康                                         |
| App of Apps                  | 一个根 Application 管理一批 Application                  |
| Sync Waves / Hooks           | 顺序（CRD → 应用）、PreSync 迁移任务                         |
| Project                      | RBAC 与可部署范围                                       |
| 对比 Flux                      | Flux 更"控制器原生"（CRD 组合），Argo 有强 UI 与 ApplicationSet |

## 仓库组织

| 模式                | 说明                                                                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------- |
| **应用仓库 与 配置仓库分离** | 代码在 A 仓库，部署清单在 B 仓库，镜像 tag 通过 CI 自动 PR                                                                        |
| 目录按环境             | `base/` + `overlays/{dev,stage,prod}`（Kustomize）或 `values-prod.yaml`（Helm，见 [Helm](0892_Linux_Cloud_Helm.md)） |
| 晋升                | dev → stage → prod 用 PR/自动化工具（`argocd-image-updater`、Renovate）                                                |
| 机密                | 不入 Git 明文：**Sealed Secrets / SOPS / External Secrets / Vault**                                                |

## 实践要点

1.  **`selfHeal` 与 `prune`** 让集群与 Git 一致；紧急手工改动要同步回 Git。
2.  保护 `main` 分支（必须评审）；Argo 用只读部署密钥。
3.  渐进发布：**Argo Rollouts**（金丝雀/蓝绿、指标分析，见 [Prometheus 与
    Grafana](0630_Linux_Ops_Prometheus.md)）。
4.  多集群：Argo 管理多个 `destination`；注意网络与凭据。
5.  监控同步失败与漂移，接 [告警与通知](0633_Linux_Ops_Alerting.md)。

## 排错

| 现象                      | 原因                                              |
| ----------------------- | ----------------------------------------------- |
| 一直 OutOfSync            | 控制器改写字段（HPA 改 replicas）：`ignoreDifferences`     |
| Sync 失败 `CRD not found` | 顺序，使用 sync-wave，或 `SkipDryRunOnMissingResource` |
| 渲染失败                    | Helm/Kustomize 版本或路径，`argocd app manifests`     |
| 私有仓库拉取失败                | 仓库凭据（SSH key/token）                             |
| 资源被反复删除/创建              | 与其他控制器冲突、所有者引用                                  |

## Reference

  - [Argo CD](https://argo-cd.readthedocs.io/)
  - [OpenGitOps](https://opengitops.dev/)
