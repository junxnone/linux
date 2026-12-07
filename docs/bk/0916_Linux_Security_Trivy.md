-----

| Title     | Linux Security Trivy                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:16Z`                               |
| Updated @ | `2026-12-07T04:00:52Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/916) |

-----

# Trivy 镜像扫描

**Trivy**（Aqua，开源）是一站式安全扫描器：**容器镜像、文件系统、Git 仓库、K8s
集群、IaC（Terraform/Dockerfile）**，检测**软件包漏洞（CVE）、配置错误、机密泄露、许可证**，并生成
**SBOM**。无需 daemon，易集成 CI。

## 常用命令

``` bash
sudo apt install trivy ; trivy --version
trivy image nginx:1.27                                           # 扫镜像（自动下载漏洞库，首次需联网）
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 app:1.0      # CI 门禁：存在可修复的高危则失败
trivy image --format json -o out.json app:1.0 ; trivy image --format sarif ... ; trivy image --format cyclonedx ...
trivy fs --scanners vuln,secret,misconfig . ; trivy repo https://github.com/org/repo
trivy config ./k8s ./terraform ./Dockerfile                       # IaC 配置检查
trivy k8s --report summary cluster                                # 集群扫描
trivy image --input image.tar ; trivy rootfs /                    # 离线 tar / 主机根目录
trivy sbom sbom.cdx.json                                          # 对已有 SBOM 扫描
```

## 扫描内容

| 扫描器         | 发现                                                      |
| ----------- | ------------------------------------------------------- |
| `vuln`      | OS 包（dpkg/rpm/apk）与语言依赖（pip/npm/Maven/Go/Cargo）已知 CVE   |
| `misconfig` | Dockerfile（root 用户、`latest`）、K8s（特权、hostPath）、Terraform |
| `secret`    | 硬编码密钥、令牌                                                |
| `license`   | 许可证风险                                                   |

``` mermaid
flowchart LR
    A["镜像层 解包 识别 OS 与 语言包"] --> B["匹配 漏洞数据库 NVD 发行版公告 GitHub Advisory"]
    B --> C["按 严重度 修复状态 过滤 vex ignore"]
    C --> D["报告 json sarif table 与 退出码 门禁"]
```

图中：Trivy 解析镜像各层的包清单，对照**本地缓存的漏洞库**（`~/.cache/trivy`）匹配，所以**扫描很快**，离线需预下载
DB（`--download-db-only`、`--skip-db-update`）。

## CI 集成

``` yaml
# GitHub Actions
- uses: aquasecurity/trivy-action@0.24.0
  with: { image-ref: "ghcr.io/org/app:${{ github.sha }}", severity: "CRITICAL,HIGH", ignore-unfixed: true, exit-code: "1", format: sarif, output: trivy.sarif }
```

流水线位置见 [镜像构建 CI](0900_Linux_Cloud_ImageCI.md)、[GitHub
Actions](0898_Linux_Cloud_GHActions.md)；Harbor 内置 Trivy，见 [镜像仓库
Harbor](0893_Linux_Cloud_Harbor.md)；K8s 持续扫描用 **Trivy Operator**。

## 降低误报

| 手段                        | 说明                                                               |
| ------------------------- | ---------------------------------------------------------------- |
| `--ignore-unfixed`        | 只报告已有修复的漏洞                                                       |
| `.trivyignore`            | 忽略特定 CVE（带到期日与理由）                                                |
| **VEX**                   | 声明"该漏洞不影响本产品"（OpenVEX/CSAF）                                      |
| 使用 distroless/alpine 基础镜像 | 包少，漏洞少，见 [Alpine Linux](0480_Linux_Distro_Alpine.md)             |
| 发行版回移                     | Trivy 使用发行版跟踪数据，已考虑回移修复，见 [CVE 与补丁管理](0913_Security_CVEPatch.md) |

## 与其他工具

Grype（Anchore）、Clair、Snyk、Docker Scout；SBOM 生成 Syft，见
[SBOM](0918_Security_SBOM.md)；签名见 [cosign
签名](0917_Linux_Security_cosign.md)；运行时防护 [Tracee 与
Falco](0684_Security_Falco.md)。扫描结果要**定期复扫**（漏洞库每天更新，旧镜像会"变脆弱"）。

## Reference

  - [Trivy 文档](https://trivy.dev/)
