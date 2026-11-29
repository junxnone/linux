-----

| Title     | Desktop DisplayManager                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:26Z`                               |
| Updated @ | `2026-11-29T16:53:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/286) |

-----

# 显示管理器

显示管理器（Display
Manager，DM）是开机后出现的**图形登录界面**：负责认证用户、启动图形会话（桌面环境），并管理多用户切换和锁屏后的登录。登录界面出问题（黑屏、循环登录、无法进入桌面）时，往往要在这一层排查。

## 常见的显示管理器

| 显示管理器                      | 常见搭配                     | 特点                           |
| -------------------------- | ------------------------ | ---------------------------- |
| GDM（GNOME Display Manager） | GNOME，Ubuntu 默认          | 功能完整，支持 Wayland，与 GNOME 紧密集成 |
| SDDM                       | KDE Plasma               | 基于 Qt，主题丰富                   |
| LightDM                    | Xfce、MATE、Cinnamon、Unity | 轻量，支持多种 greeter（登录界面）        |
| lxdm                       | LXDE                     | 极简                           |
| ly / greetd                | 窗口管理器用户                  | 终端风格或可编程的轻量登录器               |
| xdm                        | 传统 X                     | 最原始，功能少                      |

## 登录流程

``` mermaid
sequenceDiagram
    participant S as systemd
    participant D as 显示管理器 gdm/sddm
    participant P as PAM 认证
    participant U as 用户会话
    S->>D: 启动 graphical.target 中的 display-manager.service
    D->>D: 启动图形服务 Xorg 或合成器 与登录界面 greeter
    D->>P: 用户输入账号和密码
    P-->>D: 认证通过
    D->>U: 启动会话 desktop session 读取 .desktop 会话文件
    U-->>D: 桌面环境运行 GNOME Plasma Xfce
```

图中：

  - systemd 在达到 `graphical.target` 时启动显示管理器，见 [target
    与启动级别](0255_Linux_systemd_Target.md)。
  - 显示管理器先启动登录界面，用户输入凭据后通过 [PAM 认证](0065_Security_PAM.md) 验证。
  - 认证成功后，根据用户选择的**会话类型**（`/usr/share/xsessions/*.desktop` 或
    `/usr/share/wayland-sessions/*.desktop`）启动对应的桌面环境，会话类型见 [X11 与
    Wayland](0285_Desktop_DisplayServer.md)。

## 查看与切换

``` bash
systemctl status display-manager           # 当前使用的显示管理器服务
cat /etc/X11/default-display-manager       # Debian/Ubuntu 默认 DM 路径
ls /usr/share/xsessions /usr/share/wayland-sessions     # 可选会话
sudo dpkg-reconfigure gdm3                 # 在多个 DM 间选择（Debian/Ubuntu）
sudo systemctl enable --now sddm           # 启用 SDDM（RedHat 系做法：先 disable 原来的 gdm）
```

切换前不要在图形界面里直接重启 DM（会终止所有图形会话，丢失未保存的内容）；先保存工作，或切到文本控制台操作：

``` bash
# Ctrl+Alt+F3 进入文本控制台登录，然后：
sudo systemctl restart gdm3                # 或 sddm / lightdm
```

## 不进入图形界面：命令行模式

服务器或排错时可以让系统默认进入命令行，见 [target 与启动级别](0255_Linux_systemd_Target.md)：

``` bash
sudo systemctl set-default multi-user.target     # 开机进入命令行
sudo systemctl set-default graphical.target      # 恢复图形登录
sudo systemctl isolate multi-user.target         # 立即停止图形界面（回到命令行）
```

## 自动登录

适合单用户电脑、展示屏、测试机。**有安全风险**，只在受控环境使用。

GDM（`/etc/gdm3/custom.conf`）：

``` ini
[daemon]
AutomaticLoginEnable=true
AutomaticLogin=alice
WaylandEnable=false        # 可选：强制 X11
```

SDDM（`/etc/sddm.conf.d/autologin.conf`）：

