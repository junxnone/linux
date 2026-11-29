-----

| Title     | Tools OS pip venv                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:09:16Z`                               |
| Updated @ | `2026-11-29T16:09:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/209) |

-----

# pip 与虚拟环境

pip 是 Python 的包管理器。在 Linux 上直接用 pip 往系统 Python
装包，容易与发行版自带的包冲突，因此推荐为每个项目创建**虚拟环境**（virtual
environment）。

## 为什么需要虚拟环境

  - 不同项目依赖不同版本的同一个库，互相冲突。
  - 系统工具（如 apt、部分桌面程序）依赖系统 Python 的特定包，随意升级会破坏系统。
  - 虚拟环境让依赖随项目走，可复现、可删除。

<!-- end list -->

``` mermaid
flowchart TD
    S[系统 Python /usr/bin/python3] --> A[项目 A .venv 依赖 requests 2.31]
    S --> B[项目 B .venv 依赖 requests 2.20]
    S --> C[系统包 由 apt 管理]
```

图中：

  - 虚拟环境通过符号链接复用系统解释器，但拥有独立的 `site-packages` 目录。
  - 项目 A、B 各装各的版本，互不影响；系统包由 apt 管理，不被 pip 触碰。

## 创建与使用 venv

``` bash
sudo apt install python3-venv python3-pip      # Debian 系先安装
python3 -m venv .venv                          # 创建
source .venv/bin/activate                      # 激活（提示符前出现 (.venv)）
which python                                   # 指向 .venv/bin/python
pip install requests                           # 装到虚拟环境里
deactivate                                     # 退出
rm -rf .venv                                   # 删除就是删环境
```

激活本质上是把 `.venv/bin` 放到 `PATH` 最前面，见 [环境变量与
PATH](0202_Tools_Shell_Env.md)。不激活也可以直接 `.venv/bin/python script.py`，适合
cron 和 systemd。

## pip 常用命令

``` bash
pip install pkg                  # 安装
pip install pkg==1.2.3           # 指定版本
pip install -U pkg               # 升级
pip install -r requirements.txt  # 按依赖文件安装
pip uninstall pkg
pip list                         # 已安装
pip show pkg                     # 详情
pip freeze > requirements.txt    # 导出精确版本
pip check                        # 检查依赖冲突
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple   # 换镜像源
```

## externally-managed-environment 报错

较新的 Debian/Ubuntu（如 Ubuntu 23.04+、Debian 12）上直接 `pip install` 会报：

``` text
error: externally-managed-environment
```

这是 PEP 668 的保护：系统 Python 由 apt 管理，禁止 pip 直接改动。正确处理：

| 场景                       | 做法                                             |
| ------------------------ | ---------------------------------------------- |
| 开发项目依赖                   | 使用 venv（上文）                                    |
| 安装命令行工具（如 httpie、yt-dlp） | `pipx install <pkg>`，每个工具独立环境                  |
| 系统级库                     | 优先 `sudo apt install python3-<name>`           |
| 临时、明知风险                  | `pip install --break-system-packages`（**不推荐**） |

``` bash
sudo apt install pipx
pipx ensurepath
pipx install yt-dlp
```

## 其他环境管理工具

| 工具            | 特点                              |
| ------------- | ------------------------------- |
| venv          | 标准库，轻量，推荐默认                     |
| virtualenv    | venv 的前身，功能更多                   |
| pipx          | 隔离安装命令行应用                       |
| conda / mamba | 同时管理 Python 与非 Python 依赖，数据科学常用 |
| uv / poetry   | 更快的依赖解析与项目管理                    |

## 常见问题

1.  **`pip: command not found`**：用 `python3 -m pip` 或安装 `python3-pip`。
2.  **`sudo pip install` 破坏系统**：不要这样做；使用 venv 或 `pip install --user`。
3.  **编译型包安装失败**：缺少编译器或开发头文件，安装 `build-essential` 与 `python3-dev`，见
    [源码编译](0208_Linux_Build_Source.md)。
4.  **虚拟环境移动目录后失效**：venv 内路径是绝对的，迁移后需重建。
5.  **多版本 Python**：用 `python3.11 -m venv .venv` 指定版本，或用
    [update-alternatives](0016_Tools_OS_updatealternatives.md) 管理默认版本。

## 相关文章

  - [APT 包管理](0015_Ubuntu_APT.md)
  - [dpkg](0206_Tools_OS_dpkg.md)
  - [snap](0021_Tools_OS_snap.md)
