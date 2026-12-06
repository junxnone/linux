-----

| Title     | Linux Kernel UserNS                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:58:44Z`                               |
| Updated @ | `2026-12-06T03:58:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/768) |

-----

# user namespace

**user namespace** 隔离**用户/组 ID 与 capabilities**：命名空间内的 UID
0（root）可以映射为宿主上的**普通 UID**。因此**非特权用户**也能创建容器并在其中"成为
root"，是 **rootless 容器**（Podman、rootless
Docker）和沙箱（Chrome、Flatpak）的基础。命名空间总览见
[namespace](0411_Linux_Kernel_Container_Namespace.md)。

## 映射

``` bash
unshare -U -r bash                           # 新 user ns，把当前 UID 映射为 ns 内 root
id ; cat /proc/self/uid_map                  # 0  1000  1     内部 0 ↔ 外部 1000，长度 1
cat /proc/self/gid_map ; cat /proc/self/setgroups
# 多 ID 映射需要 newuidmap（读取 /etc/subuid /etc/subgid）
grep $USER /etc/subuid                       # alice:100000:65536
unshare --map-users=auto --map-groups=auto ...
```

`uid_map` 每行：`ns内起始ID 外部起始ID 长度`。

``` mermaid
flowchart LR
    A["容器内 UID 0 root"] --> B["内核 映射表 uid_map"]
    B --> C["宿主 UID 100000 无特权"]
    D["容器内 UID 1000"] --> B
    B --> E["宿主 UID 101000"]
```

图中：权限检查时内核把命名空间内的 ID **转换**为初始命名空间的 ID；容器 root
对宿主文件系统与设备**没有特权**，即使逃逸也只是普通用户。

## capabilities 的范围

在 user ns 内获得的 capabilities **只对该命名空间拥有的资源有效**：可以在自己的
mount/net/pid/uts/ipc/cgroup ns 中管理（挂载
tmpfs、配置网络、`CAP_SYS_ADMIN`），但不能：加载内核模块、访问
`/dev/mem`、修改宿主网络、`mknod` 任意设备。capabilities 见
[capabilities](0413_Linux_Kernel_Container_Capabilities.md)。

## 使用与限制

| 项目          | 说明                                                                                                                                 |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 启用          | `sysctl user.max_user_namespaces`（默认很大）；Debian/Ubuntu 可有 `kernel.unprivileged_userns_clone`，Ubuntu 23.10+ 通过 AppArmor 限制非特权 userns |
| rootless 容器 | `podman run`，见 [Podman](0613_Linux_Container_Podman.md)                                                                            |
| 文件所有权       | 镜像里 root 所有文件在宿主是 100000 等 UID；`chown` 需要映射范围；bind mount 注意 **idmapped mounts**（5.12+）做动态映射                                        |
| 嵌套          | 可以多层 user ns                                                                                                                       |
| 网络          | 需要 slirp4netns/pasta 提供用户态网络，或配 veth（需特权）                                                                                          |
| 安全          | **攻击面增大**：许多内核漏洞通过非特权 userns 获得 `CAP_NET_ADMIN` 等触发；部分发行版默认限制                                                                      |
| 存储          | overlayfs 在 userns 内需 5.11+，旧版用 fuse-overlayfs，见 [FUSE](0744_Linux_Kernel_FUSE.md)                                                 |

``` bash
sudo sysctl user.max_user_namespaces=0                 # 禁用（影响 rootless 容器、Chrome 沙箱）
lsns -t user ; ls -l /proc/<PID>/ns/user
sudo nsenter -t <PID> -U -m -n bash
```

## 与 Docker 默认模型

传统 Docker 容器内 root == 宿主 root（靠 capabilities/seccomp/LSM 限制）。启用
`userns-remap`（`/etc/docker/daemon.json`）或使用 rootless 模式后，容器 root 映射为无特权
UID，见 [Docker 基础](0295_Linux_Container_Docker.md)。

## Reference

  - `man 7 user_namespaces`
  - [rootless containers](https://rootlesscontaine.rs/)
