-----

| Title     | Linux Driver UARTtty                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:25:42Z`                               |
| Updated @ | `2026-12-07T03:47:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/824) |

-----

# UART 与 tty 子系统

串口（UART）是最基础的调试与通信接口。Linux 的 **tty 子系统**分三层：**tty
core**（线路规程、终端语义）、**line discipline**（如 `N_TTY`
行编辑、`N_SLIP`、`N_HCI`）、**底层 UART 驱动（serial core）**。设备节点 `/dev/ttyS*`（PC
串口）、`/dev/ttyUSB*`（USB 转串口）、`/dev/ttyAMA*`/`ttyS*`（SoC）。

``` mermaid
flowchart TD
    A["用户 read write ioctl termios"] --> B["tty core 与 line discipline N_TTY 回显 行缓冲 信号字符"]
    B --> C["serial core uart_driver uart_port"]
    C --> D["硬件 UART 驱动 8250 pl011 imx-uart"]
    D --> E["FIFO 中断 DMA 引脚 TX RX"]
```

图中：应用经 tty core 与线路规程处理行为（Ctrl-C、回显），serial core 提供通用 UART 框架，具体硬件驱动只实现
`uart_ops`。

## 用户态使用

``` bash
ls -l /dev/ttyS* /dev/ttyUSB* ; dmesg | grep -iE 'tty|uart|serial'
stty -F /dev/ttyUSB0 115200 cs8 -cstopb -parenb raw -echo      # 115200 8N1 原始模式
stty -F /dev/ttyUSB0 -a ; sudo setserial -g /dev/ttyS0
screen /dev/ttyUSB0 115200 ; sudo minicom -D /dev/ttyUSB0 -b 115200 ; picocom -b 115200 /dev/ttyUSB0
sudo usermod -aG dialout $USER                                  # 串口权限（Ubuntu/Debian 的 dialout 组）
cat /proc/tty/driver/serial ; cat /proc/tty/drivers
```

`termios` 关键标志：`c_cflag`（波特率 `B115200`、`CS8`、`CSTOPB`、`PARENB`、`CRTSCTS`
硬件流控）、`c_lflag`（`ICANON` 行模式、`ECHO`）、`VMIN/VTIME`（读返回条件）。

## 内核驱动骨架

``` c
static const struct uart_ops my_ops = { .tx_empty = my_tx_empty, .set_mctrl = my_set_mctrl, .get_mctrl = my_get_mctrl,
    .start_tx = my_start_tx, .stop_tx = my_stop_tx, .stop_rx = my_stop_rx, .startup = my_startup, .shutdown = my_shutdown,
    .set_termios = my_set_termios, .type = my_type, .config_port = my_config_port, .verify_port = my_verify_port };
static struct uart_driver my_uart = { .owner = THIS_MODULE, .driver_name = "myuart", .dev_name = "ttyMY", .nr = 4, .cons = MY_CONSOLE };
uart_register_driver(&my_uart);
uart_add_one_port(&my_uart, &d->port);            // probe 中：port.membase/irq/ops/uartclk 等
// 中断中：tty_insert_flip_char(&port->state->port, ch, TTY_NORMAL); tty_flip_buffer_push(...)；发送：uart_circ_chars_pending / uart_xmit_advance
```

## 控制台与调试

| 项              | 说明                                                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 内核控制台          | 启动参数 `console=ttyS0,115200n8`，`earlycon`/`earlyprintk` 更早输出，见 [earlyprintk 与 netconsole](0863_Linux_Debug_Earlyprintk.md) |
| getty          | `systemctl enable serial-getty@ttyS0` 提供串口登录                                                                              |
| `printk` 到串口很慢 | 大量日志拖慢内核（持有 console\_lock）；降低 `loglevel`                                                                                  |
| 8250 兼容        | PC 与许多 SoC 用 `8250/16550`，FIFO 16 字节，`/sys/class/tty/ttyS0/`                                                              |
| 流控             | XON/XOFF（软件）、RTS/CTS（硬件）                                                                                                  |
| RS-485         | `ioctl(TIOCSRS485)`、DT `linux,rs485-enabled-at-boot-time`，方向控制引脚                                                          |

排错：收到乱码 → 波特率/时钟/电平（TTL vs RS-232）不一致；丢字符 → FIFO 溢出/缺流控/中断延迟，开
DMA；`stty` 与对端配置核对。设备树配置见 [设备树](0439_Driver_Model_DeviceTree.md)，引脚复用见
[pinctrl 子系统](0817_Linux_Driver_Pinctrl.md)，时钟 [clk
子系统](0818_Linux_Driver_Clk.md)。

## Reference

  - [内核文档 serial](https://docs.kernel.org/driver-api/serial/index.html)
  - `man 3 termios`
