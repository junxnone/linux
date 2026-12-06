-----

| Title     | Tools Remote wormhole                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:59Z`                               |
| Updated @ | `2026-12-06T03:01:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/544) |

-----

# magic-wormhole

magic-wormhole 用于在两台电脑之间**一次性、端到端加密地传输文件或文本**：发送方得到一个简短口令（如
`7-crossover-clockwork`），接收方输入口令即可下载，无需双方有公网 IP、开放端口或账号。比 `scp`
配置少，比网盘更私密。

## 使用

``` bash
pip install magic-wormhole          # 或 sudo apt install magic-wormhole
# 发送
wormhole send ./report.pdf
# Sending 1.2 MB file named 'report.pdf'
# Wormhole code is: 7-crossover-clockwork
# 接收（在另一台机器上）
wormhole receive 7-crossover-clockwork
wormhole send --text "hello"        # 发送文本
wormhole send mydir/                # 发送目录（自动打包）
```

| 选项                                 | 含义                |
| ---------------------------------- | ----------------- |
| `--code`                           | 自定义口令（不推荐，弱口令不安全） |
| `--no-qr`                          | 不显示二维码            |
| `--verify`                         | 显示校验字符串，双方核对      |
| `-0` / `--zero`                    | 无需交互确认            |
| `--relay-url` / `--transit-helper` | 自建服务              |

## 原理

``` mermaid
flowchart TD
    A["发送方 生成口令 nameplate-word-word"] --> B["双方连接 mailbox 服务器 交换握手消息"]
    B --> C["PAKE SPAKE2 用口令协商出强密钥"]
    C --> D{"能直连吗"}
    D -->|是 局域网或 NAT 穿透| E["直接传输 加密"]
    D -->|否| F["通过 transit relay 中继 加密数据 服务器看不到明文"]
```

图中：mailbox 服务器只帮双方"碰头"，口令通过
**PAKE**（口令认证密钥交换）变成会话密钥，所以服务器和中间人都拿不到内容；直连失败才走中继，传输的仍是密文。

## 安全特性

  - 口令**一次性**：错误输入一次即作废，防止暴力猜测（猜对概率约 1/65536）。
  - 端到端加密，服务器无法解密。
  - 传输完成后口令失效。

## 适用场景

| 场景           | 说明        |
| ------------ | --------- |
| 临时给同事传文件     | 口头报口令即可   |
| 服务器之间传日志     | 不用配置密钥互信  |
| 在不信任的机器上传小文件 | 一次性，无残留凭据 |

## 对比

| 工具                                                                    | 特点                                                      |
| --------------------------------------------------------------------- | ------------------------------------------------------- |
| [scp](0010_Tools_Remote_scp.md) / [rsync](0044_Tools_Remote_rsync.md) | 需要 ssh 通道与账号                                            |
| `nc`                                                                  | 无加密，需要知道对方地址                                            |
| croc、Syncthing                                                        | 类似思路或持续同步，见 [syncthing](0029_Tools_Remote_syncthing.md) |
| 网盘                                                                    | 第三方保存文件                                                 |

## 注意

  - 默认公共服务器由社区提供；对隐私要求高可自建。
  - 大文件在中继模式下速度受限。

## Reference

  - [magic-wormhole](https://github.com/magic-wormhole/magic-wormhole)
