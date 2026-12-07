-----

| Title     | Linux Container containerd                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:18:03Z`                               |
| Updated @ | `2026-12-07T03:42:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/614) |

-----

# containerd 与 nerdctl

**containerd** 是工业级容器运行时（CNCF 毕业项目），负责镜像拉取、存储、容器生命周期；Docker、Kubernetes
底层都用它。**nerdctl** 是与 Docker CLI 兼容的 containerd 命令行。理解它们有助于看清容器栈。

## 容器栈

``` mermaid
flowchart TD
    A["docker CLI / nerdctl / kubectl"] --> B["dockerd 或 kubelet CRI"]
    B --> C["containerd 镜像 快照 容器管理"]
    C --> D["containerd-shim 每个容器一个"]
    D --> E["runc OCI 运行时 创建 namespace cgroup"]
    E --> F["容器进程"]
```

图中：上层调用 containerd；containerd 通过 shim 调用 **runc** 创建容器；shim 让 containerd
重启时容器不受影响。Docker 与 K8s 是 containerd 的不同客户端。runc 见 [runc 与 OCI
运行时](0770_Linux_Kernel_runc.md)。

## 安装与使用

``` bash
sudo apt install containerd
sudo mkdir -p /etc/containerd && containerd config default | sudo tee /etc/containerd/config.toml
# 使用 systemd cgroup（K8s 推荐）：SystemdCgroup = true
sudo systemctl enable --now containerd
# ctr：底层调试工具
sudo ctr images pull docker.io/library/alpine:latest
sudo ctr run --rm -t docker.io/library/alpine:latest demo sh
sudo ctr containers ls ; sudo ctr tasks ls
sudo ctr -n k8s.io containers ls          # K8s 使用 k8s.io 命名空间
# crictl：CRI 调试
sudo crictl ps ; sudo crictl images ; sudo crictl logs <id>
```

## nerdctl（Docker 兼容）

``` bash
nerdctl run -d --name web -p 8080:80 nginx
nerdctl ps ; nerdctl logs web ; nerdctl exec -it web sh
nerdctl compose up -d                    # 兼容 compose 文件
nerdctl build -t app .                   # 需要 buildkitd
nerdctl --namespace k8s.io images
```

支持镜像懒加载（stargz）、镜像加密、rootless 等 Docker 没有的特性。

## 命名空间

containerd 内部的**命名空间**与 Linux namespace
不同，用来隔离不同客户端的资源：`default`（ctr/nerdctl）、`moby`（Docker）、`k8s.io`（Kubernetes）。

## 镜像加速配置

``` toml
# /etc/containerd/config.toml (v2)
[plugins."io.containerd.grpc.v1.cri".registry]
  config_path = "/etc/containerd/certs.d"
# /etc/containerd/certs.d/docker.io/hosts.toml
server = "https://registry-1.docker.io"
[host."https://mirror.example.com"]
  capabilities = ["pull", "resolve"]
```

## 选择

| 场景              | 选择                                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| 开发机             | Docker Desktop / [Docker 基础](0295_Linux_Container_Docker.md) / [Podman](0613_Linux_Container_Podman.md) |
| Kubernetes 节点   | containerd（Docker shim 已移除）                                                                             |
| 不依赖 Docker 的服务器 | containerd + nerdctl                                                                                    |

## Reference

  - [containerd](https://containerd.io/)
  - [nerdctl](https://github.com/containerd/nerdctl)
