-----

| Title     | Tools Text VSCodeRemote                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:01:00Z`                               |
| Updated @ | `2026-12-06T03:01:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/536) |

-----

# VS Code Remote SSH

VS Code 的 **Remote - SSH** 扩展让本地的编辑器界面直接操作远程 Linux
服务器：文件、终端、调试、扩展都运行在远端，本地只渲染界面。适合在没有桌面环境的服务器、开发板、云主机上开发。

## 原理

``` mermaid
flowchart LR
    A["本地 VS Code UI"] -->|ssh| B["远程主机"]
    B --> C["vscode-server 自动安装到 ~/.vscode-server"]
    C --> D["文件系统 终端 调试器"]
    C --> E["远端运行的扩展 如 C++ Python"]
    A -->|端口转发| F["远端的 Web 服务 localhost:3000"]
```

图中：首次连接时 VS Code 通过 ssh 在服务器上下载并启动 `vscode-server`，之后 UI
通过加密通道与它通信；语言服务与扩展都在远端执行，所以速度取决于服务器而不是本机。

## 使用步骤

1.  安装扩展 **Remote - SSH**（`ms-vscode-remote.remote-ssh`）。
2.  配置 `~/.ssh/config`（见 [ssh config
    与跳板机](0235_Tools_Remote_ssh_Config.md)）：

<!-- end list -->

``` text
Host devbox
    HostName 10.0.0.12
    User ops
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 30
Host inner
    HostName 192.168.1.5
    ProxyJump devbox
```

3.  `F1` → "Remote-SSH: Connect to Host" → 选 `devbox`。
4.  打开远端文件夹，在**集成终端**里直接运行命令。
5.  在 "Extensions" 面板里选择 "Install in SSH: devbox" 安装远端扩展。

## 常用技巧

| 需求          | 做法                                                               |
| ----------- | ---------------------------------------------------------------- |
| 免密码         | 配置密钥，见 [ssh 密钥与免密登录](0188_Tools_Remote_ssh_Key.md)               |
| 跳板机         | `ProxyJump`                                                      |
| 端口转发        | "Ports" 面板自动检测并转发，见 [ssh 端口转发](0236_Tools_Remote_ssh_Forward.md) |
| 在远端用 GUI 程序 | `ForwardX11 yes` 或使用 [远程桌面](0058_Ubuntu_RemoteDesktop.md)        |
| 容器内开发       | Dev Containers / Attach to Container                             |
| WSL 内开发     | Remote - WSL，见 [WSL](0195_Linux_Install_WSL.md)                  |

## 常见问题

  - **连接卡在 "Installing VS Code Server"**：服务器无法访问外网，可手动下载 `vscode-server`
    放到 `~/.vscode-server/bin/<commit>/`，或设置
    `remote.SSH.localServerDownload`（让本地下载再上传）。
  - **老系统 glibc 过低**：新版 vscode-server 要求较新的 glibc（≥ 2.28），旧发行版需用旧版 VS
    Code 或自建 sysroot。
  - **服务器资源占用高**：限制 `files.watcherExclude`，排除 `node_modules`，监视器占用见
    [inotify 文件监控](0522_Tools_File_inotify.md)。
  - **断线**：设置 `ServerAliveInterval`，长任务放在
    [tmux](0051_Tools_Remote_tmux.md) 里。

## Reference

  - [VS Code Remote SSH](https://code.visualstudio.com/docs/remote/ssh)
