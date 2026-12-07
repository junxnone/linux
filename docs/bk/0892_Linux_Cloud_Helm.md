-----

| Title     | Linux Cloud Helm                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:54:58Z`                               |
| Updated @ | `2026-12-07T03:41:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/892) |

-----

# Helm

**Helm** 是 Kubernetes 的**包管理器**：把一组 YAML **模板化打包为 Chart**，用 **values**
参数化，一条命令**安装、升级、回滚**应用（**Release**）。

## 概念

| 概念               | 说明                                                                        |
| ---------------- | ------------------------------------------------------------------------- |
| Chart            | 目录/压缩包：模板 + 默认 values + 元数据                                               |
| Release          | Chart 在集群中的一次安装实例（有版本号历史）                                                 |
| Repository / OCI | Chart 仓库（HTTP 或 OCI registry，见 [镜像仓库 Harbor](0893_Linux_Cloud_Harbor.md)） |
| values           | 配置参数，`-f values.yaml`、`--set k=v`                                         |

``` bash
helm repo add bitnami https://charts.bitnami.com/bitnami ; helm repo update ; helm search repo nginx
helm install web bitnami/nginx -n demo --create-namespace -f my-values.yaml --set replicaCount=3
helm list -A ; helm status web -n demo ; helm get values web -n demo ; helm get manifest web -n demo
helm upgrade web bitnami/nginx -n demo -f my-values.yaml          # 升级
helm history web -n demo ; helm rollback web 1 -n demo            # 回滚
helm uninstall web -n demo
helm template web bitnami/nginx -f my-values.yaml | kubectl apply --dry-run=client -f -   # 本地渲染
helm install --dry-run --debug web ./mychart ; helm lint ./mychart
```

## Chart 结构

``` text
mychart/
├── Chart.yaml          # name version appVersion dependencies
├── values.yaml         # 默认值
├── templates/
│   ├── deployment.yaml ├── service.yaml ├── _helpers.tpl ├── NOTES.txt └── tests/
└── charts/             # 子 chart
```

``` yaml
# templates/deployment.yaml（Go 模板 + Sprig 函数）
apiVersion: apps/v1
kind: Deployment
metadata: { name: {{ include "mychart.fullname" . }} }
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
          {{- if .Values.resources }}
          resources: {{- toYaml .Values.resources | nindent 12 }}
          {{- end }}
```

``` mermaid
flowchart LR
    A["Chart 模板 + values"] --> B["helm 渲染 Go template"]
    B --> C["Kubernetes YAML 清单"]
    C --> D["kubectl apply 到 API Server 并记录 Release Secret"]
    D --> E["升级 对比差异 三方合并 回滚到历史版本"]
```

图中：Helm 3 **无服务端（无 Tiller）**，Release 状态存为集群里的 Secret；升级做三方合并，回滚恢复历史清单。

## 最佳实践

1.  **固定 Chart 与镜像版本**，不用 `latest`；values 纳入 Git，见 [GitOps
    ArgoCD](0897_Linux_Cloud_GitOps.md)。
2.  密钥不进 values：用 External Secrets/SOPS/sealed-secrets。
3.  `helm diff upgrade`（插件）先看变更。
4.  钩子（`helm.sh/hook: pre-upgrade`）做迁移任务；`helm test`。
5.  对比 Kustomize：Helm 重模板化分发，Kustomize 重叠加补丁，可组合使用。
6.  Chart 安全扫描（`kubeconform`、Trivy），见 [Trivy
    镜像扫描](0916_Linux_Security_Trivy.md)。

## 排错

| 现象                                              | 处理                                              |
| ----------------------------------------------- | ----------------------------------------------- |
| `UPGRADE FAILED: another operation in progress` | 上次中断，`helm rollback` 或删除 pending release Secret |
| 模板报 `nil pointer evaluating`                    | values 缺字段，用 `default`/`required`               |
| 资源已存在                                           | 非 Helm 管理的同名资源，加 annotation 接管                  |
| CRD 升级不生效                                       | Helm 不升级 `crds/` 目录中的 CRD，需单独 apply             |

## Reference

  - [Helm 文档](https://helm.sh/docs/)
