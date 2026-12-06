-----

| Title     | Linux Software FlatpakAppImage                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:50:53Z`                               |
| Updated @ | `2026-12-06T02:50:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/498) |

-----

# Flatpak 与 AppImage

传统包（deb/rpm）依赖发行版的库版本，同一软件要为各发行版分别打包。**Flatpak**、**AppImage**（以及
[snap](0021_Tools_OS_snap.md)）是**跨发行版的通用打包方案**，把应用与依赖一起带走。

## 对比

| 项目      | Flatpak               | AppImage            | snap                |
| ------- | --------------------- | ------------------- | ------------------- |
| 形态      | 运行时 + 应用，由 Flathub 分发 | 单个可执行文件             | squashfs 镜像 + snapd |
| 安装      | `flatpak install`     | 下载后 `chmod +x` 即可运行 | `snap install`      |
| 沙箱      | bubblewrap + portals  | 默认无                 | AppArmor 等          |
| 更新      | `flatpak update`      | 需手动或 AppImageUpdate | 自动                  |
| 需要 root | 可用户级安装                | 不需要                 | 需要                  |
| 需要守护进程  | 否                     | 否                   | 是（snapd）            |

## Flatpak

``` bash
sudo apt install flatpak
flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install flathub org.videolan.VLC
flatpak run org.videolan.VLC
flatpak list
flatpak update
flatpak uninstall --unused
flatpak info --show-permissions org.videolan.VLC
flatpak override --user --nofilesystem=home org.videolan.VLC   # 收紧权限
```

``` mermaid
flowchart TD
    A["应用 Flatpak"] --> B["Runtime 共享库 org.freedesktop.Platform"]
    A --> C["沙箱 bubblewrap"]
    C --> D["Portals 访问文件 相机 通知"]
    B --> E["宿主 Linux 内核"]
    C --> E
```

图中：应用依赖同一个 Runtime，多个应用共享；访问宿主资源要通过 Portals 并受权限控制。

## AppImage

``` bash
chmod +x App-x86_64.AppImage
./App-x86_64.AppImage
./App-x86_64.AppImage --appimage-extract   # 解包查看
```

需要 FUSE（`libfuse2`）；Ubuntu 22.04+ 需要 `sudo apt install
libfuse2`。AppImage 可用 `appimaged` 或 AppImageLauncher 集成到菜单。

## 选择建议

  - 桌面软件优先 Flatpak（沙箱、可更新）。
  - 免安装、临时试用、U 盘携带用 AppImage。
  - 服务端工具通常仍用发行版包或二进制压缩包。
  - 缺点：体积更大、主题和系统集成偶有问题。

## Reference

  - [Flatpak 文档](https://docs.flatpak.org/)
  - [AppImage](https://appimage.org/)
