-----

| Title     | Linux AI pip                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:38Z`                               |
| Updated @ | `2026-12-07T03:39:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/940) |

-----

# pip 镜像与依赖管理

**pip** 是 Python 的包安装器。在国内网络下通常需要配置**镜像**，并通过**虚拟环境**与**锁定文件**保证依赖可复现。

## 镜像

``` bash
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
pip install -i https://mirrors.aliyun.com/pypi/simple requests       # 临时
cat ~/.config/pip/pip.conf
# PyTorch 等带 CUDA 的包用专用索引
pip install torch --index-url https://download.pytorch.org/whl/cu121
# 代理
pip install --proxy http://127.0.0.1:7890 pkg
```

## 虚拟环境与锁定

``` bash
python3 -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install -r requirements.txt
pip freeze > requirements.lock                  # 完整冻结
pip install --require-hashes -r requirements.lock
pip list --outdated ; pip check                 # 过时与依赖冲突
pip download -d wheels -r requirements.txt      # 离线包
pip install --no-index --find-links wheels -r requirements.txt
```

| 做法                            | 说明                                     |
| ----------------------------- | -------------------------------------- |
| `requirements.in` + pip-tools | `pip-compile` 生成带哈希的锁定文件               |
| `pyproject.toml`              | 标准化的项目元数据与依赖声明                         |
| `--user`                      | 装到用户目录；系统 Python 受 PEP 668 保护，应使用 venv |
| 离线                            | 提前下载 wheel，内网使用 `--find-links`         |

## 常见问题

  - `externally-managed-environment`：Debian/Ubuntu 系统 Python 禁止直接 pip，使用
    venv、`pipx` 或 [uv](0941_Linux_AI_uv.md)。
  - 编译失败：缺 `python3-dev`、`build-essential`，或选择预编译 wheel。
  - 与 conda 的选择见 [conda 与 mamba](0939_Linux_AI_conda.md)。

## Reference

  - pip 官方文档、PEP 668
