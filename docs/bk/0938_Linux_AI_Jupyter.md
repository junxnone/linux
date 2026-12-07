-----

| Title     | Linux AI Jupyter                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:32:16Z`                               |
| Updated @ | `2026-12-07T03:38:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/938) |

-----

# Jupyter 远程

在带 GPU 的 Linux 服务器上运行 **Jupyter
Lab/Notebook**，本地浏览器访问，是常见的数据科学工作方式。关键是**安全地暴露端口**：优先使用
SSH 隧道，不要把无密码的 Jupyter 直接放在公网。

## 安装与启动

``` bash
python3 -m venv ~/jl && source ~/jl/bin/activate
pip install jupyterlab ipykernel
jupyter lab --no-browser --port 8888          # 默认只监听 localhost
jupyter server list                           # 查看 token 链接
jupyter lab password                          # 设置密码
```

## 访问方式

| 方式                 | 命令/做法                                       | 安全性   |
| ------------------ | ------------------------------------------- | ----- |
| SSH 隧道（推荐）         | `ssh -N -L 8888:localhost:8888 user@server` | 高     |
| 反向代理 + HTTPS       | nginx 转发并开 TLS 与鉴权                          | 中高    |
| 直接监听 `0.0.0.0`     | `--ip=0.0.0.0`                              | 低，仅内网 |
| VS Code Remote-SSH | 直接打开 `.ipynb`                               | 高     |

隧道建立后在本地浏览器访问 `http://localhost:8888`。

## 常驻与多环境

``` ini
# ~/.config/systemd/user/jupyter.service
[Service]
ExecStart=%h/jl/bin/jupyter lab --no-browser --port 8888
Restart=on-failure
[Install]
WantedBy=default.target
```

``` bash
systemctl --user enable --now jupyter ; loginctl enable-linger $USER   # 退出登录后继续运行
python -m ipykernel install --user --name proj --display-name "Python (proj)"   # 注册内核
```

使用 conda 环境时见 [conda 与 mamba](0939_Linux_AI_conda.md)。

## 注意

  - 不要以 root 运行；工作目录权限最小化。
  - 长任务放 `tmux` 或脚本，不依赖浏览器连接。
  - 反向代理需要开 WebSocket：`Upgrade` 与 `Connection` 头。

## Reference

  - Jupyter 官方文档
