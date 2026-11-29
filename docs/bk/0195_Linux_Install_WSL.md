-----

| Title     | Linux Install WSL                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:20Z`                               |
| Updated @ | `2026-11-29T16:04:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/195) |

-----

# WSL

WSL（Windows Subsystem for Linux）让你在 Windows 上直接运行 Linux
命令行环境，无需虚拟机和双系统。WSL2 使用轻量级虚拟机运行真实的 Linux
内核，兼容性和性能都比 WSL1 好。

## WSL1 与 WSL2

| 项目                 | WSL1                       | WSL2                 |
| ------------------ | -------------------------- | -------------------- |
| 实现方式               | 把 Linux 系统调用翻译为 Windows 调用 | 轻量级虚拟机，运行真实 Linux 内核 |
| 系统调用兼容性            | 部分不支持                      | 完整                   |
| Linux 文件系统性能       | 一般                         | 快（在 ext4 虚拟磁盘内）      |
| 跨系统访问 Windows 文件性能 | 较快                         | 较慢（经 9P 协议）          |
| Docker / systemd   | 不支持                        | 支持                   |
| 网络                 | 与 Windows 共用               | 默认 NAT，可配置镜像模式       |

表后说明：优先选 WSL2；仅在大量访问 `/mnt/c` 下的文件、或不能开虚拟化时才考虑 WSL1。

## 安装

在管理员 PowerShell 中：

``` powershell
wsl --install                  # 安装 WSL 并默认安装 Ubuntu
wsl --list --online            # 查看可安装的发行版
wsl --install -d Debian        # 安装指定发行版
wsl --set-default-version 2    # 默认使用 WSL2
wsl -l -v                      # 列出已装发行版及版本、状态
wsl --update                   # 更新 WSL 内核
```

安装后重启，首次启动会要求设置 Linux 用户名和密码（与 Windows 账号无关）。

## 日常使用

``` powershell
wsl                       # 进入默认发行版
wsl -d Ubuntu -u root     # 以指定发行版、用户进入
wsl ls /home              # 直接执行 Linux 命令
wsl --shutdown            # 关闭所有 WSL 实例（修改配置后需要）
wsl --export Ubuntu ubuntu.tar     # 导出备份
wsl --import MyUbuntu D:\wsl\my ubuntu.tar   # 导入到其他盘
wsl --unregister Ubuntu   # 删除发行版（数据会丢失）
```

## 与 Windows 互访

下图展示两个系统如何互相访问文件。

``` mermaid
flowchart LR
    W[Windows 资源管理器] -- "\\\\wsl$\\Ubuntu\\home" --> L[(Linux 文件系统 ext4)]
    L -- "/mnt/c /mnt/d" --> D[(Windows 磁盘)]
    L -- "explorer.exe ." --> W
```

图中：

  - 从 Windows 访问 Linux 文件：资源管理器地址栏输入 `\\wsl$`（或 `\\wsl.localhost`）。
  - 从 Linux 访问 Windows：Windows 盘符自动挂载在 `/mnt/c`、`/mnt/d`。
  - 关键建议：**项目放在 Linux 文件系统（如 `~/work`）内**，不要放在 `/mnt/c` 下，否则 I/O
    性能和文件权限映射都会变差。
  - 在 Linux 中运行 `explorer.exe .` 可在 Windows 资源管理器打开当前目录，`code .` 可用 VS
    Code 打开。

## 启用 systemd

较新的 WSL 版本支持 systemd。在 WSL 内编辑 `/etc/wsl.conf`：

``` ini
[boot]
systemd=true
```

然后在 PowerShell 执行 `wsl --shutdown` 并重新进入。之后可使用
[systemctl](0186_Tools_OS_systemctl.md)。

## .wslconfig 资源配置

在 Windows 用户目录创建 `%UserProfile%\.wslconfig`：

``` ini
[wsl2]
memory=8GB
processors=4
swap=2GB
networkingMode=mirrored    # 镜像网络模式：与 Windows 共用 IP，需较新版本
```

修改后执行 `wsl --shutdown` 生效。默认情况下 WSL2 最多占用约一半物理内存。

## 常见问题

1.  **安装报虚拟化未启用**：在 BIOS 开启虚拟化，并启用 Windows 功能"虚拟机平台"。
2.  **访问不到网络 / DNS 异常**：检查 VPN，必要时在 `/etc/wsl.conf` 里设置
    `generateResolvConf=false` 并手写 `/etc/resolv.conf`。
3.  **内存占用越来越高**：用 `.wslconfig` 限制，或执行 `wsl --shutdown` 释放。
4.  **磁盘占用**：虚拟磁盘 `ext4.vhdx` 只增不减，可用 `diskpart` 的 `compact vdisk` 或
    `wsl --manage <name> --set-sparse true` 回收。
5.  **权限问题**：`/mnt/c` 下文件权限由 `metadata` 挂载选项决定，在 `wsl.conf` 的
    `[automount]` 中配置。

## 相关文章

  - [虚拟机安装](0194_Linux_Install_VM.md)
  - [Ubuntu](0120_Ubuntu.md)
  - [ssh](0011_Tools_Remote_ssh.md)
