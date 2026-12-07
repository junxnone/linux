-----

| Title     | Linux AI uv                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:45Z`                               |
| Updated @ | `2026-12-07T03:32:45Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/941) |

-----

# uv

**uv** 是 Astral 用 Rust 编写的 Python 包与项目管理器，一个工具覆盖
`pip`、`venv`、`pip-tools`、`pipx`、`pyenv`，安装速度比 pip 快一个数量级，并支持跨平台锁定文件
`uv.lock`。

## 安装与基本用法

``` bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv --version
# pip 兼容接口
uv venv && source .venv/bin/activate
uv pip install requests
uv pip compile requirements.in -o requirements.txt
uv pip sync requirements.txt
# 项目模式
uv init demo && cd demo
uv add numpy pandas                 # 写入 pyproject.toml 并锁定
uv add --dev pytest
uv lock ; uv sync                   # 按 uv.lock 复现环境
uv run python main.py               # 自动使用项目环境
```

## 其他能力

| 功能           | 命令                                        |
| ------------ | ----------------------------------------- |
| 管理 Python 版本 | `uv python install 3.12`、`uv python list` |
| 全局命令行工具      | `uv tool install ruff`、`uvx ruff check`   |
| 单文件脚本依赖      | `uv run --with rich script.py`            |
| 指定索引         | `UV_INDEX_URL=...` 或 `--index-url`        |
| 缓存           | `uv cache dir`、`uv cache clean`           |

## 对比

与 [pip](0940_Linux_AI_pip.md) 相比：更快、带锁定与 Python 版本管理；与
[conda](0939_Linux_AI_conda.md) 相比：只管 Python 包，不管 CUDA 等系统库，但 PyTorch 的
wheel 已自带 CUDA 运行时，多数场景足够。

## 注意

  - 国内使用设置镜像：`export
    UV_INDEX_URL=https://pypi.tuna.tsinghua.edu.cn/simple`。
  - CI 中使用 `uv sync --frozen` 确保不改动锁定文件。

## Reference

  - uv 官方文档（docs.astral.sh/uv）
