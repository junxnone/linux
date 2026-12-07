-----

| Title     | Security SBOM                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:31Z`                               |
| Updated @ | `2026-12-07T04:02:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/918) |

-----

# SBOM

**SBOM（Software Bill of Materials，软件物料清单）**
列出软件**包含的所有组件、版本、来源、许可证、依赖关系**，像"配料表"。出现新漏洞（Log4Shell、xz）时能**快速回答"我们用了吗？在哪？"**，也满足合规（美国
EO 14028、欧盟 CRA）。

## 标准格式

| 格式                               | 说明               |
| -------------------------------- | ---------------- |
| **SPDX**（Linux 基金会，ISO/IEC 5962） | 偏许可证合规           |
| **CycloneDX**（OWASP）             | 偏安全，支持 VEX、服务、硬件 |
| SWID                             | 较少               |

## 生成

``` bash
# Syft（Anchore）：镜像、目录、压缩包
syft app:1.0 -o cyclonedx-json > sbom.cdx.json ; syft dir:. -o spdx-json=sbom.spdx.json
trivy image --format cyclonedx -o sbom.cdx.json app:1.0
docker buildx build --sbom=true --provenance=true -t app:1.0 --push .       # 构建时直接生成并附加
# 各语言/构建系统：cyclonedx-py、cyclonedx-npm、cyclonedx-maven-plugin、cargo-cyclonedx、go: cyclonedx-gomod
# 系统包：dpkg -l / rpm -qa 是原始清单
# Yocto：INHERIT += "create-spdx"（见 [Yocto recipe 与 layer](0870_Linux_Embedded_YoctoRecipe.md)）
```

## 使用 SBOM

``` bash
grype sbom:./sbom.cdx.json --fail-on high                    # 对 SBOM 扫描漏洞
trivy sbom sbom.cdx.json
jq '.components[] | select(.name=="log4j-core") | .version' sbom.cdx.json     # 查询是否含某组件
cosign attest --predicate sbom.cdx.json --type cyclonedx image@sha256:abc...    # 作为证明附加到镜像，见 [cosign 签名](0917_Linux_Security_cosign.md)
```

``` mermaid
flowchart LR
    A["构建 CI 生成 SBOM 与 镜像"] --> B["签名 与 证明 cosign 存入 仓库"]
    B --> C["部署 准入 校验 SBOM 与 策略 许可证 漏洞"]
    C --> D["SBOM 平台 Dependency-Track 持续监控 新 CVE"]
    D --> E["告警 定位 受影响 产品 版本 修复"]
```

图中：SBOM 在**构建时生成**并随制品流转；平台（如 **Dependency-Track**）**持续**把组件与新漏洞库比对，新
CVE 出现时**无需重新扫描**就能定位影响面，见 [CVE 与补丁管理](0913_Security_CVEPatch.md)。

## 内容与质量

| 字段      | 说明                                                                                      |
| ------- | --------------------------------------------------------------------------------------- |
| 组件名/版本  | 标识用 **purl**（`pkg:deb/ubuntu/openssl@3.0.2`）、**CPE**                                    |
| 哈希      | 组件文件摘要                                                                                  |
| 许可证     | SPDX 标识符（`Apache-2.0`），检查合规，见 [Linux 面试题](0943_Linux_Practice_InterviewQA.md) 之外的开源合规实践 |
| 依赖关系    | 直接/传递依赖图                                                                                |
| 供应商/来源  | 下载地址                                                                                    |
| 生成时间/工具 | 可信度                                                                                     |

**VEX（Vulnerability Exploitability eXchange）**：声明某漏洞在你的产品里**不可利用**，减少误报。

## 注意

  - **静态分析的局限**：二进制中静态链接/内嵌库、`vendor/` 目录易漏；多种工具交叉。
  - 构建时（包管理器锁文件）生成比事后扫描更准确。
  - SBOM 本身要**签名**，防篡改。
  - 与 [Trivy 镜像扫描](0916_Linux_Security_Trivy.md) 配合：Trivy 生成/消费
    SBOM；容器之外还有固件、嵌入式 SBOM。

## Reference

  - [SPDX](https://spdx.dev/)
  - [CycloneDX](https://cyclonedx.org/)
