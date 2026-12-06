-----

| Title     | Linux Container Podman                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:17:56Z`                               |
| Updated @ | `2026-12-06T03:17:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/613) |

-----

# Podman

**Podman** 是无守护进程（daemonless）、可**无 root 运行**的容器引擎，命令与 Docker 基本兼容（`alias
docker=podman`）。RHEL/Fedora 默认使用，支持 **Pod**（Kubernetes 同款概念）和 systemd
集成。

## 与 Docker 对比

| 项目       | Docker               | Podman                              |
| -------- | -------------------- | ----------------------------------- |
| 架构       | `dockerd` 守护进程（root） | 无守护进程，fork/exec 模型                  |
| rootless | 支持但较晚                | 原生支持，默认推荐                           |
| Pod      | 无                    | 有，可生成 K8s YAML                      |
| systemd  | 需 Docker 服务          | `podman generate systemd`、Quadlet   |
| Compose  | docker compose       | `podman compose` / `podman-compose` |
| 镜像构建     | BuildKit             | Buildah                             |

## 使用

``` bash
sudo apt install podman
podman run -d --name web -p 8080:80 docker.io/library/nginx
podman ps ; podman logs web ; podman exec -it web sh
podman images ; podman pull alpine ; podman build -t app .
podman stop web && podman rm web
# Pod：共享网络命名空间的一组容器
podman pod create --name mypod -p 8080:80
podman run -d --pod mypod nginx
podman generate kube mypod > mypod.yaml        # 导出 K8s YAML
podman play kube mypod.yaml
```

## rootless 原理

``` mermaid
flowchart LR
    A["普通用户 UID 1000"] --> B["user namespace 映射 容器内 root 到 宿主 1000"]
    B --> C["subuid subgid 范围映射其他 UID"]
    C --> D["slirp4netns 或 pasta 用户态网络"]
    D --> E["fuse-overlayfs 或 原生 overlay 存储"]
```

图中：容器里的 root 在宿主上只是普通用户，大幅降低容器逃逸风险；代价是低端口绑定、部分网络特性受限。

``` bash
grep $USER /etc/subuid /etc/subgid
sysctl net.ipv4.ip_unprivileged_port_start=80      # 允许 rootless 绑定 80
podman unshare cat /proc/self/uid_map
```

## systemd 集成（Quadlet）

``` ini
# ~/.config/containers/systemd/web.container
[Container]
Image=docker.io/library/nginx:1.27
PublishPort=8080:80
[Service]
Restart=always
[Install]
WantedBy=default.target
```

``` bash
systemctl --user daemon-reload && systemctl --user start web
loginctl enable-linger $USER
```

对应 [用户级 service](0565_Linux_systemd_User.md)。

## 注意

  - 镜像默认完全限定名需要 `docker.io/` 前缀，或配置 `/etc/containers/registries.conf`。
  - 存储位置：rootless `~/.local/share/containers`。
  - 容器基础理论见
    [namespace](0411_Linux_Kernel_Container_Namespace.md)、[cgroup
    v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## Reference

  - [Podman 文档](https://docs.podman.io/)
