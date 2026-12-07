-----

| Title     | Linux Container Kubernetes                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:24Z`                               |
| Updated @ | `2026-12-07T03:42:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/617) |

-----

# Kubernetes 入门

**Kubernetes（K8s）**
是容器编排系统：自动部署、扩缩容、自愈、滚动升级、服务发现与负载均衡。它管理的是**期望状态**：你声明想要什么，控制器不断把实际状态调整到期望状态。

## 架构

``` mermaid
flowchart TD
    subgraph CP["控制平面"]
      API["kube-apiserver 唯一入口"]
      ETCD["etcd 集群状态"]
      SCH["scheduler 调度"]
      CM["controller-manager 控制循环"]
    end
    subgraph N1["工作节点"]
      KL["kubelet"]
      KP["kube-proxy"]
      CR["containerd"]
      P1["Pod 容器"]
    end
    U["kubectl 用户"] --> API
    API --> ETCD
    SCH --> API
    CM --> API
    KL --> API
    KL --> CR --> P1
```

图中：所有组件通过 **apiserver** 通信，状态存储在 **etcd**；scheduler 为 Pod
选择节点，controller 持续对账；节点上的 **kubelet** 通过容器运行时（见 [containerd 与
nerdctl](0614_Linux_Container_containerd.md)）启动 Pod。

## 核心对象

| 对象                 | 说明                                            |
| ------------------ | --------------------------------------------- |
| Pod                | 最小调度单位，一组共享网络/存储的容器                           |
| Deployment         | 管理无状态应用的副本与滚动更新                               |
| StatefulSet        | 有状态应用（稳定网络标识、持久卷）                             |
| DaemonSet          | 每个节点一个 Pod（日志、监控代理）                           |
| Job / CronJob      | 一次性 / 定时任务                                    |
| Service            | 稳定的访问入口与负载均衡（ClusterIP/NodePort/LoadBalancer） |
| Ingress            | HTTP 路由入口                                     |
| ConfigMap / Secret | 配置 / 敏感信息                                     |
| PV / PVC           | 持久卷与申请                                        |
| Namespace          | 逻辑隔离                                          |

## 示例

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: web }
spec:
  replicas: 3
  selector: { matchLabels: { app: web } }
  template:
    metadata: { labels: { app: web } }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports: [{ containerPort: 80 }]
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
          readinessProbe: { httpGet: { path: /, port: 80 } }
---
apiVersion: v1
kind: Service
metadata: { name: web }
spec:
  selector: { app: web }
  ports: [{ port: 80, targetPort: 80 }]
```

``` bash
kubectl apply -f web.yaml
kubectl get pods -o wide ; kubectl get svc,deploy
kubectl describe pod web-xxxx ; kubectl logs -f deploy/web
kubectl exec -it web-xxxx -- sh
kubectl scale deploy web --replicas=5
kubectl rollout status deploy/web ; kubectl rollout undo deploy/web
kubectl port-forward svc/web 8080:80
kubectl top pods                       # 需 metrics-server
```

## 学习路径

1.  先掌握 Docker/[Dockerfile](0612_Linux_Container_Dockerfile.md)。
2.  本地用 [kind 与 minikube](0618_Linux_Container_kindMinikube.md) 起集群。
3.  学 Pod → Deployment → Service → ConfigMap/Secret → Ingress → PV。
4.  再学 [CNI 网络](0771_Linux_Cloud_CNI.md)、[CSI
    存储](0891_Linux_Cloud_CSI.md)、Helm、RBAC、监控。

## Reference

  - [Kubernetes 文档](https://kubernetes.io/docs/home/)
