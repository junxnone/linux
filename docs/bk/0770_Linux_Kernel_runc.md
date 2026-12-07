-----

| Title     | Linux Kernel runc                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:58:58Z`                               |
| Updated @ | `2026-12-07T03:56:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/770) |

-----

# runc 与 OCI 运行时

**OCI（Open Container Initiative）** 规定了容器的**镜像格式**与**运行时规范**；**runc**
是其参考实现：根据 **bundle**（根文件系统 + `config.json`）调用内核的
namespace、cgroup、capabilities、seccomp
等创建容器进程。Docker、containerd、CRI-O、Podman 底层都用它。容器栈见
[containerd 与 nerdctl](0614_Linux_Container_containerd.md)。

## 运行时分层

``` mermaid
flowchart TD
    A["Docker CLI Podman kubectl"] --> B["高层运行时 containerd CRI-O 镜像拉取 存储 生命周期"]
    B --> C["低层 OCI 运行时 runc crun youki gVisor runsc Kata"]
    C --> D["内核 namespace cgroup seccomp capabilities LSM"]
```

图中：高层负责**镜像、网络、存储**，低层 OCI 运行时只负责**把一个 bundle 变成运行的容器进程**；可替换为 crun（C
实现，更快）、gVisor/Kata（强隔离），见 [gVisor 与
Kata](0921_Security_gVisorKata.md)。

## bundle 与 config.json

``` bash
mkdir -p bundle/rootfs && cd bundle
docker export $(docker create alpine) | tar -C rootfs -xf -        # 取一个根文件系统
runc spec                                                           # 生成默认 config.json
sudo runc run demo                                                  # 前台运行
sudo runc list ; sudo runc state demo ; sudo runc exec demo sh ; sudo runc kill demo KILL ; sudo runc delete demo
```

`config.json` 关键字段：

| 字段                                  | 内容                                                                                               |
| ----------------------------------- | ------------------------------------------------------------------------------------------------ |
| `process.args/env/cwd/user`         | 启动命令与用户                                                                                          |
| `process.capabilities`              | bounding/effective 等 capability 集合，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md) |
| `process.noNewPrivileges`           | 防提权                                                                                              |
| `root.path / readonly`              | 根文件系统路径                                                                                          |
| `mounts`                            | `/proc`、`/dev`、`/sys`、bind、tmpfs                                                                 |
| `linux.namespaces`                  | pid、network、ipc、uts、mount、user、cgroup                                                            |
| `linux.resources`                   | cgroup 限额（memory、cpu、pids、devices）                                                               |
| `linux.seccomp`                     | 系统调用过滤，见 [seccomp profile](0922_Security_seccompProfile.md)                                      |
| `linux.maskedPaths / readonlyPaths` | 屏蔽 `/proc/kcore` 等                                                                               |
| `hooks`                             | prestart/poststart/poststop                                                                      |
| `linux.uidMappings`                 | 用户映射，见 [user namespace](0768_Linux_Kernel_UserNS.md)                                             |

## runc 创建容器的步骤

``` mermaid
flowchart LR
    A["runc create 读 config.json"] --> B["clone 创建 namespace 的 init 进程 runc-init"]
    B --> C["设置 cgroup 限额 uid gid 映射"]
    C --> D["pivot_root 到 rootfs 挂载 proc dev sys 屏蔽路径"]
    D --> E["设置 capabilities seccomp apparmor selinux noNewPrivileges"]
    E --> F["runc start 关闭同步管道 execve 用户进程"]
```

图中：`runc-init` 在新命名空间里完成**文件系统切换（`pivot_root`）**、权限降低、安全策略加载，最后 `exec`
用户程序；**先收紧权限再 exec** 是核心安全要点，对应 [chroot 与
pivot\_root](0414_Linux_Kernel_Container_chroot.md)。

## 观察

``` bash
sudo ctr -n k8s.io containers ls ; sudo crictl ps
ps -ef --forest | grep -E 'containerd-shim|runc'       # shim 进程树
sudo ls /run/containerd/runc/k8s.io/                    # 容器状态目录
cat /proc/<PID>/cgroup ; sudo ls -l /proc/<PID>/ns
sudo cat /proc/<PID>/status | grep -E 'Cap|NoNewPrivs|Seccomp'
sudo runc --root /run/containerd/runc/k8s.io state <id>
```

## 其他 OCI 运行时

| 运行时                 | 特点                                                                    |
| ------------------- | --------------------------------------------------------------------- |
| **crun**            | C 实现，启动快、内存省，RHEL/Podman 默认                                           |
| **youki**           | Rust 实现                                                               |
| **gVisor（runsc）**   | 用户态内核拦截系统调用，隔离更强、性能代价                                                 |
| **Kata Containers** | 每个容器/Pod 一个轻量虚拟机，硬件级隔离，见 [gVisor 与 Kata](0921_Security_gVisorKata.md) |
| **Firecracker**     | microVM，配合 containerd 使用                                              |

## 安全历史

runc 曾出现容器逃逸漏洞（如 **CVE-2019-5736** 覆盖宿主 runc 二进制、**CVE-2024-21626** 泄漏
fd）。要点：及时升级、避免特权容器、启用 user namespace、只读根、最小 capabilities，见
[内核加固](0417_Linux_Kernel_Security_Hardening.md)、[CVE
与补丁管理](0913_Security_CVEPatch.md)。

## Reference

  - [OCI Runtime Spec](https://github.com/opencontainers/runtime-spec)
  - [runc](https://github.com/opencontainers/runc)
