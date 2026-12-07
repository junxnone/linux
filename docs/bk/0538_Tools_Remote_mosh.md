-----

| Title     | Tools Remote mosh                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:15Z`                               |
| Updated @ | `2026-12-07T04:06:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/538) |

-----

# mosh

mosh（mobile shell）是为**弱网、漫游、高延迟**设计的 ssh 替代：用 UDP 和状态同步协议，网络切换（Wi-Fi 换
4G）、笔记本休眠恢复、丢包时会话不断；并且**本地预测回显**，按键立即显示，没有 ssh 那种卡顿。ssh 基础见
[ssh](0011_Tools_Remote_ssh.md)。

## 工作原理

``` mermaid
flowchart LR
    A["mosh 客户端"] -->|ssh 登录 并启动| B["远端 mosh-server"]
    B -->|返回端口 与 密钥| A
    A -->|UDP 60000-61000 加密 状态同步| B
    B --> C["远端 Shell"]
```

图中：mosh 先用 ssh 认证并启动 `mosh-server`，随后断开 ssh，改用 UDP
通信；通信内容是**屏幕状态**而不是字节流，所以丢包后可直接同步最新画面，IP
变化也能继续（基于加密会话密钥）。

## 安装与使用

``` bash
sudo apt install mosh            # 客户端与服务端都要安装
mosh user@host
mosh --ssh="ssh -p 2222" user@host      # 自定义 ssh 端口
mosh user@host -- tmux attach           # 登录后直接进 tmux
```

## 防火墙

需要放行 UDP `60000–61000`：

``` bash
sudo ufw allow 60000:61000/udp
mosh -p 60001 user@host          # 固定端口
```

## 对比

| 项目        | ssh      | mosh                                     |
| --------- | -------- | ---------------------------------------- |
| 协议        | TCP      | UDP（初始 ssh）                              |
| 断网 / 换 IP | 断开       | 自动恢复                                     |
| 回显延迟      | 等待服务器    | 本地预测                                     |
| 端口转发      | 支持       | **不支持**                                  |
| 滚动回看      | 终端原生     | 无（需搭配 [tmux](0051_Tools_Remote_tmux.md)） |
| 文件传输      | scp、sftp | 不支持                                      |
| 认证        | 多种       | 依赖 ssh                                   |

## 注意

  - 不支持 X11 转发与 ssh agent 转发。
  - 滚动历史需要配合 tmux/screen 使用。
  - 跳板机场景：先用 `ProxyJump` 配置 ssh，再 `mosh --ssh="ssh -J jump"`。
  - 断线很频繁时也可使用 [autossh](0539_Tools_Remote_autossh.md) 保持隧道。

## Reference

  - [mosh 官网](https://mosh.org/)
