-----

| Title     | Linux Perf pyspy                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:59Z`                               |
| Updated @ | `2026-12-06T03:29:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/674) |

-----

# py-spy 与 Python 剖析

**py-spy** 是 Python
的**采样剖析器**：从**外部**读取目标进程内存获取调用栈，**无需修改代码或重启**，对生产进程影响很小。可生成火焰图、实时
top 视图、一次性 dump 栈。通用火焰图读法见 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md)。

## 安装与使用

``` bash
pip install py-spy
sudo py-spy top --pid 12345                      # 类似 top，实时显示最耗时函数
sudo py-spy record -o profile.svg --pid 12345 -d 30      # 采样 30 秒，生成火焰图
sudo py-spy record -o profile.json -f speedscope --pid 12345   # speedscope 格式
sudo py-spy dump --pid 12345                     # 打印当前所有线程的调用栈（定位卡死/死循环）
py-spy record -o p.svg -- python app.py          # 直接启动并剖析
sudo py-spy record --native -o p.svg --pid 12345 # 包含 C 扩展（numpy 等）的原生栈
sudo py-spy record -r 200 --idle --pid 12345     # 采样率 200Hz；--idle 包含等待中的线程
sudo py-spy record --subprocesses -o p.svg --pid 12345   # 包括子进程（gunicorn worker）
```

| 参数          | 含义                           |
| ----------- | ---------------------------- |
| `-d` / `-r` | 时长 / 采样率（默认 100Hz）           |
| `--gil`     | 只采持有 GIL 的线程                 |
| `--idle`    | 包含空闲线程（看等待）                  |
| `--native`  | 混合 Python 与 C 栈              |
| `-f`        | 格式：flamegraph、speedscope、raw |

需要 root（或 `CAP_SYS_PTRACE`）；容器内需加 `--cap-add=SYS_PTRACE`。

## 常见用途

| 场景                  | 命令                               |
| ------------------- | -------------------------------- |
| 服务 CPU 飙高           | `py-spy top` 找热点函数               |
| 请求卡住/死锁             | `py-spy dump` 看所有线程停在哪           |
| 评估优化前后              | 前后各生成火焰图对比                       |
| gunicorn/celery 多进程 | `--subprocesses` 或逐个 PID         |
| 与 C 扩展              | `--native` 看是否时间在 numpy/torch 内部 |

## 工作原理

``` mermaid
flowchart LR
    A["py-spy 进程"] -->|process_vm_readv 读取目标内存| B["Python 解释器内部结构"]
    B --> C["还原线程 当前帧 函数名 行号"]
    C --> D["按固定频率采样 聚合调用栈"]
    D --> E["火焰图 或 top 视图"]
```

图中：py-spy 通过读取目标进程内存**解析 CPython
解释器的内部数据结构**，不注入代码、不暂停进程（默认），所以对运行中的服务扰动极小；与
`cProfile`（需要装饰，开销大）形成对比。

## 其他 Python 剖析工具

| 工具                                    | 特点                                                          |
| ------------------------------------- | ----------------------------------------------------------- |
| `cProfile` + `snakeviz`               | 标准库，确定性（开销大）                                                |
| `pyinstrument`                        | 低开销统计，输出友好                                                  |
| `scalene`                             | CPU、内存、GPU 剖析，区分 Python 与原生                                 |
| `memray`、`tracemalloc`                | **内存**剖析与泄漏                                                 |
| `austin`                              | 同样是外部采样                                                     |
| `perf` + `PYTHONPERFSUPPORT=1`（3.12+） | 让 perf 看到 Python 函数名，见 [火焰图](0340_Tools_Perf_FlameGraph.md) |
| Pyroscope                             | 持续剖析，见 Pyroscope 持续剖析                                       |

## 提示

  - GIL 争用时，`--gil` 与 `--idle` 配合判断是计算还是等待。
  - 异步（asyncio）程序栈显示为事件循环，需要结合 `asyncio` 任务名排查。
  - 等待类问题（IO、锁）用 off-CPU 思路，见 [off-CPU 分析](0341_Tools_Perf_OffCPU.md)。

## Reference

  - [py-spy](https://github.com/benfred/py-spy)
