-----

| Title     | Desktop HiDPI                                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:14:03Z`                               |
| Updated @ | `2026-12-06T03:14:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/597) |

-----

# HiDPI 与多显示器配置

高分辨率屏幕（4K、2K 笔记本）需要**缩放**以获得合适的界面大小，多显示器还涉及分辨率、位置、主屏与混合 DPI。X11 与
Wayland 的方式不同，见 [X11 与 Wayland](0285_Desktop_DisplayServer.md)。

## 查看

``` bash
xrandr --query                        # X11：输出、分辨率、刷新率
wlr-randr                             # Wayland (wlroots)
gnome-randr 或 gdctl show             # GNOME Wayland
xdpyinfo | grep -E 'dimensions|resolution'
echo $XDG_SESSION_TYPE                # x11 或 wayland
```

## X11 配置

``` bash
xrandr --output HDMI-1 --mode 1920x1080 --rate 60 --right-of eDP-1
xrandr --output eDP-1 --primary
xrandr --output HDMI-1 --off
xrandr --output eDP-1 --scale 0.5x0.5 --mode 3840x2160     # 分数缩放（渲染后缩小，会模糊）
xrandr --dpi 144
# 自定义分辨率
cvt 2560 1440 60
xrandr --newmode "2560x1440_60" <cvt 输出> ; xrandr --addmode HDMI-1 2560x1440_60
```

`~/.Xresources`：`Xft.dpi: 144`，GTK
缩放：`GDK_SCALE=2`、`GDK_DPI_SCALE=0.5`，Qt：`QT_AUTO_SCREEN_SCALE_FACTOR=1`、`QT_SCALE_FACTOR=1.5`。

## Wayland

GNOME/KDE 在设置里**为每个显示器单独设置缩放（100%、125%、150%、200%）**，支持混合 DPI；分数缩放需启用：

``` bash
gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer','xwayland-native-scaling']"
```

X11 应用在 Wayland 下通过 XWayland 渲染，可能模糊（新版本改善）。Electron/Chrome 使用
`--ozone-platform=wayland` 原生渲染更清晰。

## 缩放方式

``` mermaid
flowchart TD
    A["高分屏"] --> B{"缩放方式"}
    B -->|整数倍 200%| C["最清晰 应用原生支持"]
    B -->|分数倍 125% 150%| D["Wayland 合成器缩放 或 X11 渲染后缩放 可能模糊"]
    B -->|仅字体 DPI| E["只放大文字 控件不变"]
```

图中：整数缩放最清晰；分数缩放需要合成器或应用配合，X11 上通常通过过大渲染再缩小，造成模糊和性能损耗。

## 多显示器

  - 显示器位置、主屏、开关在设置→显示器中拖动；命令行用 `xrandr`/`kscreen-doctor`。
  - 笔记本合盖：`logind.conf` 的 `HandleLidSwitchDocked=ignore`。
  - 登录界面(GDM)配置：把 `~/.config/monitors.xml` 复制到 `/var/lib/gdm3/.config/`。
  - 不同刷新率混用（60 + 144Hz）在 X11 下会互相影响，Wayland 无此问题。
  - NVIDIA 驱动对 Wayland 的支持因版本而异，问题排查见
    [桌面显示问题](0095_Ubuntu_Issues_DesktopDisplay.md)。

## 虚拟控制台字体

``` bash
sudo dpkg-reconfigure console-setup      # 选 Terminus 32x16 等大字体
setfont -d                               # 临时放大
```

## Reference

  - [ArchWiki HiDPI](https://wiki.archlinux.org/title/HiDPI)
  - [ArchWiki Multihead](https://wiki.archlinux.org/title/Multihead)
