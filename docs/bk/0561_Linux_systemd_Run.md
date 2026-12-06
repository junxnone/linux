-----

| Title     | Linux systemd Run                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:25Z`                               |
| Updated @ | `2026-12-06T03:07:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/561) |

-----

# systemd-run 与 scope

`systemd-run` 把任意命令作为**临时 unit** 运行，让它享受 systemd
的资源控制（cgroup）、日志（journal）、沙箱、定时等能力，而不需要写 unit
文件。基础见 [systemd 概念](0187_Linux_systemd.md) 与 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## 两种模式

| 模式          | 命令                        | 说明                               |
| ----------- | ------------------------- | -------------------------------- |
| service（默认） | `systemd-run cmd`         | systemd 启动并守护，进程是 systemd 的子进程   |
| scope       | `systemd-run --scope cmd` | 命令由调用者启动，只是放进新 cgroup scope，前台运行 |

## 示例

``` bash
# 以服务运行，日志进 journal
sudo systemd-run --unit=mytask --description="backup" /usr/local/bin/backup.sh
journalctl -u mytask -f
# 限制资源：最多 2 GB 内存、50% 的 CPU
systemd-run --user --scope -p MemoryMax=2G -p CPUQuota=50% ./heavy
sudo systemd-run --scope -p IOWeight=10 -p MemoryHigh=1G make -j8
# 定时：5 分钟后执行；每天 3 点执行
systemd-run --on-active=5m /usr/bin/touch /tmp/x
systemd-run --on-calendar='*-*-* 03:00' /usr/local/bin/backup.sh
# 沙箱
sudo systemd-run -p ProtectSystem=strict -p PrivateTmp=yes -p NoNewPrivileges=yes ./untrusted
# 以另一个用户运行，等待并显示输出
sudo systemd-run -p User=nobody --wait --pipe -- id
# 交互式 Shell 放入 scope
systemd-run --user --scope -p MemoryMax=4G bash
```

| 选项                            | 含义                          |
| ----------------------------- | --------------------------- |
| `--unit=`                     | unit 名称                     |
| `-p KEY=VAL`                  | 设置 unit 属性（同 .service 中的指令） |
| `--scope`                     | 使用 scope                    |
| `--user`                      | 用户 systemd 实例               |
| `--wait` / `--pipe`           | 等待结束并返回退出码 / 连接 stdio       |
| `--on-active` `--on-calendar` | 创建临时 timer                  |
| `--remain-after-exit`         | 保留 unit 供查看状态               |

## 资源控制常用属性

| 属性                         | 作用                   |
| -------------------------- | -------------------- |
| `MemoryMax` / `MemoryHigh` | 内存硬上限 / 软上限（超过则回收变慢） |
| `CPUQuota`                 | CPU 上限，如 `200%` 即两个核 |
| `CPUWeight` / `IOWeight`   | 相对权重                 |
| `TasksMax`                 | 进程/线程数上限             |
| `IOReadBandwidthMax`       | 磁盘读带宽上限              |

背后是 cgroup v2，见 [cgroup v2](0412_Linux_Kernel_Container_cgroupv2.md)。

## 管理

``` bash
systemctl status mytask
systemctl --user list-units --type=scope
systemd-cgls                       # cgroup 树
systemd-cgtop                      # 各 cgroup 资源占用
systemctl stop mytask
```

## 与 nohup/at 对比

``` mermaid
flowchart TD
    A["要后台运行一条命令"] --> B{"需要资源限制 日志 沙箱 定时"}
    B -->|是| C["systemd-run"]
    B -->|否 简单后台| D["nohup 或 tmux"]
    C --> E["service 守护 或 scope 受控前台"]
```

图中：需要可管理、可限制的运行方式用 systemd-run；简单场景用 [nohup 与
disown](0251_Tools_Process_nohup.md)。

## Reference

  - `man systemd-run`、`man systemd.resource-control`
