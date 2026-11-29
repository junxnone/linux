-----

| Title     | Desktop DisplayServer                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:53:21Z`                               |
| Updated @ | `2026-11-29T16:53:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/285) |

-----

# X11 与 Wayland

Linux 桌面的图形显示由**显示服务器协议**负责：它接收应用的绘制内容、合成成画面、并把键鼠输入分发给窗口。两大协议是老牌的
\*\*X11（X Window System）\*\*和新一代的 **Wayland**。Ubuntu、Fedora 等主流发行版的
GNOME 默认已是 Wayland。

## 架构对比

``` mermaid
flowchart TD
    subgraph X11
      A1[应用 X 客户端] --> XS["X Server Xorg"]
      WM["窗口管理器 / 合成器"] --> XS
      XS --> HW1["内核 DRM/KMS 与输入设备"]
    end
    subgraph Wayland
      A2[应用 Wayland 客户端] --> C["合成器 Compositor：Mutter KWin Sway"]
      C --> HW2["内核 DRM/KMS 与 libinput"]
    end
```

图中：

  - X11：应用把绘制请求发给 **X 服务器**，由独立的窗口管理器/合成器再处理窗口装饰与特效，层次多、历史包袱重。
  - Wayland：**合成器**同时承担显示服务器、窗口管理和合成的角色，应用直接把渲染好的缓冲区交给合成器，流程更短。
  - 关键结论：Wayland 是一套**协议**，不是软件；每个桌面环境各自实现合成器（GNOME 的 Mutter、KDE 的
    KWin、Sway 等）。

| 特性              | X11                 | Wayland                         |
| --------------- | ------------------- | ------------------------------- |
| 诞生              | 1984 年              | 2008 年起，近年成为默认                  |
| 架构              | 客户端-服务器，独立窗口管理器     | 合成器一体化                          |
| 安全性             | 弱：任何客户端可监听按键、截屏其他窗口 | 强：应用隔离，需经门户授权                   |
| 画面撕裂/流畅度        | 需合成器与驱动配合           | 默认无撕裂，帧同步更好                     |
| 多显示器、高 DPI、分数缩放 | 支持差、需变通             | 支持好（每屏独立缩放、刷新率）                 |
| 网络透明（`ssh -X`）  | 原生支持                | 不原生；用 waypipe 等替代               |
| 兼容性             | 几乎所有老软件             | 需 XWayland 兼容层运行 X11 程序         |
| 屏幕共享/截屏/远程桌面    | 简单直接                | 需 PipeWire 与桌面门户，部分工具尚未适配       |
| 全局快捷键/窗口自动化     | 容易（xdotool 等）       | 受限，工具各不相同                       |
| NVIDIA 显卡       | 成熟                  | 近年改善明显（需较新驱动，GBM/Explicit Sync） |

## 如何判断当前会话类型

``` bash
echo $XDG_SESSION_TYPE           # x11 或 wayland
loginctl show-session $(loginctl | awk '/'"$USER"'/ {print $1; exit}') -p Type
echo $WAYLAND_DISPLAY            # 非空说明是 Wayland
echo $DISPLAY                    # X11（或 XWayland）的显示号，如 :0
ps -e | grep -E 'Xorg|Xwayland|gnome-shell|kwin|sway'
xdpyinfo | head                  # 在 XWayland 下也能运行，说明有 X 兼容
```

环境变量含义见 [环境变量与 PATH](0202_Tools_Shell_Env.md)。

## 切换会话类型

登录界面（[显示管理器](0286_Desktop_DisplayManager.md)）中，输入密码前点击右下角齿轮，选择：

| 选项                              | 说明             |
| ------------------------------- | -------------- |
| Ubuntu / GNOME                  | Wayland 会话（默认） |
| Ubuntu on Xorg / GNOME on Xorg  | X11 会话         |
| Plasma (Wayland) / Plasma (X11) | KDE 的两种会话      |

GDM 强制 X11：编辑 `/etc/gdm3/custom.conf`，设置 `WaylandEnable=false` 后重启
gdm。桌面见 [GNOME](0118_Desktop_GNOME.md)、[KDE](0117_Desktop_KDE.md)。

## XWayland：运行旧程序

Wayland 会话里有一个 **XWayland** 服务，让只会 X11
的程序仍可运行（窗口显示为普通窗口）。限制：这些程序之间仍可互相窥探，且缩放时可能模糊。

``` bash
xlsclients                       # 列出正在使用 X 的客户端
GDK_BACKEND=x11 app              # 强制 GTK 程序使用 X11
QT_QPA_PLATFORM=wayland app      # 强制 Qt 程序使用 Wayland
MOZ_ENABLE_WAYLAND=1 firefox     # Firefox 使用 Wayland
```

