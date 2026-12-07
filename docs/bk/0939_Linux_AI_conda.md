-----

| Title     | Linux AI conda                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:30Z`                               |
| Updated @ | `2026-12-07T03:39:03Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/939) |

-----

# conda 与 mamba

**conda** 是跨语言的包与环境管理器，能安装 Python 以及 CUDA、编译器等非 Python 依赖；**mamba**
是其高速重实现（C++ 求解器，现已并入 conda 的 `libmamba` 求解器）。**Miniforge**
是默认使用 conda-forge 频道的轻量发行版。

## 常用命令

``` bash
# 安装 Miniforge
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-*.sh
conda create -n ml python=3.11 -y
conda activate ml
conda install pytorch pytorch-cuda=12.1 -c pytorch -c nvidia
conda env list ; conda list ; conda deactivate
conda env export --from-history > environment.yml
conda env create -f environment.yml
conda remove -n ml --all
mamba install numpy                      # mamba 命令与 conda 基本一致
```

## 配置

``` bash
conda config --set auto_activate_base false
conda config --add channels conda-forge ; conda config --set channel_priority strict
conda config --set solver libmamba
```

镜像可在 `~/.condarc` 的 `channels`/`default_channels` 中配置，见 [pip
镜像与依赖管理](0940_Linux_AI_pip.md)。

## 对比

| 工具                        | 特点                  | 适用                   |
| ------------------------- | ------------------- | -------------------- |
| conda/mamba               | 管理非 Python 依赖，环境隔离强 | GPU/科学计算、需要特定 CUDA 库 |
| venv + pip                | 轻量、标准               | 纯 Python 项目          |
| [uv](0941_Linux_AI_uv.md) | 极快，pip/venv 的替代     | 纯 Python、CI          |

## 注意

  - 不要混用 `pip` 与 `conda` 大量安装同一包；先 conda 后 pip，且在最后装 pip 包。
  - `base` 环境保持干净。
  - 环境很大：`conda clean -a` 清缓存。

## Reference

  - conda 官方文档、conda-forge
