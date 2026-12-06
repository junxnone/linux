-----

| Title     | Linux Distro openEulerDeepin                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:44:04Z`                               |
| Updated @ | `2026-12-06T02:44:04Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/482) |

-----

# 国产发行版 openEuler 与 Deepin

国内有多个自主维护的 Linux 发行版。其中 **openEuler**（华为发起，面向服务器与云）和
**Deepin**（深度，面向桌面）影响较大。

## 对比

| 项目  | openEuler                      | Deepin        |
| --- | ------------------------------ | ------------- |
| 定位  | 服务器、云、边缘、嵌入式                   | 桌面            |
| 血统  | 独立发行版，与 RPM 系兼容                | 基于 Debian 稳定版 |
| 包管理 | dnf / rpm                      | apt / dpkg    |
| 桌面  | UKUI、DDE、Xfce                  | DDE（自研）       |
| 特色  | LTS 与创新版并行、多架构（x86 ARM RISC-V） | 应用商店、界面精美     |

## openEuler

  - 发布节奏：LTS 版本约每两年，创新版约每半年。
  - 支持多种处理器架构，包括鲲鹏 ARM。
  - 常用于替代 CentOS。

<!-- end list -->

``` bash
cat /etc/openEuler-release
sudo dnf install nginx
```

## Deepin

  - 自研的 DDE 桌面环境，现在也可以安装到其它发行版。
  - 提供自家的应用商店、深度终端、文件管理器。

<!-- end list -->

``` bash
sudo apt update && sudo apt install deepin-terminal
```

## 同类发行版

  - **openKylin**、银河麒麟、统信 UOS（商业版，基于 Deepin 技术）。
  - 使用时的共同点：沿用 Linux 标准工具，镜像源可换成国内站点，见 \[国内镜像源配置\]({{Linux Install
    Mirror}})。

## Reference

  - [openEuler](https://www.openeuler.org/)
  - [Deepin](https://www.deepin.org/)
