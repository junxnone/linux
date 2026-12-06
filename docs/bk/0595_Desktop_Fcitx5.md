-----

| Title     | Desktop Fcitx5                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:13:49Z`                               |
| Updated @ | `2026-12-06T03:13:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/595) |

-----

# 输入法 fcitx5

Linux 中文输入依赖**输入法框架**加**输入法引擎**。主流框架是 **fcitx5** 与 **IBus**；fcitx5
轻量、速度快、对中文支持好。Google 拼音的旧方案见 [Google
拼音](0090_Ubuntu_InstallGooglePinyin.md)。

## 安装（Ubuntu）

``` bash
sudo apt install fcitx5 fcitx5-chinese-addons fcitx5-frontend-gtk3 fcitx5-frontend-qt5 fcitx5-config-qt
im-config -n fcitx5                    # 设为默认输入法框架，注销重新登录
```

环境变量（Wayland/X11 通用，`~/.config/environment.d/im.conf` 或
`/etc/environment`）：

``` text
XMODIFIERS=@im=fcitx
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
SDL_IM_MODULE=fcitx
```

Wayland 下推荐使用 `text-input` 协议，GNOME 需要启用对应扩展或使用 `GTK_IM_MODULE` 兼容。

## 配置

``` bash
fcitx5-configtool                      # 图形配置：添加输入法 Pinyin、Shuangpin、五笔
fcitx5-diagnose                        # 诊断环境变量与模块问题
```

| 功能       | 位置/做法                                               |
| -------- | --------------------------------------------------- |
| 切换输入法    | 默认 `Ctrl+Space`                                     |
| 词库       | `fcitx5-pinyin-zhwiki`、`fcitx5-pinyin-moegirl` 等词库包 |
| 云拼音      | 配置→附加组件→Cloud Pinyin                                |
| 皮肤       | `fcitx5-material-color`、`fcitx5-themes`             |
| 剪贴板、快速短语 | 附加组件                                                |

## 架构

``` mermaid
flowchart LR
    A["应用 GTK Qt Electron"] --> B["IM 模块 或 text-input 协议"]
    B --> C["fcitx5 守护进程"]
    C --> D["输入法引擎 拼音 双拼 五笔"]
    D --> E["候选词 窗口"]
    E --> A
```

图中：应用通过 IM 模块把按键交给 fcitx5，由引擎转换成候选词，选择后把文字提交回应用；变量设置错误时就无法唤出。

## 排错

  - 某些应用输不了中文：检查对应 `*_IM_MODULE`，Electron/Chrome 加启动参数
    `--enable-wayland-ime --ozone-platform-hint=auto`。
  - 候选框位置错：Wayland 下用 `fcitx5-frontend-*` 与 `kimpanel`。
  - 同时运行 ibus 与 fcitx 会冲突，`im-config` 只选一个。
  - Flatpak/Snap 应用需要对应的 portal 或兼容设置。

## Reference

  - [Fcitx 5 文档](https://fcitx-im.org/wiki/Fcitx_5)
