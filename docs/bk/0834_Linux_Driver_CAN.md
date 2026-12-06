-----

| Title     | Linux Driver CAN                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:26:51Z`                               |
| Updated @ | `2026-12-06T04:26:51Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/834) |

-----

# CAN 总线

**CAN（Controller Area Network）** 是汽车、工业控制、机器人常用的**多主、差分、广播式**串行总线（速率
125kbps–1Mbps，**CAN FD** 到 8Mbps，**CAN XL** 更高）。Linux 通过 **SocketCAN** 把
CAN 设备当作**网络接口**（`can0`）使用，复用 socket API 与网络工具。

## 帧结构

``` mermaid
flowchart LR
    A["SOF 起始"] --> B["仲裁段 ID 11 位标准 或 29 位扩展 RTR"]
    B --> C["控制段 DLC 数据长度 0到8 FD 到 64"]
    C --> D["数据段 0 到 8 字节"]
    D --> E["CRC ACK EOF"]
```

图中：**ID 同时决定优先级**（数值小者胜出，**非破坏性仲裁**）；没有"目的地址"，节点按 ID 过滤接收；一帧数据最多 8
字节（CAN FD 64 字节）。

## SocketCAN 使用

``` bash
sudo apt install can-utils iproute2
sudo ip link set can0 type can bitrate 500000                 # 经典 CAN 500k
sudo ip link set can0 type can bitrate 500000 dbitrate 2000000 fd on     # CAN FD
sudo ip link set can0 up ; ip -details -statistics link show can0
candump can0 ; cansend can0 123#DEADBEEF ; cansend can0 5A1#11.22.33
cangen can0 -g 10 -I 0x100 -L 8                                # 生成流量
canbusload can0@500000 ; cansniffer can0 ; canplayer -I log.asc ; candump -l can0     # 录制
# 虚拟 CAN（测试）：sudo modprobe vcan; sudo ip link add dev vcan0 type vcan; sudo ip link set up vcan0
```

C 程序：

``` c
int s = socket(PF_CAN, SOCK_RAW, CAN_RAW);
struct ifreq ifr; strcpy(ifr.ifr_name, "can0"); ioctl(s, SIOCGIFINDEX, &ifr);
struct sockaddr_can addr = { .can_family = AF_CAN, .can_ifindex = ifr.ifr_ifindex }; bind(s, (void *)&addr, sizeof addr);
struct can_filter f = { .can_id = 0x123, .can_mask = CAN_SFF_MASK }; setsockopt(s, SOL_CAN_RAW, CAN_RAW_FILTER, &f, sizeof f);
struct can_frame fr = { .can_id = 0x123, .can_dlc = 2, .data = { 0x11, 0x22 } }; write(s, &fr, sizeof fr);
read(s, &fr, sizeof fr);                                        // 阻塞读一帧
```

协议族：`CAN_RAW`、`CAN_BCM`（周期发送/变化监控）、`CAN_ISOTP`（ISO 15765-2 多帧传输，诊断
UDS）、`CAN_J1939`（商用车）。

## 驱动栈

| 层                                     | 说明                                                                                    |
| ------------------------------------- | ------------------------------------------------------------------------------------- |
| 协议（`can-raw`、`can-isotp`、`can-j1939`） | socket 协议族                                                                            |
| CAN 网络设备层（`net/can`）                  | 过滤、统计、`can_rx_register`                                                               |
| **CAN 设备驱动**                          | SoC 内置控制器（`flexcan`、`m_can`、`c_can`、`mcp251x` SPI 芯片、USB-CAN 适配器 `gs_usb`、`peak_usb`） |
| 物理层                                   | CAN 收发器（TJA1050）：差分 CANH/CANL，**终端电阻 120Ω×2**                                         |

驱动是 `net_device` +
`can_priv`：`netdev_ops`（`ndo_start_xmit`）、`do_set_bittiming`、`do_set_mode`、`bittiming_const`（位时间约束）。位时间参数
`tq/prop_seg/phase_seg1/phase_seg2/sjw` 决定**采样点**（典型 87.5%），`ip link` 的
`sample-point`。

``` dts
&can0 { compatible = "bosch,m_can"; clocks = <&clk_hclk>, <&clk_can>; clock-names = "hclk", "cclk"; pinctrl-0 = <&can0_pins>;
        interrupts = <...>; bosch,mram-cfg = <0x0 0 0 32 0 0 1 1>; status = "okay"; };
```

## 排错

| 现象              | 原因                                                                                              |
| --------------- | ----------------------------------------------------------------------------------------------- |
| `candump` 没数据   | 波特率不一致、终端电阻缺失、CANH/CANL 接反、接地/共模                                                                |
| 总线关闭（`BUS-OFF`） | 错误计数过高：线路干扰、波特率错；`ip link set can0 type can restart-ms 100` 自动恢复                                |
| 错误帧             | `candump -e` 查看 error 帧类型；`ip -s -d link show can0` 的 `error-warn/error-pass/bus-off` 计数        |
| 丢帧              | 接收队列/中断延迟，加大 `txqueuelen`、使用 DMA/FIFO，见 [网卡多队列 RSS RPS RFS](0663_Linux_Perf_NICQueues.md)（原理类似） |
| 多节点冲突           | ID 必须唯一（同一 ID 不能由两个节点同时发送不同数据）                                                                  |
| 延迟              | CAN 无实时保证；高实时配合 [PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md)                                       |

## 与上层

车载诊断 UDS（ISO-TP）、CANopen（`canopen` 栈）、J1939、DBC 数据库解码（`cantools`）、ROS
`socketcan_bridge`。

## Reference

  - [内核文档 SocketCAN](https://docs.kernel.org/networking/can.html)
  - [can-utils](https://github.com/linux-can/can-utils)
