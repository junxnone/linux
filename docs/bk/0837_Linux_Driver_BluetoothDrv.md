-----

| Title     | Linux Driver BluetoothDrv                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:27:44Z`                               |
| Updated @ | `2026-12-06T04:27:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/837) |

-----

# 蓝牙驱动

Linux 蓝牙内核栈（**BlueZ 内核部分**）分层：**HCI
核心**（主机控制器接口）、**L2CAP/RFCOMM/SCO/ISO**
协议、**vendor 驱动**（`btusb`、`hci_uart`、`btintel`、`btmtk`、`btqca`）。用户态
`bluetoothd` 与 [蓝牙 bluetoothctl](0593_Desktop_Bluetooth.md) 使用它。

## 架构

``` mermaid
flowchart TD
    A["bluetoothd 用户态 mgmt API 配对 profile"] --> B["内核 mgmt 接口 hci_sock"]
    B --> C["HCI core hci_core 事件 命令 设备管理"]
    C --> D["L2CAP RFCOMM SCO ISO LE 协议"]
    C --> E["传输驱动 btusb hci_uart hci_h4 hci_bcm hci_qca"]
    E --> F["蓝牙芯片 控制器 固件"]
```

图中：蓝牙控制器通过 **USB**（`btusb`）或 **UART**（`hci_uart`）连接 SoC；HCI
层把**命令/事件/数据**与控制器交换，上层协议与 `bluetoothd` 通过 mgmt/HCI
socket 使用。

## 查看与调试

``` bash
hciconfig -a ; sudo btmgmt info ; bluetoothctl show
lsusb | grep -i bluetooth ; lsmod | grep -E 'bluetooth|btusb|btintel|hci_uart'
dmesg | grep -iE 'bluetooth|btusb|firmware|hci'
sudo btmon                                         # 抓 HCI 流量（含命令/事件/ACL），可存 btsnoop 用 Wireshark 打开
sudo hcitool lescan ; sudo hcitool dev
rfkill list bluetooth ; sudo rfkill unblock bluetooth
ls /lib/firmware/intel/ibt-* /lib/firmware/qca/ 2>/dev/null          # 固件
```

`btmon` 是排错利器：看 `HCI Command: Reset`、`Command Complete (error
status)`、连接事件、`Disconnect reason`。

## UART 接口蓝牙（SoC + 模块）

``` dts
&uart1 { status = "okay"; pinctrl-names = "default"; pinctrl-0 = <&uart1_pins>; uart-has-rtscts;
  bluetooth { compatible = "brcm,bcm43438-bt"; max-speed = <3000000>; shutdown-gpios = <&gpio 6 GPIO_ACTIVE_HIGH>;
              device-wakeup-gpios = <&gpio 7 GPIO_ACTIVE_HIGH>; host-wakeup-gpios = <&gpio 8 GPIO_ACTIVE_HIGH>; clocks = <&lpo>; clock-names = "lpo"; }; };
```

要点：**必须 RTS/CTS 硬件流控**；固件通过 UART 在启动时下载（`hciattach`/`hci_uart` 的
`serdev` 驱动自动）；时钟（32.768kHz LPO）、复位/使能 GPIO、唤醒线要接好。串口驱动见 [UART 与 tty
子系统](0824_Linux_Driver_UARTtty.md)，`serdev` 框架让设备驱动直接挂在串口上。

## 驱动骨架（HCI 设备）

``` c
struct hci_dev *hdev = hci_alloc_dev();
hdev->bus = HCI_USB; hdev->open = my_open; hdev->close = my_close; hdev->flush = my_flush;
hdev->send = my_send;                  // 内核要发给控制器的包：命令/ACL/SCO
hdev->setup = my_setup;                // 下载固件、读取版本
hdev->set_bdaddr = my_set_bdaddr;
hci_register_dev(hdev);
// 收到包：hci_recv_frame(hdev, skb)；类型 HCI_EVENT_PKT/HCI_ACLDATA_PKT
```

数据以 `sk_buff` 在驱动与核心之间流转，见
[sk\_buff](0398_Linux_Kernel_Network_SKB.md)；USB 传输见 [USB
驱动](0447_Driver_Hardware_USB.md)。

## 常见问题

| 现象                                         | 原因                                                                                         |
| ------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `Bluetooth: hci0: Failed to load firmware` | 缺固件（`linux-firmware`）或版本不匹配，见 [固件加载](0449_Driver_Hardware_Firmware.md)                     |
| 控制器无响应/反复复位                                | USB 供电/自动挂起（`btusb` 与 `autosuspend`）：`btusb.enable_autosuspend=0`、`usbcore.autosuspend=-1` |
| 与 Wi-Fi 同频干扰                               | 2.4GHz 共存；共存 GPIO；改用 5GHz Wi-Fi                                                            |
| 蓝牙音频断续                                     | 码率、A2DP/SBC 编码质量、干扰，见 [声音 PipeWire 与 PulseAudio](0598_Desktop_Audio.md)                    |
| LE 设备连接参数                                  | `btmgmt conn-info`，连接间隔/延迟                                                                 |
| 休眠后失效                                      | 驱动 resume 问题，见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)                                      |
| 安全                                         | BLE 配对（Just Works/Passkey/OOB）、BlueBorne 类历史漏洞，保持内核更新                                      |

## 技术点

| 技术                            | 说明                                                                        |
| ----------------------------- | ------------------------------------------------------------------------- |
| **BR/EDR（经典）** vs **LE（低功耗）** | 不同的物理层与协议栈，现代芯片双模                                                         |
| **ISO / LE Audio（LC3）**       | 蓝牙 5.2+，6.x 内核支持 CIS/BIS，配合 PipeWire                                      |
| mgmt 接口                       | `btmgmt`，现代配置入口，取代 `hciconfig/hcitool`                                    |
| HCI 命令流                       | Reset → Read Local Version → 固件加载 → 设置事件掩码                                |
| RFCOMM                        | 串口仿真，旧外设                                                                  |
| 配置文件                          | `/etc/bluetooth/main.conf`，见 [蓝牙 bluetoothctl](0593_Desktop_Bluetooth.md) |

## Reference

  - [内核文档 Bluetooth](https://docs.kernel.org/networking/bluetooth.html)
  - [BlueZ](http://www.bluez.org/)
