-----

| Title     | Linux Container Docker                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:59:59Z`                               |
| Updated @ | `2026-11-29T16:59:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/295) |

-----

# Docker 基础

Docker 把应用及其依赖打包成**镜像**，在隔离的**容器**中运行：不同应用互不干扰，开发、测试、生产环境一致，启动只需秒级。它依赖
Linux 内核的 [namespace](0411_Linux_Kernel_Container_Namespace.md) 和
[cgroup](0412_Linux_Kernel_Container_cgroupv2.md) 实现隔离与资源限制。

## 容器与虚拟机

``` mermaid
flowchart TD
    subgraph 虚拟机
      H1["宿主机 OS + Hypervisor"] --> G1["客户机 OS（完整内核）"] --> A1[应用]
    end
    subgraph 容器
      H2["宿主机 OS（共享内核）"] --> R["容器运行时 Docker"] --> A2["容器：应用 + 依赖库（无独立内核）"]
    end
```

图中：

  - 虚拟机每台带完整的客户机操作系统和内核，隔离强但启动慢、占用大，见 [KVM 与
    QEMU](0298_Linux_Virtualization_KVM.md)。
  - 容器**共享宿主机内核**，只隔离进程视图、文件系统、网络等，启动秒级、资源占用小，但隔离强度弱于虚拟机。
  - 关键结论：容器是"被隔离和限制资源的普通进程"，不是小型虚拟机。

| 对比   | 容器                                 | 虚拟机           |
| ---- | ---------------------------------- | ------------- |
| 启动速度 | 秒级甚至毫秒级                            | 分钟级           |
| 资源占用 | MB 级                               | GB 级（含完整 OS）  |
| 隔离强度 | 进程级（共享内核）                          | 硬件级（独立内核）     |
| 操作系统 | 必须与宿主机同一内核类型（Linux 容器跑在 Linux 内核上） | 可运行不同 OS      |
| 适用   | 微服务、CI、环境一致性                       | 强隔离、多租户、不同 OS |

## 安装

``` bash
# Ubuntu：官方便捷脚本（生产环境建议按官方文档添加仓库）
curl -fsSL https://get.docker.com | sudo sh        # curl 见 curl 文章
sudo systemctl enable --now docker                  # 见 systemctl 文章
sudo usermod -aG docker $USER                       # 免 sudo 使用（注意：docker 组等同 root 权限）
newgrp docker                                        # 或重新登录使组生效，见用户组文章
docker version && docker run --rm hello-world       # 验证
```

用户组变更见 [用户组与 id](0205_Linux_Group.md)；包源见 [APT
源](0119_Ubuntu_APT_Source.md)。

## 核心概念

| 概念            | 含义                                                                              |
| ------------- | ------------------------------------------------------------------------------- |
| 镜像（Image）     | 只读模板：文件系统分层 + 元数据（默认命令、环境变量等）                                                   |
| 容器（Container） | 镜像的运行实例：在镜像之上增加一层可写层，再加隔离                                                       |
| 仓库（Registry）  | 存放镜像的服务，如 Docker Hub、GHCR、私有 Harbor                                             |
| Dockerfile    | 描述如何构建镜像的脚本                                                                     |
| 卷（Volume）     | 容器外的持久化存储                                                                       |
| 网络            | 容器之间及与外界通信的虚拟网络，见 [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md) |
| Compose       | 用 YAML 编排多个容器                                                                   |

## 常用命令

``` bash
docker pull nginx:1.27                          # 下载镜像
docker images                                   # 本地镜像
docker run -d --name web -p 8080:80 nginx       # 后台运行，宿主机 8080 → 容器 80
docker run -it --rm ubuntu:24.04 bash           # 交互式一次性容器，退出即删除
docker ps                                       # 运行中的容器
docker ps -a                                    # 包括已停止的
docker logs -f web                              # 查看日志（实时）
docker exec -it web bash                        # 进入运行中的容器
docker stop web && docker rm web                # 停止并删除
docker rmi nginx                                # 删除镜像
docker inspect web                              # 详细配置（JSON，配合 jq）
docker stats                                    # 资源使用情况
docker system df                                # Docker 占用空间
docker system prune -a                          # 清理未使用的镜像/容器/缓存（谨慎）
```

`docker run` 常用选项：

