-----

| Title     | Linux Ops ConfigMgmtCompare                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:19:48Z`                               |
| Updated @ | `2026-12-07T03:56:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/629) |

-----

# 配置管理工具对比

配置管理工具把"登录服务器手工执行命令"变为**可版本化、可重复、可审计**的代码。主流：**Ansible、Puppet、Chef、SaltStack**；基础设施编排：**Terraform/OpenTofu**；容器时代还有
**Kubernetes + GitOps**。

## 对比

| 项目    | Ansible          | Puppet           | Chef           | Salt                    |
| ----- | ---------------- | ---------------- | -------------- | ----------------------- |
| 架构    | **无 agent**（SSH） | agent + master   | agent + server | master + minion（ZeroMQ） |
| 语言    | YAML + Jinja2    | 声明式 DSL（Ruby 风格） | Ruby DSL       | YAML + Jinja2 / Python  |
| 模式    | 默认推送（push）       | 拉取（pull）         | 拉取             | 推送/拉取                   |
| 学习曲线  | **低**            | 中高               | 高              | 中                       |
| 速度/规模 | 中小规模好，大规模需调优     | 大规模成熟            | 大规模            | 极快，实时                   |
| 幂等    | 取决于模块            | 强（资源抽象）          | 强              | 强                       |
| 适合    | 临时批量、中小团队        | 大型长期合规           | 开发驱动团队         | 大规模、事件驱动                |

## 两类思路

``` mermaid
flowchart TD
    A["自动化需求"] --> B{"对象"}
    B -->|云资源 网络 VM| C["Terraform OpenTofu Pulumi 声明期望 管理 state"]
    B -->|机器内部配置| D["Ansible Puppet Chef Salt"]
    B -->|容器化应用| E["Kubernetes Helm GitOps ArgoCD"]
```

图中：创建资源、配置机器、部署应用分属三层，常见组合是"Terraform 建机器 → Ansible 配机器 → K8s 跑应用"。

## 推 vs 拉

| 模式                | 特点                                                      |
| ----------------- | ------------------------------------------------------- |
| Push（Ansible 默认）  | 管理员触发，实时、可控；需要网络可达所有目标，大规模并发有限                          |
| Pull（Puppet、Chef） | 节点定时拉取并自愈**配置漂移**；需维护 agent 与服务端；`ansible-pull` 可实现类似模式 |

## 选择建议

  - **刚起步 / 中小规模**：Ansible（上手快，无需部署 agent），见
    [Ansible](0627_Linux_Ops_Ansible.md)。
  - **需要持续合规、防漂移的大规模环境**：Puppet/Salt。
  - **云基础设施**：Terraform（见 [Terraform](0628_Linux_Ops_Terraform.md)）。
  - **容器**：声明式 YAML + GitOps，见 [GitOps
    ArgoCD](0897_Linux_Cloud_GitOps.md)。
  - 不可变基础设施（Packer 构建镜像 / 容器）可以减少对配置管理的依赖。

## 工具评估要素

1.  团队熟悉度与语言。
2.  目标规模与网络拓扑（能否直连）。
3.  幂等性与预演（`--check`）能力。
4.  密钥管理（Vault 集成）。
5.  社区与模块生态。
6.  审计与回滚。

## Reference

  - [Ansible vs Puppet vs Chef vs
    Salt](https://www.redhat.com/en/topics/automation/ansible-vs-puppet-vs-chef)
