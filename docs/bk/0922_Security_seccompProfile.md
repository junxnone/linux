-----

| Title     | Security seccompProfile                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:59Z`                               |
| Updated @ | `2026-12-07T03:27:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/922) |

-----

# seccomp profile

[seccomp](0366_Linux_Kernel_seccomp.md) 限制进程可用的**系统调用**。**profile** 是一份
JSON/配置，列出**允许/拒绝的调用与参数条件**，容器运行时（Docker、containerd、Kubernetes）、systemd
都使用它来**缩小攻击面**。原理见 [系统调用过滤与
audit](0712_Linux_Kernel_SyscallFilter.md)。

## Docker 默认 profile

Docker 默认启用一个**白名单式 profile**（允许约 300+ 个常用系统调用，禁用
`mount`、`reboot`、`kexec_load`、`bpf`、`ptrace`（旧）、`keyctl`、`unshare`
等危险调用）。查看：

``` bash
docker run --rm alpine grep Seccomp /proc/self/status          # Seccomp: 2（filter 模式）
docker run --rm --security-opt seccomp=unconfined alpine grep Seccomp /proc/self/status    # 0 无限制（不要这样做）
```

## 自定义 profile

``` json
{
  "defaultAction": "SCMP_ACT_ERRNO",
  "defaultErrnoRet": 1,
  "architectures": ["SCMP_ARCH_X86_64", "SCMP_ARCH_AARCH64"],
  "syscalls": [
    { "names": ["read","write","close","fstat","mmap","munmap","brk","rt_sigaction","rt_sigprocmask","exit_group","futex","epoll_wait","epoll_ctl","accept4","socket","bind","listen","openat","getpid","clock_gettime"], "action": "SCMP_ACT_ALLOW" },
    { "names": ["clone"], "action": "SCMP_ACT_ALLOW", "args": [{ "index": 0, "value": 2114060288, "op": "SCMP_CMP_MASKED_EQ" }] },
    { "names": ["ptrace"], "action": "SCMP_ACT_LOG" }
  ]
}
```

``` bash
docker run --security-opt seccomp=profile.json myimg                      # Docker
# Kubernetes：securityContext.seccompProfile: { type: RuntimeDefault }  或  Localhost + localhostProfile: profiles/app.json
# systemd：SystemCallFilter=@system-service  SystemCallErrorNumber=EPERM（见 [systemd 服务沙箱加固](0563_Linux_systemd_Hardening.md)）
```

| 动作                       | 含义                   |
| ------------------------ | -------------------- |
| `SCMP_ACT_ALLOW`         | 允许                   |
| `SCMP_ACT_ERRNO`         | 失败返回 errno（应用可能优雅处理） |
| `SCMP_ACT_KILL_PROCESS`  | 直接杀进程                |
| `SCMP_ACT_LOG`           | 允许并记录（**学习模式**）      |
| `SCMP_ACT_TRAP`/`NOTIFY` | SIGSYS / 通知监督者       |

## 生成 profile：从"观察"开始

``` mermaid
flowchart LR
    A["用 SCMP_ACT_LOG 或 strace 跑完整业务 测试"] --> B["收集 用到的 系统调用 集合"]
    B --> C["生成 白名单 profile"]
    C --> D["在预发 enforce 回归 测试"]
    D --> E["上线 保留 日志 监控 EPERM"]
```

图中：**先观察再收紧**。工具：

``` bash
strace -f -c -o /tmp/sc.txt -- ./app ; awk 'NR>2 {print $NF}' /tmp/sc.txt | sort -u          # 粗略（只含运行到的）
sudo perf trace -s -- ./app                                                                    # 见 [perf trace](0685_Tools_Perf_trace.md)
# 自动化：oci-seccomp-bpf-hook（podman --annotation io.containers.trace-syscall=...）、inspektor-gadget `kubectl gadget advise seccomp-profile`、Security Profiles Operator（K8s 录制并生成）
sudo journalctl -k | grep -i 'type=1326\|SECCOMP'     # auditd 记录被拒调用：syscall=NN
```

## 实践要点

| 点                       | 说明                                                                                                                                                                                                        |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **从 RuntimeDefault 起步** | K8s 默认关闭 seccomp（旧版本），应显式 `RuntimeDefault`，再针对高风险工作负载做自定义                                                                                                                                                 |
| 白名单 vs 黑名单              | 白名单更安全但维护成本高；只收紧已知危险调用（`mount`、`unshare`、`keyctl`、`bpf`、`userfaultfd`、`io_uring_*`、`perf_event_open`）                                                                                                     |
| 语言运行时                   | Go/Java/Node 启动用到的调用多（`clone3`、`rseq`、`futex_waitv`），内核/glibc 升级会引入新调用 → 白名单要更新                                                                                                                           |
| 多架构                     | `architectures` 列出，避免 32 位 compat 绕过                                                                                                                                                                      |
| 参数过滤局限                  | BPF 只能检查寄存器值，**不能解引用指针**（路径字符串），路径限制用 AppArmor/Landlock，见 [AppArmor profile](0910_Security_AppArmorProfile.md)、[Landlock](0774_Linux_Kernel_Landlock.md)                                                  |
| **组合防御**                | seccomp + 丢弃 capabilities（`--cap-drop ALL`）+ 只读根 + 非 root + AppArmor/SELinux + user namespace，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md)、[user namespace](0768_Linux_Kernel_UserNS.md) |
| 排错                      | 应用返回 `Operation not permitted`/`Function not implemented`：对比 `strace` 最后失败调用；临时切 `SCMP_ACT_LOG` 定位                                                                                                        |
| `io_uring`              | 攻击面大，部分 profile 已默认禁用，见 [io\_uring 性能](0661_Linux_Perf_iouring.md)                                                                                                                                        |

## 示例：只加固不收紧

在默认 profile 基础上追加拒绝：

``` json
{ "defaultAction": "SCMP_ACT_ALLOW", "syscalls": [{ "names": ["keyctl","add_key","request_key","bpf","userfaultfd","kexec_load","ptrace"], "action": "SCMP_ACT_ERRNO" }] }
```

## Reference

  - [Docker seccomp](https://docs.docker.com/engine/security/seccomp/)
  - [K8s
    seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/)