``` ini
[Autologin]
User=alice
Session=plasma
```

LightDM（`/etc/lightdm/lightdm.conf.d/50-autologin.conf`）：

``` ini
[Seat:*]
autologin-user=alice
```

## 外观与登录界面定制

  - GDM 的主题与背景由 GNOME Shell 主题决定，一般用 `gdm-settings` 或手动修改
    `gresource`，较复杂。
  - SDDM 主题放在 `/usr/share/sddm/themes/`，在 `/etc/sddm.conf` 中
    `Current=主题名`。
  - LightDM 有多种 greeter：`lightdm-gtk-greeter`、`slick-greeter`，配置文件在
    `/etc/lightdm/`。
  - 隐藏用户列表、显示/隐藏关机按钮等可通过各自的 dconf/配置设置。

## 排查

``` bash
journalctl -b -u gdm                        # 或 sddm / lightdm，见 journalctl 文章
journalctl -b -p err | head -50
less /var/log/Xorg.0.log                    # X 服务器日志（Xorg 会话）
cat ~/.xsession-errors                      # 用户会话的错误输出（部分系统）
ls /var/log/lightdm /var/log/gdm3 2>/dev/null
dmesg -T | grep -iE 'drm|nvidia|amdgpu|i915'    # 显卡驱动错误，见 dmesg 文章
```

### 常见现象与处理

| 现象                                    | 可能原因与处理                                                                                                                                  |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| 开机黑屏/只有光标                             | 显卡驱动问题；进文本控制台（Ctrl+Alt+F3）看日志，尝试 `nomodeset`，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)、[NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md) |
| 输入密码后又回到登录界面（循环登录）                    | 家目录权限/磁盘已满；`~/.Xauthority`、`~/.ICEauthority` 属主错误；见 [du df](0226_Tools_File_DiskUsage.md)、[权限](0184_Linux_Permission.md)                 |
| 桌面显示不全/分辨率错误                          | 见 [桌面显示问题](0095_Ubuntu_Issues_DesktopDisplay.md)                                                                                         |
| 登录很慢                                  | 磁盘 I/O、家目录挂载网络文件系统、`systemd-analyze blame` 排查                                                                                            |
| 提示 "Oh no\! Something has gone wrong" | 会话启动失败，用文本控制台查看 `journalctl --user`                                                                                                      |
| 切换 DM 后无法启动                           | 两个 DM 同时启用冲突；只启用一个                                                                                                                       |

## 安装桌面与显示管理器

``` bash
sudo apt install ubuntu-desktop        # 完整桌面（包含 GDM）
sudo apt install kde-plasma-desktop    # KDE，会询问/选择 SDDM 或 GDM
sudo apt install lightdm xfce4         # Xfce + LightDM
```

详情见 [安装桌面](0094_Ubuntu_InstallDesktop.md)、[桌面总览](0057_Desktop.md)。

## 常见问题

1.  **安装了多个 DM，不知道用哪个**：`dpkg-reconfigure` 选择，或 `systemctl` 只启用一个。
2.  **远程桌面进入的是另一个会话**：远程桌面通常创建独立的虚拟会话，不等于登录界面上的会话，见
    [远程桌面](0058_Ubuntu_RemoteDesktop.md)。
3.  **希望服务器不启动图形界面（节省资源）**：设置默认 target 为 `multi-user.target`，必要时卸载桌面。
4.  **锁屏后无法解锁**：切到文本控制台，`loginctl unlock-sessions`，或 `sudo systemctl
    restart gdm3`。
5.  **多用户快速切换**：由 DM 与 logind 配合，`loginctl list-sessions` 查看。

## 相关文章

  - [桌面总览](0057_Desktop.md)
  - [X11 与 Wayland](0285_Desktop_DisplayServer.md)
  - [GNOME](0118_Desktop_GNOME.md)、[KDE](0117_Desktop_KDE.md)
  - [PAM 认证](0065_Security_PAM.md)