Electron 应用（VS Code、Chrome 等）可加 `--ozone-platform=wayland` 或
`--ozone-platform-hint=auto`。

## 常见任务与工具差异

| 任务        | X11                                           | Wayland                                                                 |
| --------- | --------------------------------------------- | ----------------------------------------------------------------------- |
| 截屏        | `scrot`、`import`、`xfce4-screenshooter`        | `grim`、GNOME/KDE 自带截图，或 PipeWire 门户                                     |
| 剪贴板命令行    | `xclip`、`xsel`                                | `wl-copy`、`wl-paste`（wl-clipboard）                                      |
| 屏幕录制      | ffmpeg `x11grab`、`SimpleScreenRecorder`       | OBS（PipeWire）、`wf-recorder`；见 [ffmpeg](0002_Tools_Media_ffmpeg.md)      |
| 设置键盘重复/延迟 | `xset r rate`，见 [xset](0008_Tools_OS_xset.md) | 由桌面设置/ dconf 管理                                                         |
| 模拟按键/鼠标   | `xdotool`                                     | `ydotool`、`wtype`（需权限）                                                  |
| 分辨率/多屏    | `xrandr`                                      | `wlr-randr`（wlroots）、桌面设置、`gnome-randr`                                 |
| 远程桌面      | VNC、x11vnc，见 [VNC](0105_Linux_VNC.md)         | RDP（GNOME Remote Desktop）、wayvnc；见 [远程桌面](0058_Ubuntu_RemoteDesktop.md) |
| 输入法       | ibus、fcitx（成熟）                                | 依赖输入法协议，需要正确配置（如 `GTK_IM_MODULE`）                                       |

表后说明：Wayland
为了安全禁止应用随意读取其他窗口/全局输入，因此依赖这些能力的老工具（`xdotool`、`xset`、`xclip`、屏幕取色器等）在原生
Wayland 窗口上不工作，需要使用对应的 Wayland 替代品。

## 选择建议

``` mermaid
flowchart TD
    A[选择会话类型] --> B{需要的软件是否在 Wayland 下可用}
    B -->|"日常桌面、多屏、高分屏、触控"| C[Wayland]
    B -->|"依赖 xdotool 远程桌面 ssh -X 老软件 NVIDIA 老驱动"| D[X11]
    C --> E{遇到问题}
    E -->|"屏幕共享 录屏 输入法 异常"| F[检查 PipeWire 与桌面门户 或切回 X11]
```

图中：

  - 默认使用发行版推荐的会话（现在多为 Wayland），遇到具体软件不兼容时再切换到 X11。
  - 两者可以在登录时随时切换，不影响数据，可放心尝试。

## 排查

``` bash
journalctl -b -u gdm                      # 登录管理器日志，见 journalctl 文章
journalctl --user -b | grep -i -E 'wayland|mutter|gnome-shell'
cat ~/.local/share/xorg/Xorg.0.log        # 非 root 的 X 日志
loginctl list-sessions
```

显示异常（黑屏、分辨率不对、驱动问题）见
[桌面显示问题](0095_Ubuntu_Issues_DesktopDisplay.md)、[NVIDIA
驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)；内核侧的显示框架见 [DRM 与
KMS](0453_Driver_Media_DRM.md)。

## 常见问题

1.  **屏幕共享只能看到黑屏**：应用不支持 PipeWire/门户，换用支持的版本或切 X11。
2.  **某些程序窗口模糊**：XWayland 程序在分数缩放下被放大，设置整数缩放，或让程序原生使用 Wayland。
3.  **全局快捷键/自动化脚本失效**：改用桌面环境本身的快捷键设置，或 X11 会话。
4.  **NVIDIA 驱动下 Wayland 不可用**：驱动太旧或未启用 `nvidia-drm.modeset=1`，升级驱动，见
    [内核启动参数](0356_Linux_Kernel_Cmdline.md)。
5.  **输入法在部分应用无法使用**：检查输入法框架在 Wayland 下的配置。
6.  **想远程使用 GUI**：Wayland 不支持 `ssh -X`，使用 RDP/VNC，或 `waypipe`。

## 相关文章

  - [桌面总览](0057_Desktop.md)
  - [GNOME](0118_Desktop_GNOME.md)、[KDE](0117_Desktop_KDE.md)
  - [显示管理器](0286_Desktop_DisplayManager.md)
  - [xset](0008_Tools_OS_xset.md)
