-----

| Title     | Desktop CUPS                                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:13:42Z`                               |
| Updated @ | `2026-12-06T03:13:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/594) |

-----

# 打印 CUPS

**CUPS（Common UNIX Printing System）** 是 Linux
的标准打印系统：接收打印任务、转换格式、排队并发给打印机；支持
IPP Everywhere，现代网络打印机基本无需驱动。

## 基本操作

``` bash
sudo apt install cups
sudo systemctl enable --now cups
sudo usermod -aG lpadmin $USER            # 允许管理打印机
# Web 管理界面
xdg-open http://localhost:631
lpstat -p -d                              # 打印机与默认打印机
lpstat -o                                 # 队列中的任务
lpinfo -v                                 # 发现设备
lpadmin -p office -E -v ipp://192.168.1.50/ipp/print -m everywhere
lpadmin -d office                         # 设为默认
lp -d office -n 2 -o sides=two-sided-long-edge file.pdf
lpr file.txt
cancel -a office                          # 取消该打印机全部任务
cupsenable office ; cupsdisable office
```

## 流程

``` mermaid
flowchart LR
    A["应用 lp lpr"] --> B["cupsd 调度 队列"]
    B --> C["过滤器 转 PDF 到 打印机语言 raster PCL"]
    C --> D["后端 backend usb ipp socket"]
    D --> E["打印机"]
```

图中：任务进入队列后经过一串**过滤器**转换格式，最后由**后端**通过 USB、IPP 或 socket 送达打印机。

## 常见问题

| 现象       | 处理                                                                                            |
| -------- | --------------------------------------------------------------------------------------------- |
| 任务卡住     | `lpstat -o`，`cancel`，检查 `/var/log/cups/error_log`                                             |
| 找不到网络打印机 | 安装 `cups-browsed`、`avahi-daemon`；或手动指定 IPP URI                                                |
| 缺驱动      | `sudo apt install printer-driver-all`，或使用厂商 PPD（HPLIP、Epson）                                  |
| 权限不足     | 加入 `lpadmin` 组                                                                                |
| 共享给局域网   | `cupsctl --share-printers --remote-any`，注意防火墙 631 端口，见 [防火墙](0271_Tools_Networks_Firewall.md) |

## 配置

主配置 `/etc/cups/cupsd.conf`，打印机定义 `/etc/cups/printers.conf`，PPD 在
`/etc/cups/ppd/`。修改后 `sudo systemctl restart cups`。

## Reference

  - [OpenPrinting CUPS](https://openprinting.github.io/cups/)
