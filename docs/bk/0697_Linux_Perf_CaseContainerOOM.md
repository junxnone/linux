-----

| Title     | Linux Perf CaseContainerOOM                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:58Z`                               |
| Updated @ | `2026-12-06T03:33:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/697) |

-----

# 容器 OOM 案例

**现象**：Kubernetes/Docker 里的服务不定期重启，`kubectl describe pod` 显示 `Last
State: Terminated, Reason: OOMKilled, Exit
Code: 137`。需要确认**是容器超限还是节点内存不足**，以及内存到底用在哪。

## 第 1 步：确认 OOM 类型

``` bash
kubectl describe pod myapp-xxxx | grep -A6 'Last State'
# Reason: OOMKilled   Exit Code: 137
kubectl get pod myapp-xxxx -o jsonpath='{.spec.containers[0].resources}'
docker inspect <c> --format '{{.State.OOMKilled}} {{.HostConfig.Memory}}'
# 节点日志
journalctl -k | grep -iE 'out of memory|oom-kill|Memory cgroup'
dmesg -T | grep -i 'killed process'
```

内核日志的关键词区分：

| 日志                                                              | 含义                            |
| --------------------------------------------------------------- | ----------------------------- |
| `Memory cgroup out of memory: Killed process 1234 (java)`       | **cgroup 限额**触发（容器自身超限）       |
| `Out of memory: Killed process ...`（无 cgroup 字样，带 `global_oom`） | **节点整体内存**耗尽，OOM killer 选了该进程 |
| K8s 事件 `Evicted`                                                | kubelet **驱逐**（内存压力），不是内核 OOM |

## 第 2 步：看内存用在哪

``` bash
CG=$(cat /proc/<PID>/cgroup | awk -F: 'NR==1{print $3}') ; ls /sys/fs/cgroup$CG
cat /sys/fs/cgroup$CG/memory.max /sys/fs/cgroup$CG/memory.current /sys/fs/cgroup$CG/memory.events
grep -E '^(anon|file|kernel|slab|shmem|file_mapped) ' /sys/fs/cgroup$CG/memory.stat
kubectl top pod myapp-xxxx --containers
```

对 JVM、Node 等运行时：

| 内存类别                     | 说明                         |
| ------------------------ | -------------------------- |
| 堆（Heap）                  | `-Xmx`，常是主体                |
| 堆外（Direct、Netty）         | `-XX:MaxDirectMemorySize`  |
| 元空间 / 线程栈（每线程 1MB × 线程数） | 线程多时可观                     |
| JIT、GC 结构、本地库            | 几百 MB                      |
| 页缓存                      | 计入容器 `memory.current`，但可回收 |

**经典问题**：限额 2GB，`-Xmx2g` → 堆 + 其它非堆内存远超 2GB → OOMKilled。应设置
`-XX:MaxRAMPercentage=70`，留出非堆余量。

## 判断路径

``` mermaid
flowchart TD
    A["OOMKilled 137"] --> B{"日志 Memory cgroup"}
    B -->|是| C["容器超过 limits memory"]
    B -->|否 全局 OOM 或 Evicted| D["节点内存不足 requests 超卖 其他容器吃内存"]
    C --> E{"工作集随时间增长"}
    E -->|是| F["泄漏 见 内存泄漏案例"]
    E -->|否 突发| G["峰值超限 调高 limit 或 限制并发 与 堆大小"]
    D --> H["调整 requests limits 驱逐阈值 与 节点容量"]
```

图中：先分清"容器限额触发"与"节点级内存不足"；容器级再区分**泄漏**与**峰值**，节点级则是容量与 QoS 配置问题。

## 第 3 步：处理

| 情形        | 措施                                                                                          |
| --------- | ------------------------------------------------------------------------------------------- |
| 限额过低      | 提高 `limits.memory`；`requests` 等于或接近 `limits`（Guaranteed QoS）更稳定                             |
| 运行时内存配置不当 | JVM `-XX:MaxRAMPercentage`、`MALLOC_ARENA_MAX=2`，Node `--max-old-space-size`，Go `GOMEMLIMIT` |
| 峰值突发      | 限制并发/批大小、流式处理、背压                                                                            |
| 泄漏        | 见 [内存泄漏案例](0693_Linux_Perf_CaseMemLeak.md)                                                  |
| 节点超卖      | 监控节点 `MemAvailable`、PSI，见 [PSI 压力指标](0643_Linux_Perf_PSI.md)，设置合理 `requests`，必要时水平扩容        |
| 软限制       | cgroup v2 `memory.high` 使进程先被限流再 OOM，见 [内存 cgroup 限流排查](0654_Linux_Perf_MemcgThrottle.md)   |
| 关键服务保护    | `oom_score_adj`（-997 K8s guaranteed），`memory.min`                                           |

``` bash
cat /proc/<PID>/oom_score ; cat /proc/<PID>/oom_score_adj
kubectl get events --field-selector reason=OOMKilling
kubectl get pod -o jsonpath='{.status.qosClass}'
```

## 验证与监控

``` text
container_memory_working_set_bytes{pod="myapp"}      # 驱逐与 OOM 参考的指标
container_oom_events_total                            # cAdvisor
kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}
```

对工作集接近 limit 的 90% 告警，见 [Prometheus 与
Grafana](0630_Linux_Ops_Prometheus.md)。OOM 机制细节见 [OOM
killer](0390_Linux_Kernel_Memory_OOMKiller.md)、[cgroup
内存限制](0321_Linux_Perf_CgroupMemory.md)。

## Reference

  - [Kubernetes
    管理容器资源](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
