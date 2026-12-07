-----

| Title     | Security Falco                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:17Z`                               |
| Updated @ | `2026-12-07T04:02:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/684) |

-----

# Tracee 与 Falco

**Falco**（CNCF）与 **Tracee**（Aqua）是基于 **eBPF**
的**运行时安全检测**工具：监视系统调用与内核事件，按**规则**识别可疑行为（容器逃逸、读敏感文件、异常
shell、反向连接），并告警。它们是 [OSSEC 与 Wazuh](0914_Security_Wazuh.md) 这类主机 IDS
的云原生补充。

## 工作原理

``` mermaid
flowchart LR
    A["内核事件 syscall 网络 文件 进程"] --> B["eBPF 探针 或 内核模块"]
    B --> C["用户态引擎 丰富上下文 容器 K8s 元数据"]
    C --> D["规则匹配 Falco 规则 Tracee 签名"]
    D --> E["告警 stdout 文件 Slack Webhook SIEM"]
```

图中：eBPF 在内核里以低开销采集事件，用户态把它们与容器、Kubernetes 元数据关联，用规则表达"什么是异常"，命中后输出告警。

## Falco

``` bash
curl -fsSL https://falco.org/repo/falcosecurity-packages.asc | sudo gpg --dearmor -o /usr/share/keyrings/falco.gpg
sudo apt install falco                           # 选择 modern eBPF 驱动
sudo systemctl enable --now falco-modern-bpf
sudo journalctl -u falco-modern-bpf -f
# 触发测试
sudo cat /etc/shadow
# 在容器里：docker run --rm alpine sh -c 'cat /etc/shadow'
```

规则示例（`/etc/falco/falco_rules.local.yaml`）：

``` yaml
- rule: Shell in container
  desc: 容器中启动了交互 shell
  condition: spawned_process and container and proc.name in (bash, sh) and proc.tty != 0
  output: "Shell in container (user=%user.name container=%container.name cmd=%proc.cmdline image=%container.image.repository)"
  priority: WARNING
  tags: [container, shell]
```

输出到 Slack/邮件用 **Falcosidekick**。

## Tracee

``` bash
docker run --name tracee -it --rm --pid=host --cgroupns=host --privileged \
  -v /etc/os-release:/etc/os-release-host:ro -v /var/run:/var/run:ro aquasec/tracee:latest
tracee --events execve,openat --filter container
```

特点：自带签名库（反调试、反取证、docker 逃逸等）、可作为**事件采集**（取证）而不只是告警。

## 对比

| 项目 | Falco                                                            | Tracee        |
| -- | ---------------------------------------------------------------- | ------------- |
| 来源 | Sysdig → CNCF                                                    | Aqua Security |
| 规则 | YAML 条件表达式                                                       | Go/Rego 签名    |
| 驱动 | modern eBPF（CO-RE，见 [BTF 与 CO-RE](0778_Linux_Kernel_BTFCORE.md)） | eBPF CO-RE    |
| 生态 | K8s 审计日志插件、Falcosidekick                                         | 与 Aqua 平台集成   |

## 典型检测

| 场景     | 示例                                                                                     |
| ------ | -------------------------------------------------------------------------------------- |
| 读取敏感文件 | `/etc/shadow`、SSH 私钥、云凭据                                                               |
| 容器逃逸   | 挂载 `/proc`、写 `release_agent`、`nsenter`                                                 |
| 异常进程   | web 服务启动 `sh`/`curl`/`nc`                                                              |
| 持久化    | 写 cron、systemd unit、`authorized_keys`                                                  |
| 提权     | `setuid`、capabilities 滥用，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md) |
| 网络     | 异常出站连接、挖矿域名                                                                            |

## 实践建议

1.  先**观察模式**运行，收集误报，再调规则；用 `macro`/`list` 管理白名单。
2.  告警要有**处置流程**，见 [应急响应流程](0923_Security_IncidentResponse.md)。
3.  与 seccomp、AppArmor 组合（**预防 + 检测**），见 [seccomp
    profile](0922_Security_seccompProfile.md)。
4.  性能开销通常 \< 5%，高事件量（`open`/`read`）要过滤。

## Reference

  - [Falco](https://falco.org/docs/)
  - [Tracee](https://aquasecurity.github.io/tracee/)