| 选项                         | 含义                                                   |
| -------------------------- | ---------------------------------------------------- |
| `-d`                       | 后台运行                                                 |
| `-it`                      | 交互式 + 分配终端                                           |
| `--name`                   | 容器名称                                                 |
| `-p 宿主端口:容器端口`             | 端口映射                                                 |
| `-v 宿主目录:容器目录[:ro]`        | 挂载目录/卷                                               |
| `-e KEY=VALUE`             | 环境变量                                                 |
| `--rm`                     | 退出后自动删除容器                                            |
| `--restart unless-stopped` | 开机/异常后自动重启，见 [开机自启](0256_Linux_systemd_Autostart.md) |
| `--memory 512m --cpus 1.5` | 资源限制，基于 cgroup                                       |
| `--network`                | 指定网络                                                 |
| `--user`                   | 以指定用户运行（避免 root）                                     |

## 容器的生命周期

``` mermaid
stateDiagram-v2
    [*] --> Created: docker create
    Created --> Running: docker start
    [*] --> Running: docker run
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Stopped: docker stop / 进程退出
    Stopped --> Running: docker start
    Stopped --> [*]: docker rm
```

图中：

  - `docker run` 等于 create + start；容器内**主进程（PID 1）退出，容器就停止**。
  - `Stopped` 的容器仍保留其可写层和配置，`docker start` 可再次启动；`docker rm`
    才会删除其可写层，**容器内未挂载卷的数据随之丢失**。
  - 容器内 PID 1 不处理僵尸进程的问题见 [僵尸进程与孤儿进程](0250_Tools_Process_Zombie.md)（用
    `--init`）。

## 数据持久化

容器可写层是临时的，**重要数据必须放卷或挂载目录**：

``` bash
docker run -d -v mydata:/var/lib/mysql mysql          # 命名卷（Docker 管理，推荐）
docker run -d -v /srv/web:/usr/share/nginx/html:ro nginx    # 绑定挂载（宿主机目录）
docker volume ls
docker volume inspect mydata                           # 实际路径在 /var/lib/docker/volumes
```

SELinux 系统的绑定挂载要加 `:z`/`:Z`，见 [SELinux 与
AppArmor](0288_Security_SELinux.md)。

## 容器的限制与安全

  - 默认以 root 运行，建议用 `--user` 或在 Dockerfile 中 `USER`。
  - `docker` 组成员等同于 root，不要随意授权。
  - 避免 `--privileged`、不要挂载 `/var/run/docker.sock` 到不可信容器。
  - 只使用可信镜像，定期更新，扫描漏洞（`docker scout`、`trivy`）。
  - 防火墙：Docker 自己写 iptables 规则，会**绕过 ufw**对已发布端口的限制，见
    [防火墙](0271_Tools_Networks_Firewall.md)。
  - 资源：用 `--memory`、`--cpus` 防止单个容器拖垮主机，OOM 见 [OOM
    分析](0320_Linux_Perf_OOM.md)。

## 排错

``` bash
docker logs --tail 100 web           # 容器日志（stdout/stderr）
docker inspect -f '{{.State.ExitCode}}' web    # 退出码
docker events                         # 事件流
sudo journalctl -u docker -e          # Docker 守护进程日志，见 journalctl 文章
docker top web                        # 容器内进程
```

常见退出码：0 正常，1 应用错误，125 docker 命令错误，126/127 命令不能执行/找不到，137 被 SIGKILL（常为
OOM），143 SIGTERM，见 [信号详解](0249_Tools_Process_Signal.md)。

## 常见问题

1.  **`permission denied ... docker.sock`**：用户不在 docker 组，或组变更后未重新登录。
2.  **容器一启动就退出**：主进程结束了（前台进程不存在）；检查 `CMD`，用 `docker logs`。
3.  **端口无法访问**：容器内服务只监听 `127.0.0.1`（要 `0.0.0.0`）、端口映射写反、宿主机防火墙。
4.  **磁盘被占满**：`/var/lib/docker` 增长，`docker system df`、`prune` 清理，监控见 [du
    df](0226_Tools_File_DiskUsage.md)。
5.  **拉取镜像很慢/失败**：配置镜像加速或代理，见
    [代理总览](0080_Tools_Networks_Proxy.md)，`/etc/docker/daemon.json`。
6.  **容器内时间/时区不对**：`-e TZ=Asia/Shanghai` 或挂载 `/etc/localtime`，见 [时区与
    timedatectl](0279_Tools_OS_timedatectl.md)。

## 相关文章

  - [镜像与容器](0296_Linux_Container_Docker_Image.md)
  - [Docker 网络与存储](0297_Linux_Container_Docker_NetworkStorage.md)
  - [namespace](0411_Linux_Kernel_Container_Namespace.md)、[cgroup
    v2](0412_Linux_Kernel_Container_cgroupv2.md)
  - [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md)
