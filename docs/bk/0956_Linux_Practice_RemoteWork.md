-----

| Title     | Linux Practice RemoteWork                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:36:28Z`                               |
| Updated @ | `2026-12-07T03:36:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/956) |

-----

# 远程办公环境

在家用 Linux 或云主机搭建**可靠的远程办公/开发环境**：安全接入、远程桌面或终端、文件同步、稳定的会话。

## 接入层

| 需求     | 方案                                                                                                            |
| ------ | ------------------------------------------------------------------------------------------------------------- |
| 安全访问内网 | WireGuard / OpenVPN，见 [WireGuard](0582_Tools_Networks_WireGuard.md)、[OpenVPN](0581_Tools_Networks_OpenVPN.md) |
| 无公网 IP | Tailscale、Cloudflare Tunnel、frp                                                                               |
| 跳板与审计  | SSH ProxyJump、堡垒机                                                                                             |

``` text
# ~/.ssh/config
Host dev
  HostName 10.8.0.2
  User alice
  IdentityFile ~/.ssh/id_ed25519
  ProxyJump bastion
  ServerAliveInterval 30
  ControlMaster auto
  ControlPath ~/.ssh/cm-%r@%h:%p
  ControlPersist 10m
```

## 会话与开发

  - **tmux**/`screen`：断线后任务不丢，`tmux new -As work`；
  - **mosh**：弱网、漫游下的 SSH 替代；
  - **VS Code Remote-SSH**：本地编辑器 + 远端运行；
  - 远程桌面：xrdp（RDP）、TigerVNC、NoMachine、Wayland 下用 RustDesk 或 GNOME Remote
    Desktop。

<!-- end list -->

``` bash
sudo apt install xrdp && sudo systemctl enable --now xrdp
sudo ufw allow from 10.8.0.0/24 to any port 3389 proto tcp    # 只对 VPN 网段开放
```

## 文件同步与协作

| 工具                | 用途                  |
| ----------------- | ------------------- |
| rsync / Syncthing | 目录同步、P2P 同步         |
| Nextcloud         | 自建网盘                |
| Git               | 代码与配置，`dotfiles` 仓库 |
| 共享笔记/文档           | Wiki、Markdown       |

## 安全清单

1.  SSH 仅密钥、双因子，见 [双因子认证](0926_Security_2FA.md)；
2.  远程桌面不直接暴露公网，必须经 VPN；
3.  全盘加密、锁屏、系统自动更新；
4.  重要数据备份到异地，见 [3-2-1 备份](0609_Linux_Backup_321Rule.md)；
5.  服务器按 [服务器初始化清单](0951_Linux_Practice_ServerInit.md) 加固。

## Reference

  - OpenSSH、tmux、mosh 文档
