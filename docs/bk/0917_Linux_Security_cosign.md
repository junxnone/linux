-----

| Title     | Linux Security cosign                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:27:23Z`                               |
| Updated @ | `2026-12-07T04:00:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/917) |

-----

# cosign 签名

**cosign**（Sigstore
项目）用于**容器镜像与制品的签名、验证和证明（attestation）**，保证**来源可信、内容未被篡改**，是软件供应链安全的核心。支持**无密钥（keyless）签名**：用
**OIDC 身份**（GitHub/Google）换取**短期证书**，签名记录写入**透明日志（Rekor）**。

## 无密钥签名流程

``` mermaid
sequenceDiagram
    participant D as 开发者 或 CI
    participant F as Fulcio CA
    participant R as Rekor 透明日志
    participant G as 镜像仓库
    D->>F: OIDC 身份令牌 加 临时公钥
    F->>D: 短期证书 10 分钟 绑定 邮箱 或 工作流身份
    D->>G: 推送 镜像 与 签名 附加到仓库 作为 OCI 工件
    D->>R: 签名条目 写入 公开 透明日志
    Note over D,R: 验证方 校验 证书链 身份 Rekor 包含证明
```

图中：不需要长期私钥——签名后私钥丢弃；验证者核对**证书里的身份（谁签的）**与 **Rekor 记录**，因此**无密钥管理负担**。

## 使用

``` bash
# 安装：go install github.com/sigstore/cosign/v2/cmd/cosign@latest 或 brew/二进制
# 有密钥
cosign generate-key-pair                                  # cosign.key（口令保护） cosign.pub
cosign sign --key cosign.key harbor.example.com/proj/app@sha256:abc...        # 签名 digest（不要签 tag！）
cosign verify --key cosign.pub harbor.example.com/proj/app@sha256:abc...
# 无密钥（CI/本机会弹浏览器 OIDC）
cosign sign harbor.example.com/proj/app@sha256:abc...
cosign verify harbor.example.com/proj/app@sha256:abc... \
  --certificate-identity 'https://github.com/org/repo/.github/workflows/release.yml@refs/heads/main' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
# 证明（SBOM、漏洞扫描、SLSA provenance）
cosign attest --predicate sbom.cdx.json --type cyclonedx image@sha256:abc...
cosign verify-attestation --type cyclonedx --key cosign.pub image@sha256:abc... | jq .
cosign tree image ; cosign triangulate image                # 看附加的签名/证明
cosign sign-blob --key cosign.key file.tgz --output-signature file.sig        # 对任意文件签名
```

**签名对象用 digest**（`@sha256:`），因为 tag 可被覆盖指向其他内容。

## 在流水线中

1.  构建并推送镜像，得到 digest，见 [镜像构建 CI](0900_Linux_Cloud_ImageCI.md)。
2.  扫描通过后 **cosign 签名**，附加 **SBOM** 与
    **provenance**（`actions/attest-build-provenance`、SLSA），见
    [SBOM](0918_Security_SBOM.md)、[Trivy
    镜像扫描](0916_Linux_Security_Trivy.md)。
3.  **部署端强制验证**：Kubernetes admission（**Kyverno `verifyImages`**、Sigstore
    **policy-controller**、Connaisseur、Gatekeeper），未签名/身份不符的镜像**拒绝运行**。

<!-- end list -->

``` yaml
# Kyverno 策略片段
spec:
  rules:
  - name: verify-signature
    match: { any: [{ resources: { kinds: [Pod] } }] }
    verifyImages:
    - imageReferences: ["harbor.example.com/proj/*"]
      attestors: [{ entries: [{ keyless: { subject: "https://github.com/org/*", issuer: "https://token.actions.githubusercontent.com", rekor: { url: https://rekor.sigstore.dev } } }] }]
```

## 概念与对比

| 项目                  | 说明                                                                       |
| ------------------- | ------------------------------------------------------------------------ |
| Sigstore            | cosign（客户端）+ Fulcio（CA）+ Rekor（日志）+ Gitsign（Git 提交签名）                    |
| Notation（Notary v2） | CNCF/微软系的 OCI 签名标准，Harbor 支持，见 [镜像仓库 Harbor](0893_Linux_Cloud_Harbor.md) |
| GPG 签名              | 传统，需密钥管理，见 [GPG 加密与签名](0602_Security_GPG.md)                             |
| SLSA                | 供应链成熟度框架（provenance 等级）                                                  |
| in-toto             | 供应链步骤证明格式                                                                |

## 注意

  - **私有环境**可自建 Fulcio/Rekor，或用密钥签名 + KMS（`cosign sign --key
    awskms://...`、Vault、HSM）。
  - 验证必须**指定期望身份**，只检查"有签名"没有意义。
  - 私有仓库需先 `cosign login`/docker login；签名存放在同仓库 `:sha256-xxx.sig` 标签。
  - 公网 Rekor 记录**公开**（含身份邮箱），涉及隐私可自建。

## Reference

  - [Sigstore](https://docs.sigstore.dev/)
