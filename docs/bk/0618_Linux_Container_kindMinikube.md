-----

| Title     | Linux Container kindMinikube                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:31Z`                               |
| Updated @ | `2026-12-06T03:18:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/618) |

-----

# kind 与 minikube

本地学习 Kubernetes 不需要多台机器：**kind**（Kubernetes IN Docker，用容器当节点）和
**minikube**（单节点虚拟机/容器集群）可以在笔记本上快速拉起集群。概念见 [Kubernetes
入门](0617_Linux_Container_Kubernetes.md)。

## 对比

| 项目   | kind                 | minikube                                        |
| ---- | -------------------- | ----------------------------------------------- |
| 实现   | 每个节点是一个 Docker 容器    | 虚拟机（KVM/VirtualBox）或 Docker 容器                  |
| 多节点  | 容易，配置文件              | 支持，较慢                                           |
| 启动速度 | 快（十几秒）               | 较慢                                              |
| 插件   | 需手动装                 | `minikube addons` 一键（ingress、dashboard、metrics） |
| 适合   | CI、测试 Operator、多节点实验 | 初学、使用 addons                                    |
| 负载均衡 | 需 MetalLB            | `minikube tunnel`                               |

## kind

``` bash
# 安装 kubectl 与 kind 后
cat > kind.yaml <<'EOF'
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings: [{ containerPort: 30080, hostPort: 8080 }]
  - role: worker
  - role: worker
EOF
kind create cluster --name dev --config kind.yaml
kubectl cluster-info --context kind-dev
kind load docker-image myapp:1.0 --name dev       # 把本地镜像导入集群
kind get clusters ; kind delete cluster --name dev
```

## minikube

``` bash
minikube start --driver=docker --cpus=4 --memory=8g
minikube status ; minikube dashboard
minikube addons list ; minikube addons enable ingress metrics-server
minikube service web --url                         # 暴露 NodePort 服务
minikube tunnel                                    # 为 LoadBalancer 分配地址
minikube image load myapp:1.0
minikube ssh ; minikube stop ; minikube delete
```

## 结构

``` mermaid
flowchart LR
    A["kind 主机 Docker"] --> B["容器 control-plane kubelet containerd"]
    A --> C["容器 worker1"]
    A --> D["容器 worker2"]
    E["kubectl"] --> B
```

图中：kind 把每个 K8s 节点跑成一个特权容器，里面再运行 kubelet 与 containerd，所以一台机器就能模拟多节点集群。

## 常见问题

  - 镜像拉取慢：配置镜像加速，或先 `docker pull` 再 `kind load`，见
    [国内镜像源配置](0484_Linux_Install_Mirror.md)。
  - 内存不足：Docker 限制或宿主内存不够，调整 `--memory`。
  - inotify 限制（kind 多节点报 `too many open files`）：`sudo sysctl
    fs.inotify.max_user_watches=524288
    fs.inotify.max_user_instances=512`，见 [inotify
    文件监控](0522_Tools_File_inotify.md)。

## 其他

`k3s`（轻量、适合边缘）、`k3d`（k3s in Docker）、`microk8s`、Docker Desktop 内置 K8s。

## Reference

  - [kind](https://kind.sigs.k8s.io/)
  - [minikube](https://minikube.sigs.k8s.io/docs/)
