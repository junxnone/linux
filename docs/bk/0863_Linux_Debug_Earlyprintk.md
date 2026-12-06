-----

| Title     | Linux Debug Earlyprintk                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:08Z`                               |
| Updated @ | `2026-12-06T04:39:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/863) |

-----

# earlyprintk 与 netconsole

内核启动**极早期**（控制台驱动尚未初始化）或系统**崩溃后无法登录/没有本地显示**时，普通 `dmesg`
看不到日志。**earlycon/earlyprintk** 让 `printk`
在早期通过**串口/VGA/USB/EFI** 输出，**netconsole**
通过\*\*网络（UDP）\*\*把内核日志发给远程主机，适合没有串口的服务器。

## earlycon / earlyprintk

``` text
# 内核参数（GRUB / U-Boot bootargs）
earlyprintk=serial,ttyS0,115200            # x86：早期串口
earlycon=uart8250,io,0x3f8,115200n8        # 通用：8250 串口（I/O 端口）
earlycon=pl011,0x09000000                  # ARM：PL011 MMIO 地址
earlycon=ns16550a,mmio32,0xfe650000        # SoC UART
earlycon                                   # 若设备树 chosen/stdout-path 指定了串口，可不带参数
earlycon=efifb                             # UEFI 帧缓冲
earlyprintk=dbgp                           # USB debug port（EHCI），无串口时
console=ttyS0,115200n8 loglevel=8 ignore_loglevel     # 正式控制台、输出所有级别日志
```

| 参数                               | 说明                                                  |
| -------------------------------- | --------------------------------------------------- |
| `earlycon`                       | 通用早期控制台（新），在 `console_init` 之前输出，设备按 MMIO/IO 地址直接访问 |
| `earlyprintk`                    | x86 旧机制（`CONFIG_EARLY_PRINTK`），部分架构                 |
| `console=`                       | 正式控制台，可多个，**最后一个**成为 `/dev/console`                 |
| `loglevel`、`ignore_loglevel`     | 控制台日志级别；排查启动问题时显示全部                                 |
| `printk.time=1`、`initcall_debug` | 加时间戳、打印 initcall 耗时                                 |
| `keep_bootcon`                   | 保持早期控制台                                             |

串口驱动细节见 [UART 与 tty 子系统](0824_Linux_Driver_UARTtty.md)，启动全程见
[start\_kernel 与早期启动](0705_Linux_Boot_StartKernel.md)。

## netconsole

内核模块，把 `printk` 通过 UDP 发送到远端；无需串口，适合调试**网络可用但无串口**的机器（崩溃前的最后日志）。

``` bash
# 发送方（被调试机）：本地IP/端口/网卡@本地,目标端口@目标IP/目标MAC
sudo modprobe netconsole netconsole=6665@192.168.1.10/eth0,6666@192.168.1.20/aa:bb:cc:dd:ee:ff
# 内核参数方式：netconsole=6665@192.168.1.10/eth0,6666@192.168.1.20/aa:bb:cc:dd:ee:ff
# 动态配置（configfs）
sudo mount -t configfs none /sys/kernel/config 2>/dev/null
sudo mkdir /sys/kernel/config/netconsole/target1
cd /sys/kernel/config/netconsole/target1
echo 192.168.1.20 | sudo tee remote_ip ; echo 6666 | sudo tee remote_port ; echo eth0 | sudo tee dev_name ; echo 1 | sudo tee enabled
# 接收方
nc -u -l 6666                                   # 或 socat -u udp-recv:6666 -，ncat -u -l 6666 | tee kernel.log
sudo dmesg -n 8                                  # 提高控制台级别，netconsole 才发全部
```

``` mermaid
flowchart LR
    A["内核 printk"] --> B["console 层 注册的 netconsole 控制台"]
    B --> C["不经过 TCP 栈 直接构造 UDP 包 netpoll 轮询 驱动发送"]
    C --> D["网络"]
    D --> E["接收主机 nc -u -l 6666 保存日志"]
```

图中：netconsole 基于 **netpoll**，在不依赖完整协议栈/中断（甚至**panic
之后**）的情况下直接让网卡驱动发包，所以崩溃日志仍能送出；代价是需要网卡驱动支持
`ndo_poll_controller`（现代驱动大多支持）。

## 限制与技巧

| 点           | 说明                                                                                                                     |
| ----------- | ---------------------------------------------------------------------------------------------------------------------- |
| **UDP 不可靠** | 可能丢包，但崩溃时往往足够；可用 `syslogd`/`rsyslog` 接收                                                                                |
| 需要目标 MAC    | 不填时用广播或 ARP；跨路由要填网关 MAC                                                                                                |
| 在网卡驱动之前的日志  | 看不到（启动很早期要用 earlycon）                                                                                                  |
| 扩展格式        | `ncfmt=extended`（sequence、时间戳、`userdata`），便于解析丢失                                                                       |
| 安全          | **明文**，只能在可信网络使用                                                                                                       |
| 与 kdump     | netconsole 看崩溃日志，kdump 保存内存转储，见 [kdump 与 crash](0351_Linux_Debug_kdump.md)、[crash 工具实战](0856_Linux_Debug_CrashTool.md) |
| 其他远程日志      | `pstore`（见 [pstore 与 ramoops](0687_Linux_Debug_pstore.md)）、`SOL`（见 [ipmitool 与 BMC](0840_Tools_OS_ipmitool.md)）、串口服务器  |

## 排错

| 现象             | 原因                                                                                                                           |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| earlycon 无输出   | 地址/类型/波特率错误；设备树 stdout-path；串口时钟未使能（bootloader 已使能才能用，见 [clk 子系统](0818_Linux_Driver_Clk.md)）                                 |
| 正式控制台启动后乱码/卡住  | `console=` 与 earlycon 冲突、波特率不一致                                                                                              |
| netconsole 无日志 | 目标 IP/MAC 错、接收端防火墙、网卡未 up/驱动不支持 netpoll、日志级别过低                                                                               |
| 日志很多拖慢启动       | 串口速率低（115200）时大量 printk 阻塞启动；降 `loglevel`                                                                                    |
| 看不到 oops       | 使用 [oops 与 panic 分析](0462_Driver_Debug_Oops.md)、`panic=10`、`softlockup_panic=1`，见 [内核 oops 速读](0690_Linux_Debug_OopsRead.md) |

## Reference

  - [内核文档
    netconsole](https://docs.kernel.org/networking/netconsole.html)
  - [kernel-parameters
    earlycon](https://docs.kernel.org/admin-guide/kernel-parameters.html)
