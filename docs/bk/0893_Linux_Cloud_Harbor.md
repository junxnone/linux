-----

| Title     | Linux Cloud Harbor                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:55:05Z`                               |
| Updated @ | `2026-12-07T03:41:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/893) |

-----

# 镜像仓库 Harbor

**Harbor** 是 CNCF 的**企业级私有镜像仓库**（兼容 Docker Registry / OCI）：**项目与
RBAC、镜像漏洞扫描、签名、复制（跨仓库同步）、配额、垃圾回收、审计**，也托管 Helm Chart（OCI）。

## 架构

``` mermaid
flowchart TD
    A["docker push pull Helm nerdctl"] --> B["Nginx 入口 TLS"]
    B --> C["Core API 认证 RBAC 项目"]
    C --> D["Registry distribution 存储镜像层 对象存储 或 本地"]
    C --> E["Trivy 扫描器 漏洞"]
    C --> F["Job Service 复制 GC 扫描任务"]
    C --> G["PostgreSQL 元数据 与 Redis 缓存"]
```

图中：Core 处理认证与策略，Registry 存放层数据；扫描、复制、GC 为后台任务。

## 部署与使用

``` bash
# 离线安装包 harbor-offline-installer 或 Helm
helm repo add harbor https://helm.goharbor.io
helm install harbor harbor/harbor -n harbor --create-namespace --set expose.type=ingress --set externalURL=https://harbor.example.com
# docker 使用
docker login harbor.example.com
docker tag app:1.0 harbor.example.com/proj/app:1.0 ; docker push harbor.example.com/proj/app:1.0
# K8s 拉取私有镜像
kubectl create secret docker-registry regcred --docker-server=harbor.example.com --docker-username=u --docker-password=p
# Pod spec：imagePullSecrets: [{name: regcred}]
```

HTTPS 证书见 [openssl 与证书](0600_Security_openssl.md)、[Let's Encrypt 与
certbot](0601_Security_LetsEncrypt.md)；自签证书需把 CA 放到节点
`/etc/docker/certs.d/<域名>/` 或 containerd 的 `certs.d`，见 [containerd 与
nerdctl](0614_Linux_Container_containerd.md)。

## 核心功能

| 功能                    | 说明                                                                               |
| --------------------- | -------------------------------------------------------------------------------- |
| **项目 + RBAC**         | 公有/私有项目，角色（管理员、维护者、开发者、访客），**机器人账号**用于 CI                                        |
| **漏洞扫描**              | 集成 **Trivy**，推送时自动扫描；可设**阻止拉取高危镜像**，见 [Trivy 镜像扫描](0916_Linux_Security_Trivy.md) |
| **镜像签名/验证**           | **cosign/Notation**，见 [cosign 签名](0917_Linux_Security_cosign.md)                 |
| **复制（Replication）**   | 在多个 Harbor 或 Docker Hub、ECR 间 push/pull 同步                                       |
| **代理缓存（Proxy Cache）** | 缓存 Docker Hub 等上游，规避限流、加速，见 [国内镜像源配置](0484_Linux_Install_Mirror.md)              |
| **标签保留/不可变策略**        | 自动清理旧 tag，防止覆盖                                                                   |
| **配额**                | 项目存储限额                                                                           |
| **垃圾回收（GC）**          | 回收未引用的层（需调度，建议只读窗口运行）                                                            |
| **审计日志、Webhook**      | 事件通知 CI/CD                                                                       |
| **SBOM**              | 保存与查看，见 [SBOM](0918_Security_SBOM.md)                                            |
| **OIDC/LDAP/AD**      | 单点登录，见 [LDAP 与 SSSD](0912_Security_LDAPSSSD.md)                                  |

## 运维

``` bash
curl -u admin:pw https://harbor.example.com/api/v2.0/projects ; curl -u admin:pw https://harbor.example.com/api/v2.0/statistics
skopeo copy docker://nginx:1.27 docker://harbor.example.com/library/nginx:1.27                # 无需 docker daemon 迁移镜像
crane ls harbor.example.com/proj/app
```

| 事项  | 建议                                                                         |
| --- | -------------------------------------------------------------------------- |
| 存储  | 对象存储（S3/OSS）+ 备份；PostgreSQL 备份，见 [数据库备份与恢复](0610_Linux_Backup_Database.md) |
| 高可用 | 多副本 + 共享存储 + 外部 PG/Redis，前置 [HAProxy](0585_Tools_Networks_HAProxy.md)      |
| 容量  | 监控磁盘，定期 GC 与保留策略                                                           |
| 安全  | 禁用匿名 push，强制 TLS，限制 admin，漏洞数据库（Trivy DB）离线更新                              |

## 常见问题

| 现象                                                | 原因                                       |
| ------------------------------------------------- | ---------------------------------------- |
| `x509: certificate signed by unknown authority`   | 节点未信任私有 CA                               |
| `unauthorized: unauthorized to access repository` | 项目权限、robot 账号范围、Secret 过期                |
| push 大镜像 413/超时                                   | Nginx `client_max_body_size`、Ingress 超时  |
| GC 后镜像缺层                                          | GC 与 push 并发（旧版本需只读）                     |
| 扫描失败                                              | Trivy 无法下载漏洞库（离线需 `--offline-scan` 与镜像库） |

## Reference

  - [Harbor 文档](https://goharbor.io/docs/)
