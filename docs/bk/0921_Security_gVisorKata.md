-----

| Title     | Security gVisorKata                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:52Z`                               |
| Updated @ | `2026-12-07T04:02:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/921) |

-----

# gVisor 与 Kata

普通容器**共享宿主内核**，内核漏洞可导致**容器逃逸**。对**多租户、不可信代码**场景需要**更强隔离**：**gVisor**（**用户态内核**拦截系统调用）与
**Kata Containers**（**每个容器/Pod 一个轻量虚拟机**）。两者都是 **OCI 运行时**，见 [runc 与 OCI
运行时](0770_Linux_Kernel_runc.md)。

## 隔离模型对比

``` mermaid
flowchart TD
    subgraph R["runc 普通容器"]
        A1["应用"] --> K1["共享 宿主 Linux 内核 攻击面大 约 300+ 系统调用"]
    end
    subgraph G["gVisor runsc"]
        A2["应用"] --> S["Sentry 用户态 Go 内核 实现 系统调用 约 70 个到宿主"]
        S --> K2["宿主内核 极小攻击面"]
    end
    subgraph T["Kata Containers"]
        A3["应用"] --> GK["Guest 内核 在 轻量 VM 内"]
        GK --> H["虚拟化 KVM QEMU Cloud-Hypervisor Firecracker"]
        H --> K3["宿主内核"]
    end
```

图中：gVisor 在用户态重新实现 Linux 内核，只把**极少数系统调用**交给宿主；Kata 给每个 Pod **独立 guest
内核**，由硬件虚拟化隔离。

| 项目         | runc                        | **gVisor**                            | **Kata**                                                     |
| ---------- | --------------------------- | ------------------------------------- | ------------------------------------------------------------ |
| 隔离         | namespace/cgroup/seccomp（弱） | **用户态内核**（中–强）                        | **硬件虚拟化**（强）                                                 |
| 启动         | 毫秒                          | 毫秒–百毫秒                                | 100–500 ms                                                   |
| 内存开销       | \~0                         | 小（Sentry 数十 MB）                       | 每 Pod 数十–百 MB（guest 内核+agent）                                |
| CPU/系统调用性能 | 原生                          | **系统调用开销大**（IO 密集明显，约 2–10×；计算几乎无损）   | 接近原生（IO 经 virtio，见 [virtio 设备模型](0786_Linux_Virt_Virtio.md)） |
| 兼容性        | 完整                          | **部分系统调用/特性不支持**                      | **完整 Linux**（独立内核）                                           |
| 依赖         | —                           | 无需硬件虚拟化（platform: ptrace/KVM/systrap） | 需要 KVM（可嵌套，见 [嵌套虚拟化](0790_Linux_Virt_Nested.md)）             |
| 典型         | 一般应用                        | Google Cloud Run/GKE Sandbox、不可信代码    | 多租户 K8s、Kata+Firecracker（AWS Fargate 类）                      |

## gVisor 使用

``` bash
# 安装 runsc 后注册到 Docker
sudo runsc install ; sudo systemctl restart docker
docker run --rm --runtime=runsc alpine dmesg | head            # 显示 gVisor 自己的 "内核" 日志
docker run --rm --runtime=runsc alpine uname -a                # 4.4.0 gVisor 版本字符串
# K8s：RuntimeClass
```

``` yaml
apiVersion: node.k8s.io/v1
kind: RuntimeClass
metadata: { name: gvisor }
handler: runsc
---
spec: { runtimeClassName: gvisor, containers: [...] }
```

`runsc --platform=kvm|systrap|ptrace`；网络栈用 Go 实现的 **netstack**（可选宿主网络
`--network=host`），文件系统用 **gofer**。

## Kata 使用

``` bash
sudo apt install kata-containers ; kata-runtime check           # 检查 KVM 支持
sudo nerdctl run --runtime io.containerd.kata.v2 -it alpine uname -r      # guest 内核版本与宿主不同
docker run --runtime kata -it alpine
```

K8s：`RuntimeClass: kata`（`handler: kata-qemu / kata-clh / kata-fc`）；资源按
Pod 计算（含 guest 开销，`overhead` 字段）：

``` yaml
overhead: { podFixed: { cpu: 250m, memory: 160Mi } }
```

存储共享用 **virtio-fs**，网络用 tap + TC mirror，见 [veth
与网桥](0756_Linux_Kernel_VethBridge.md)。

## 如何选择

| 场景                                         | 建议                                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------------- |
| 自家可信微服务                                    | runc + 加固（seccomp、AppArmor、非 root、只读根），见 [seccomp profile](0922_Security_seccompProfile.md) |
| 运行**用户提交的代码**（Serverless、CI runner、在线 IDE） | gVisor 或 Kata（强隔离）                                                                          |
| 需要完整 Linux 兼容（内核模块、特殊 syscall、GPU 直通）      | **Kata**                                                                                    |
| 无 KVM（嵌套虚拟化受限的云主机）                         | **gVisor（systrap）**                                                                         |
| 极致冷启动与密度                                   | Firecracker microVM（Kata 后端）                                                                |
| 合规要求硬件隔离                                   | Kata                                                                                        |

## 限制与注意

  - gVisor：不支持的系统调用返回 `ENOSYS`（如部分 `ioctl`、`perf_event_open`、`bpf`、某些
    `/proc` `/sys`）；性能敏感的网络/文件密集型业务需实测。
  - Kata：guest 与宿主双重内核维护；内存不能超卖到共享页（`mem-balloon` 可选）；观测需进入
    guest（`kata-agent`），eBPF 工具看不到容器内进程，见 [eBPF 可观测 Cilium 与
    Pixie](0896_Linux_Cloud_eBPFObs.md)。
  - 两者都缩小攻击面但**不是绝对安全**（虚拟化逃逸漏洞存在）：仍需最小权限、网络隔离。

## Reference

  - [gVisor](https://gvisor.dev/docs/)
  - [Kata Containers](https://katacontainers.io/docs/)
