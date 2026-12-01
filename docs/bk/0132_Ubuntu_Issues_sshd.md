-----

| Title     | Ubuntu Issues sshd                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2024-08-27T08:07:19Z`                               |
| Updated @ | `2026-12-01T07:54:53Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/132) |

-----

# Linux 系统过载 无法通过 ssh 连接

系统负载过高（尤其是**内存耗尽**）时，机器还在运行，但 ssh
登录会**超时、卡在握手、或登录后命令无响应**。本文说明常见原因、如何定位、以及怎样预防。

## 原因

  - 目前观测到的一般为内存不足导致的
      - 多线程编译 `make -jn`
      - 运行占用内存较大的应用时

### 为什么内存不足会连不上 ssh

``` mermaid
flowchart LR
    A["内存耗尽"] --> B["系统大量换页 (swap)<br/>或频繁回收缓存"]
    B --> C["sshd 与登录 shell 的内存页被换出"]
    C --> D["建立连接 / 登录要重新换入<br/>延迟极高，表现为卡住或超时"]
    A --> E["内核 OOM Killer<br/>可能杀掉 sshd 或其子进程"]
```

图中：

  - 内存耗尽后，系统要么**疯狂换页**（`swap` 抖动），要么触发 **OOM Killer**；
  - 换页时 `sshd`、`bash` 的页面也可能被换出，建立连接和登录需要重新换入，等待时间长到客户端超时；
  - OOM Killer 偏爱杀占内存多的进程，运气不好会把 `sshd` 自己或会话进程杀掉。

其他可能的原因：

  - **CPU 过载**：负载远高于核数，sshd 得不到调度；
  - **文件描述符 / 进程数耗尽**：`ulimit -n`、`ulimit -u` 或系统级上限用光，无法新建连接；
  - **磁盘 I/O 阻塞**：登录需要读写文件（`/var/log/wtmp` 等），I/O 卡死时登录也卡；
  - **sshd 并发限制**：`MaxStartups`、`MaxSessions` 达到上限，新连接被拒绝；
  - **网络本身**：与负载无关，用 `ssh -vvv` 区分（见下）。

## 如何确认

``` bash
ssh -vvv user@host                    # 客户端：看卡在哪一步（TCP 连接 / 密钥交换 / 认证）
nc -zv host 22                        # 端口是否能连上：能连上说明机器和 sshd 还活着
```

能登录（或通过串口、IPMI/BMC 控制台、云厂商 VNC 登录）后：

``` bash
free -h; vmstat 1 5                   # 内存与换页：si/so 持续非 0 说明在 swap
dmesg -T | grep -i -E "oom|killed process"     # 是否发生过 OOM
journalctl -u ssh --since "1 hour ago"          # sshd 日志（CentOS 为 sshd 服务）
uptime; top -b -n 1 | head -20                  # 负载与占用大户
```

## 解决方案

  - 限制 内存使用
      - `ulimit`
  - 增加 sshd 进程优先级
      - `nice`
      - `renice`

### 限制内存使用

``` bash
ulimit -v 8388608                     # 当前 shell 及子进程的虚拟内存上限 8 GB（单位 KB）
make -j4                              # 编译并行度不要超过 min(核数, 内存/单个编译任务内存)

# 更可靠：用 cgroup 限制一组进程（systemd 环境）
systemd-run --scope -p MemoryMax=8G -p MemorySwapMax=0 make -j8
```

  - `ulimit` 只对当前 shell 生效，不能阻止多进程总量；
  - `systemd-run --scope -p MemoryMax=...` 通过 cgroup
    限制，超出时只杀这一组进程，**不会拖垮整机**；
  - 编译 C++ 大项目时，**并行度按内存估算**：例如每个编译进程约 2 GB，16 GB 内存就最多开 6–7 个。

### 保护 sshd

``` bash
sudo renice -n -10 -p $(pgrep -o sshd)             # 提高 sshd 调度优先级（nice 值越小优先级越高）
sudo systemctl edit ssh                             # 打开 drop-in 配置，写入：
#   [Service]
#   OOMScoreAdjust=-1000                            # 让 OOM Killer 尽量不杀 sshd
#   Nice=-5
sudo systemctl restart ssh
```

  - `nice`/`renice` 见《[nice](/0248_Tools_Process_nice)》；
  - `OOMScoreAdjust=-1000` 让内核几乎不会选择 sshd 作为 OOM 的牺牲者（需要 root 权限设置）；
  - 注意：保护 sshd 只能保证**能登录进去处理问题**，根本上还是要限制出问题的程序。

### 其他预防措施

| 措施                | 说明                                                                                                        |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| 配置合理的 swap / zram | 避免突发内存需求直接触发 OOM；但 swap 过大会让机器长时间卡顿而不是干脆失败                                                                |
| 使用 `earlyoom`     | 在内核 OOM 之前更早、更温和地杀掉占内存最多的进程，保持系统可交互                                                                       |
| 调大 sshd 并发        | `MaxStartups 30:30:100`、`MaxSessions`（`/etc/ssh/sshd_config`）                                             |
| 提前准备带外通道          | 串口、IPMI/BMC、云控制台，机器卡死时仍可登录；见 [BMC 与带外管理](https://junxnone.github.io/xwiki/#/0445_Hardware_Management_BMC) |
| 监控与告警             | 内存使用率、负载、`oom_kill` 计数，见《[sar](/0048_Tools_Networks_sar)》                                                 |

表中两列：「措施」，「说明」。

## Reference

  - [Linux OOM
    Killer](https://www.kernel.org/doc/gorman/html/understand/understand016.html)
  - `man sshd_config`、`man systemd.exec`（`OOMScoreAdjust`）
