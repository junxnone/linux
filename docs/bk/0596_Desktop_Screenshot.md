-----

| Title     | Desktop Screenshot                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:13:56Z`                               |
| Updated @ | `2026-12-06T03:13:56Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/596) |

-----

# 截屏与录屏

Linux 桌面有多种截屏录屏工具，选择取决于显示服务器是 **X11** 还是 **Wayland**（见 [X11 与
Wayland](0285_Desktop_DisplayServer.md)）：Wayland 下应用不能随意抓取其他窗口，必须通过
**xdg-desktop-portal / PipeWire**。

## 截屏

| 工具                     | 适用                | 示例                                        |
| ---------------------- | ----------------- | ----------------------------------------- |
| GNOME 截图               | GNOME             | `PrtSc`、`Shift+PrtSc`（区域）、`Alt+PrtSc`（窗口） |
| `gnome-screenshot`     | GNOME             | `gnome-screenshot -a`                     |
| Spectacle              | KDE               | `spectacle -r`（区域）                        |
| `scrot` / `maim`       | X11               | `maim -s out.png`（选区）                     |
| `grim` + `slurp`       | Wayland (wlroots) | `grim -g "$(slurp)" out.png`              |
| Flameshot              | X11/Wayland       | `flameshot gui`，带标注                       |
| `import` (ImageMagick) | X11               | `import -window root out.png`             |

``` bash
sleep 3; scrot -u window.png                 # 延时截取当前窗口
grim -g "$(slurp)" - | wl-copy               # 区域截图到剪贴板
```

## 录屏

| 工具                           | 说明                                 |
| ---------------------------- | ---------------------------------- |
| OBS Studio                   | 功能最全，直播推流，X11/Wayland（PipeWire 捕获） |
| GNOME 内置                     | `Ctrl+Alt+Shift+R` 录屏              |
| `wf-recorder`                | Wayland 命令行                        |
| `ffmpeg`                     | X11 命令行                            |
| SimpleScreenRecorder / Kazam | X11 图形                             |
| `peek` / `byzanz`            | 录制 GIF                             |

``` bash
# X11：用 ffmpeg 录制整个屏幕 + 音频
ffmpeg -f x11grab -framerate 30 -video_size 1920x1080 -i :0.0 -f pulse -i default \
  -c:v libx264 -preset ultrafast -crf 23 -c:a aac out.mp4
# Wayland (wlroots)
wf-recorder -f out.mp4 -g "$(slurp)"
# 压缩与转 GIF
ffmpeg -i out.mp4 -vf "fps=12,scale=800:-1" out.gif
```

`ffmpeg` 详细用法见 [ffmpeg](0002_Tools_Media_ffmpeg.md)。

## Wayland 捕获流程

``` mermaid
flowchart LR
    A["应用 OBS Flameshot"] --> B["xdg-desktop-portal 请求授权"]
    B --> C["用户在对话框选择屏幕或窗口"]
    C --> D["合成器 Mutter KWin 输出 PipeWire 流"]
    D --> A
```

图中：Wayland 出于安全设计，不允许客户端直接读屏；必须经 portal 弹窗授权，合成器通过 PipeWire 传出画面。

## 提示

  - 硬件编码：`-c:v h264_vaapi`（Intel/AMD）或 NVENC，降低 CPU 占用。
  - 远程服务器无桌面时可用 Xvfb 虚拟屏幕录制。
  - 终端会话录制用 `asciinema` 或 [script 记录终端](0006_Tools_script.md)。

## Reference

  - [Flameshot](https://flameshot.org/)
  - [OBS Studio](https://obsproject.com/)
