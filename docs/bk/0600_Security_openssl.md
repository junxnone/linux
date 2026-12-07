-----

| Title     | Security openssl                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:25Z`                               |
| Updated @ | `2026-12-07T04:03:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/600) |

-----

# openssl 与证书

`openssl` 是 OpenSSL 库的命令行工具：生成密钥、证书签名请求（CSR）、自签名证书、查看与验证证书、测试 TLS
连接、做哈希与加解密。HTTPS 的基础概念见
[TLS](0161_Tools_Networks_Proxy_Security_TLS.md)。

## 常见任务

``` bash
# 密钥
openssl genrsa -out key.pem 2048
openssl genpkey -algorithm ED25519 -out ed.pem
openssl ecparam -name prime256v1 -genkey -noout -out ec.pem
# 自签名证书（有效期 365 天，带 SAN）
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 365 \
  -subj "/CN=example.com" -addext "subjectAltName=DNS:example.com,DNS:*.example.com,IP:10.0.0.5"
# 生成 CSR 提交给 CA
openssl req -new -key key.pem -out req.csr -subj "/C=CN/O=Corp/CN=example.com"
# 查看
openssl x509 -in cert.pem -noout -text
openssl x509 -in cert.pem -noout -subject -issuer -dates -fingerprint -sha256
openssl req -in req.csr -noout -text -verify
```

## 检查远程 TLS

``` bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null | openssl x509 -noout -dates -issuer
openssl s_client -connect example.com:443 -tls1_2          # 测试指定协议版本
openssl s_client -connect mail.example.com:587 -starttls smtp
echo | openssl s_client -connect example.com:443 -showcerts 2>/dev/null | grep -E 's:|i:'   # 证书链
```

## 验证与转换

``` bash
openssl verify -CAfile ca.pem cert.pem                    # 验证证书链
openssl verify -CAfile root.pem -untrusted inter.pem cert.pem
# 检查私钥与证书是否匹配（模数哈希应相同）
openssl x509 -in cert.pem -noout -modulus | openssl md5
openssl rsa  -in key.pem  -noout -modulus | openssl md5
# 格式转换
openssl pkcs12 -export -in cert.pem -inkey key.pem -certfile chain.pem -out bundle.p12
openssl pkcs12 -in bundle.p12 -nodes -out all.pem
openssl x509 -in cert.der -inform der -out cert.pem
```

## 其他用途

``` bash
openssl rand -hex 32                    # 随机数/密码
openssl dgst -sha256 file               # 哈希
openssl enc -aes-256-cbc -pbkdf2 -salt -in a -out a.enc    # 对称加密
openssl passwd -6 'password'            # 生成 shadow 用的哈希
openssl speed aes-256-gcm               # 算法性能测试
```

## 证书链

``` mermaid
flowchart TD
    A["根 CA 证书 自签名 预置在系统信任库"] --> B["中间 CA 证书"]
    B --> C["服务器证书 CN 与 SAN"]
    C --> D["服务器私钥 绝不外传"]
```

图中：浏览器验证时从服务器证书逐级向上，直到一个受信任的根；服务器应发送 **完整链**（服务器证书 + 中间证书），根证书不用发。

## 注意

  - 现代浏览器**只看 SAN**，不看 CN，务必写 `subjectAltName`。
  - 私钥权限 600；不要用 `-nodes` 保存重要私钥而不加保护。
  - 避免 SHA-1、RSA \< 2048；优先 ECDSA P-256 或 Ed25519（取决于客户端兼容性）。
  - 自动签发证书见 [Let's Encrypt 与 certbot](0601_Security_LetsEncrypt.md)。

## Reference

  - `man openssl`、[OpenSSL
    Cookbook](https://www.feistyduck.com/library/openssl-cookbook/)
