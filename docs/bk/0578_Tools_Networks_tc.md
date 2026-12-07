-----

| Title     | Tools Networks tc                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:10:57Z`                               |
| Updated @ | `2026-12-07T04:05:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/578) |

-----

# tc 流量控制

`tc`（traffic control）配置 Linux
的**队列规则（qdisc）、分类（class）、过滤器（filter）**，用于**限速、整形、优先级、模拟网络条件**。只作用于**出站**方向（入站用
ingress 或 IFB 重定向）。网络栈内的位置见 [qdisc 队列规则](0754_Linux_Kernel_Qdisc.md)。

## 概念

``` mermaid
flowchart LR
    A["协议栈发出的包"] --> B["root qdisc"]
    B --> C["filter 分类"]
    C --> D["class 1:10 高优先级"]
    C --> E["class 1:20 限速 1mbit"]
    D --> F["叶子 qdisc fq_codel"]
    E --> F
    F --> G["网卡驱动"]
```

图中：数据包先进入 root qdisc；有类别的 qdisc（如 HTB）用 filter 把包分到不同 class，每个 class
可有自己的速率、优先级和叶子队列。

## 常用 qdisc

| qdisc          | 特点                              |
| -------------- | ------------------------------- |
| `pfifo_fast`   | 老默认，三个优先级 FIFO                  |
| `fq_codel`     | 现代默认，公平队列 + 控制延迟（抗 bufferbloat） |
| `tbf`          | 令牌桶，简单限速                        |
| `htb`          | 层次令牌桶，分层带宽分配（最常用整形）             |
| `netem`        | 网络模拟（延迟、丢包、乱序、重复）               |
| `prio` / `sfq` | 优先级 / 随机公平                      |
| `cake`         | 一体化整形，家用网关好用                    |

## 查看与清除

``` bash
tc qdisc show dev eth0
tc -s qdisc show dev eth0        # 统计：丢包、backlog
tc class show dev eth0
tc filter show dev eth0
sudo tc qdisc del dev eth0 root  # 清除，恢复默认
```

## 模拟网络（netem）

``` bash
sudo tc qdisc add dev eth0 root netem delay 100ms 20ms          # 延迟 100±20ms
sudo tc qdisc change dev eth0 root netem loss 5%                 # 丢包 5%
sudo tc qdisc add dev eth0 root netem delay 50ms loss 1% duplicate 1% reorder 5% 50%
sudo tc qdisc add dev eth0 root netem rate 1mbit                 # 限速
```

用于测试弱网下应用表现、验证重试逻辑，见 [丢包与重传分析](0332_Linux_Perf_PacketLoss.md)。

## 限速（TBF）

``` bash
sudo tc qdisc add dev eth0 root tbf rate 10mbit burst 32kbit latency 400ms
```

## 分类限速（HTB）

``` bash
sudo tc qdisc add dev eth0 root handle 1: htb default 30
sudo tc class add dev eth0 parent 1: classid 1:1  htb rate 100mbit
sudo tc class add dev eth0 parent 1:1 classid 1:10 htb rate 80mbit ceil 100mbit prio 1    # 重要流量
sudo tc class add dev eth0 parent 1:1 classid 1:30 htb rate 20mbit ceil 50mbit  prio 2    # 默认
sudo tc qdisc add dev eth0 parent 1:10 handle 10: fq_codel
sudo tc filter add dev eth0 protocol ip parent 1:0 prio 1 u32 match ip dport 22 0xffff flowid 1:10
```

`rate` 是保证带宽，`ceil` 是可借用的上限。

## 入站限速

入站只能 policing（丢包）或通过 **IFB** 设备重定向后再整形：

``` bash
sudo modprobe ifb numifbs=1 && sudo ip link set ifb0 up
sudo tc qdisc add dev eth0 handle ffff: ingress
sudo tc filter add dev eth0 parent ffff: matchall action mirred egress redirect dev ifb0
sudo tc qdisc add dev ifb0 root tbf rate 20mbit burst 32kbit latency 400ms
```

## 注意

  - 配置在重启后丢失，需写入启动脚本或 networkd/NetworkManager 的 dispatcher。
  - 对虚拟机、容器常作用于其 veth/tap 接口。
  - `tc` 的作用点在软件层，使用网卡 offload（TSO/GSO）时看到的包可能大于 MTU，见
    [ethtool](0575_Tools_Networks_ethtool.md)。

## Reference

  - `man tc`、[LARTC](https://lartc.org/howto/)
