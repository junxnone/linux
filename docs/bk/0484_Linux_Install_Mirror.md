-----

| Title     | Linux Install Mirror                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:02Z`                               |
| Updated @ | `2026-12-06T02:47:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/484) |

-----

# 国内镜像源配置

从官方源下载软件在国内常常很慢甚至失败，把软件源换成**国内镜像站**可以大幅提速。常见镜像：清华 TUNA、中科大
USTC、阿里云、华为云、网易。配置前建议备份原文件。APT 基础见 [APT
源](0119_Ubuntu_APT_Source.md)。

## 各系统修改方式

| 系统/工具            | 配置文件                                     | 备注                 |
| ---------------- | ---------------------------------------- | ------------------ |
| Ubuntu 22.04 及以前 | `/etc/apt/sources.list`                  | 一行一源               |
| Ubuntu 24.04     | `/etc/apt/sources.list.d/ubuntu.sources` | deb822 格式          |
| Debian           | `/etc/apt/sources.list`                  |                    |
| CentOS/Rocky     | `/etc/yum.repos.d/*.repo`                | 改 baseurl          |
| Arch             | `/etc/pacman.d/mirrorlist`               |                    |
| Alpine           | `/etc/apk/repositories`                  |                    |
| pip              | `~/.config/pip/pip.conf`                 |                    |
| Docker           | `/etc/docker/daemon.json`                | `registry-mirrors` |

## APT 示例

``` bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
sudo sed -i 's#http://archive.ubuntu.com#https://mirrors.tuna.tsinghua.edu.cn#g; s#http://security.ubuntu.com#https://mirrors.tuna.tsinghua.edu.cn#g' /etc/apt/sources.list
sudo apt update
```

Ubuntu 24.04 需要对 `ubuntu.sources` 做同样替换。

## pip 与 Docker

``` bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

``` json
{ "registry-mirrors": ["https://<your-mirror>"] }
```

Docker 镜像加速地址随时间变化，以所用云厂商控制台给出的为准。pip 见 [pip
与虚拟环境](0209_Tools_OS_pip_venv.md)。

## 注意事项

  - 使用 `https` 镜像；换源后若 `apt update` 报签名错误，检查系统时间和 keyring。
  - 版本代号（`jammy`、`noble`）必须与系统一致，`lsb_release -cs` 可查看。
  - 云厂商内网镜像（如 `mirrors.cloud.aliyuncs.com`）在同地域机器上更快。

## Reference

  - [清华 TUNA 镜像帮助](https://mirrors.tuna.tsinghua.edu.cn/help/ubuntu/)
  - [USTC Mirrors](https://mirrors.ustc.edu.cn/help/)
