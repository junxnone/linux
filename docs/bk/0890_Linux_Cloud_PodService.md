-----

| Title     | Linux Cloud PodService                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:54:44Z`                               |
| Updated @ | `2026-12-07T03:41:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/890) |

-----

# Pod 与 Service

**Pod** 是 Kubernetes 最小调度单位：一组**共享网络命名空间与存储卷**的容器。**Service** 为一组 Pod
提供**稳定的虚拟 IP 与负载均衡**，解决 Pod IP 易变的问题。架构见 [Kubernetes
入门](0617_Linux_Container_Kubernetes.md)。

## Pod

``` yaml
apiVersion: v1
kind: Pod
metadata: { name: web, labels: { app: web } }
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports: [{ containerPort: 80 }]
      resources: { requests: { cpu: 100m, memory: 128Mi }, limits: { memory: 256Mi } }
      readinessProbe: { httpGet: { path: /, port: 80 }, periodSeconds: 5 }
      livenessProbe:  { httpGet: { path: /, port: 80 }, initialDelaySeconds: 10 }
    - name: sidecar
      image: busybox
      command: ["sh","-c","tail -f /var/log/app.log"]
      volumeMounts: [{ name: logs, mountPath: /var/log }]
  initContainers: [{ name: init, image: busybox, command: ["sh","-c","sleep 2"] }]
  volumes: [{ name: logs, emptyDir: {} }]
```

| 概念             | 说明                                                                                                 |
| -------------- | -------------------------------------------------------------------------------------------------- |
| 共享网络           | Pod 内容器共用同一 IP，用 `localhost` 通信（"pause" 容器持有 netns），见 [网络命名空间实验](0586_Tools_Networks_Netns.md)     |
| 共享卷            | `emptyDir`、ConfigMap、PVC，见 [CSI 存储](0891_Linux_Cloud_CSI.md)                                       |
| initContainers | 按序先于主容器运行                                                                                          |
| 探针             | `liveness`（失败重启）、`readiness`（失败摘出 Service）、`startup`                                               |
| 重启策略           | `Always/OnFailure/Never`                                                                           |
| QoS            | `Guaranteed/Burstable/BestEffort`，决定驱逐与 OOM 优先级，见 [容器 OOM 案例](0697_Linux_Perf_CaseContainerOOM.md) |

## Service 类型

| 类型                              | 说明                                  |
| ------------------------------- | ----------------------------------- |
| **ClusterIP**（默认）               | 集群内虚拟 IP                            |
| **NodePort**                    | 每节点开放 30000–32767 端口转发到 Service     |
| **LoadBalancer**                | 云厂商 LB（或 MetalLB）                   |
| **ExternalName**                | DNS CNAME                           |
| **Headless**（`clusterIP: None`） | 不做负载均衡，DNS 直接返回 Pod IP（StatefulSet） |

``` yaml
apiVersion: v1
kind: Service
metadata: { name: web }
spec:
  selector: { app: web }                 # 通过标签选择后端 Pod → 自动维护 EndpointSlice
  ports: [{ port: 80, targetPort: 80 }]
```

``` mermaid
flowchart LR
    C["客户端 Pod 访问 web:80 CoreDNS 解析为 ClusterIP"] --> K["节点内核 kube-proxy 规则 iptables IPVS 或 eBPF"]
    K -->|DNAT 轮询| P1["Pod 10.1.1.5"]
    K --> P2["Pod 10.1.2.7"]
    E["EndpointSlice 控制器 只含 Ready 的 Pod"] -.更新规则.-> K
```

图中：ClusterIP 是**虚拟地址**，由节点上的 **kube-proxy**（或 Cilium eBPF）通过 **DNAT**
随机/轮询分发到后端 Pod；只有通过 readiness 的 Pod 在 EndpointSlice 中。DNAT 依赖
[conntrack 排查](0666_Linux_Perf_Conntrack.md)。

## 常用命令

``` bash
kubectl get pods -o wide ; kubectl describe pod web ; kubectl logs web -c nginx -f ; kubectl exec -it web -- sh
kubectl get svc,endpointslices ; kubectl run tmp --rm -it --image=busybox -- wget -qO- web
kubectl port-forward svc/web 8080:80 ; kubectl get pod web -o jsonpath='{.status.podIP}'
kubectl debug -it web --image=nicolaka/netshoot --target=nginx           # 临时调试容器
sudo iptables -t nat -S | grep -E 'KUBE-SVC|KUBE-SEP' | head ; sudo ipvsadm -Ln
```

## 排错

| 现象                 | 原因                                                                                                        |
| ------------------ | --------------------------------------------------------------------------------------------------------- |
| Pod `Pending`      | 资源不足、调度约束（taint、affinity）、PVC 未绑定                                                                         |
| `CrashLoopBackOff` | 应用退出：`logs --previous`、探针过严                                                                               |
| `ImagePullBackOff` | 镜像名/仓库认证，见 [镜像仓库 Harbor](0893_Linux_Cloud_Harbor.md)                                                      |
| Service 无响应        | 标签不匹配（Endpoints 为空）、readiness 失败、`targetPort` 错、NetworkPolicy、CNI，见 [容器网络模型 CNI](0771_Linux_Cloud_CNI.md) |
| DNS 失败             | CoreDNS 状态、`ndots:5` 导致慢查询                                                                                |

## Reference

  - [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
  - [Service](https://kubernetes.io/docs/concepts/services-networking/service/)
