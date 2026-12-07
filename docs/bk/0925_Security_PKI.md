-----

| Title     | Security PKI                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:28:20Z`                               |
| Updated @ | `2026-12-07T03:28:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/925) |

-----

# PKI 与证书链

**PKI（公钥基础设施）** 通过**证书颁发机构（CA）**把"**身份 ↔
公钥**"的绑定**用数字签名**证明，让陌生双方建立信任：HTTPS、mTLS、代码签名、VPN、邮件加密。证书操作见
[openssl 与证书](0600_Security_openssl.md)。

## 角色与信任链

``` mermaid
flowchart TD
    A["根 CA 自签名 离线保存 预置在 操作系统 浏览器 信任库"] --> B["中间 CA 由根签发 在线签发 终端证书"]
    B --> C["终端实体证书 服务器 或 客户端 或 代码签名"]
    D["验证方 沿 签名链 向上到 受信任根 检查 有效期 吊销 用途 主机名"]
```

图中：根 CA **私钥离线**保管，只签发少量**中间 CA**；日常签发由中间 CA 完成，泄露时可**吊销中间 CA** 而不动摇根。

| 角色                             | 说明                                                           |
| ------------------------------ | ------------------------------------------------------------ |
| CA（根/中间）                       | 签发与吊销证书                                                      |
| RA                             | 注册审核（身份验证）                                                   |
| 终端实体                           | 持有证书的服务/用户/设备                                                |
| 信任库（trust store）               | 受信任根集合：`/etc/ssl/certs`、`ca-certificates`、Java `cacerts`、浏览器 |
| CRL / **OCSP** / OCSP Stapling | 吊销信息                                                         |
| CT 证书透明度                       | 公开日志，发现误发证书                                                  |

## X.509 证书要点

| 字段                                                | 说明                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------ |
| Subject / **SAN**                                 | 主体、**主题备用名**（DNS/IP，浏览器只看 SAN）                                           |
| Issuer                                            | 签发者                                                                      |
| Validity                                          | 有效期（公网证书最长 398 天，趋势更短）                                                   |
| Public Key                                        | 公钥（RSA ≥ 2048 / ECDSA P-256 / Ed25519）                                   |
| **Basic Constraints** `CA:TRUE/FALSE` + `pathlen` | 是否为 CA、可签几级                                                              |
| **Key Usage / EKU**                               | `digitalSignature`、`keyCertSign`；`serverAuth`、`clientAuth`、`codeSigning` |
| AIA、CRL DP                                        | 中间证书/OCSP/CRL 地址                                                         |

## 搭建私有 CA（内部服务/mTLS）

``` bash
# 1 根 CA（离线机器）
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-384 -nodes -keyout root.key -out root.crt -days 3650 \
  -subj "/O=Corp/CN=Corp Root CA" -addext "basicConstraints=critical,CA:TRUE,pathlen:1" -addext "keyUsage=critical,keyCertSign,cRLSign"
# 2 中间 CA
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout inter.key -out inter.csr -subj "/O=Corp/CN=Corp Issuing CA"
openssl x509 -req -in inter.csr -CA root.crt -CAkey root.key -CAcreateserial -out inter.crt -days 1825 \
  -extfile <(printf "basicConstraints=critical,CA:TRUE,pathlen:0\nkeyUsage=critical,keyCertSign,cRLSign")
# 3 签发服务证书
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout svc.key -out svc.csr -subj "/CN=api.corp.local"
openssl x509 -req -in svc.csr -CA inter.crt -CAkey inter.key -CAcreateserial -out svc.crt -days 90 \
  -extfile <(printf "subjectAltName=DNS:api.corp.local,IP:10.0.0.5\nextendedKeyUsage=serverAuth\nkeyUsage=digitalSignature")
cat svc.crt inter.crt > svc-fullchain.pem                       # 服务器应发送：叶子 + 中间（不含根）
openssl verify -CAfile root.crt -untrusted inter.crt svc.crt
# 4 让客户端信任根
sudo cp root.crt /usr/local/share/ca-certificates/corp-root.crt ; sudo update-ca-certificates
```

自动化签发与续期：**step-ca（Smallstep）**、**HashiCorp Vault
PKI**、**cfssl**、**cert-manager**（K8s）、**EJBCA**、ACME 私有 CA；公网证书用
[Let's Encrypt 与 certbot](0601_Security_LetsEncrypt.md)。

## 吊销与短期证书

| 方式                       | 说明                    |
| ------------------------ | --------------------- |
| CRL                      | 定期下载的吊销列表，体积大、延迟      |
| **OCSP / Stapling**      | 在线查询/服务器代附，实时性好       |
| **短期证书（数小时–90 天）+ 自动续期** | **现代首选**：吊销机制不可靠，缩短寿命 |
| `Must-Staple`            | 强制 OCSP               |

## mTLS（双向认证）

服务端要求客户端也出示证书：Nginx `ssl_client_certificate ca.crt; ssl_verify_client
on;`，见 [Nginx
反向代理](0584_Tools_Networks_Nginx.md)；服务网格（Istio/Linkerd）自动签发工作负载证书；证书里的
**SPIFFE ID** 表示身份。

## 常见问题

| 现象                                       | 原因                                                       |
| ---------------------------------------- | -------------------------------------------------------- |
| `unable to get local issuer certificate` | 服务器没发**中间证书**、客户端缺根                                      |
| `hostname mismatch`                      | SAN 不含访问的域名/IP                                           |
| `certificate has expired`                | 过期或客户端时间错，见 [NTP 与 chrony](0280_Tools_OS_chrony.md)      |
| 私钥泄露                                     | 立即吊销并重签、轮换，见 [应急响应流程](0923_Security_IncidentResponse.md) |
| 根 CA 管理                                  | 离线、HSM、多人授权、定期演练；中间 CA 轮换流程                              |

## Reference

  - [RFC 5280](https://www.rfc-editor.org/rfc/rfc5280)
  - [Smallstep PKI 入门](https://smallstep.com/blog/everything-pki/)
