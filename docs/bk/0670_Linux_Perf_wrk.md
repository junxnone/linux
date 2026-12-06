-----

| Title     | Linux Perf wrk                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:29:31Z`                               |
| Updated @ | `2026-12-06T03:29:31Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/670) |

-----

# wrk 与 HTTP 压测

`wrk` 是高性能 HTTP 压测工具：多线程 + epoll 事件驱动，单机即可产生数十万
RPS，输出吞吐与**延迟分布**。类似工具：`ab`（Apache
Bench，单线程老旧）、`hey`、`vegeta`、`k6`、`wrk2`（恒定速率）。

## wrk 使用

``` bash
sudo apt install wrk
wrk -t4 -c200 -d30s --latency http://127.0.0.1:8080/
```

| 参数              | 含义                    |
| --------------- | --------------------- |
| `-t`            | 线程数（≈ CPU 核数）         |
| `-c`            | 总连接数（所有线程之和）          |
| `-d`            | 持续时间                  |
| `--latency`     | 打印延迟分布                |
| `-s script.lua` | Lua 脚本（POST、动态参数、多路径） |
| `-H`            | 请求头                   |

输出：

``` text
  Latency Distribution
     50%    1.2ms
     99%   15.8ms
  Requests/sec:  85012.34
  Transfer/sec:  12.40MB
```

## Lua 脚本

``` lua
-- post.lua
wrk.method = "POST"
wrk.body   = '{"user":"a"}'
wrk.headers["Content-Type"] = "application/json"
-- 随机路径
request = function()
  return wrk.format("GET", "/item/" .. math.random(1, 10000))
end
```

`wrk -t4 -c100 -d30s -s post.lua http://host/api`

## 开环与闭环

``` mermaid
flowchart LR
    A["闭环 wrk 固定连接 收到响应才发下个"] --> B["服务变慢 发送也变慢 掩盖延迟 协调遗漏"]
    C["开环 wrk2 hey -q vegeta 固定到达率"] --> D["服务变慢 队列增长 延迟真实上升"]
```

图中：wrk 是**闭环**（并发固定），服务器卡顿时客户端也停止发送，会低估尾延迟（coordinated omission）；要测真实延迟用
**wrk2**（`-R` 固定速率）等开环工具。

``` bash
wrk2 -t4 -c100 -d60s -R 5000 --latency http://host/       # 固定 5000 RPS
hey -z 30s -q 100 -c 50 http://host/                       # 每 worker 100 qps
vegeta attack -rate=2000 -duration=30s < targets.txt | vegeta report
k6 run script.js                                           # 场景化，带阈值
```

## 压测要点

| 要点         | 说明                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------ |
| 压测机资源      | 压测机 CPU、网卡、端口（临时端口耗尽，调 `ip_local_port_range`、复用，见 [TCP 调优与 BBR](0662_Linux_Perf_TCPBBR.md)）不能是瓶颈 |
| 逐步加压       | 找拐点，而不是一次打满                                                                                      |
| keep-alive | 对比有无长连接                                                                                          |
| 预热、取稳定段    | 去掉前几秒                                                                                            |
| 观察服务端      | CPU、连接、GC、队列，见 [USE 方法](0300_Linux_Perf_USE.md)                                                  |
| 真实数据分布     | 路径、参数、payload 大小接近线上                                                                             |
| 不要压生产      | 或做好限流与熔断                                                                                         |

## 服务端观测

``` bash
mpstat -P ALL 1 ; ss -s ; sar -n DEV,TCP 1 ; pidstat -u -r -p <PID> 1
perf top -p <PID>
```

配合 [Nginx 反向代理](0584_Tools_Networks_Nginx.md) 调优
`worker_processes`、`worker_connections`、`keepalive`，并记录结果，见
[容量规划](0637_Linux_Perf_Capacity.md)。

## Reference

  - [wrk](https://github.com/wg/wrk)
  - [wrk2](https://github.com/giltene/wrk2)
  - [Coordinated
    Omission](https://www.scylladb.com/2021/04/22/on-coordinated-omission/)
