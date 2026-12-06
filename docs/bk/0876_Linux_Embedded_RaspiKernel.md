-----

| Title     | Linux Embedded RaspiKernel                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:41Z`                               |
| Updated @ | `2026-12-06T04:40:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/876) |

-----

# Raspberry Pi 内核

Raspberry Pi
使用**树莓派基金会维护的内核分支**（`raspberrypi/linux`）：包含主线尚未合入的驱动（VideoCore、摄像头、DSI、CSI）、**设备树
overlay**、特定配置。Pi 是学习**嵌入式 Linux 内核与驱动开发**的理想平台，见
[驱动开发环境搭建](0800_Driver_Dev_Environment.md)。

## 内核与引导

``` mermaid
flowchart TD
    A["上电 SoC 内置 ROM"] --> B["VideoCore GPU 先启动 读取 EEPROM 或 SD 上 bootcode"]
    B --> C["start.elf 固件 读取 config.txt 加载 设备树 dtb 与 overlay"]
    C --> D["加载 kernel8.img 内核 initramfs 可选 传递 cmdline.txt 参数"]
    D --> E["内核 启动 驱动 绑定 设备树 设备"]
```

图中：Pi 的 **GPU（VideoCore）先于 ARM 启动**，由固件读取 `config.txt` 与设备树；ARM
内核是被固件加载的，**不是 U-Boot**（尽管可以链式使用 U-Boot）。

| 文件（`/boot/firmware`）                           | 作用                                                                                                                  |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `config.txt`                                   | 固件配置：`dtoverlay=`、`dtparam=`、`arm_64bit=1`、`kernel=`、`gpu_mem`、`enable_uart=1`、超频                                   |
| `cmdline.txt`                                  | 内核命令行（单行）：`root=PARTUUID=... console=serial0,115200 console=tty1 rootwait`，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md) |
| `kernel8.img`、`kernel7l.img`、`kernel_2712.img` | 64 位 / 32 位 / Pi 5 内核                                                                                               |
| `bcm2711-rpi-4-b.dtb`、`bcm2712-rpi-5-b.dtb`    | 设备树                                                                                                                 |
| `overlays/*.dtbo`                              | 设备树 overlay                                                                                                         |
| `initramfs8`                                   | 可选                                                                                                                  |

## 配置与 overlay

``` text
# config.txt
arm_64bit=1
dtparam=i2c_arm=on,spi=on,audio=on
dtoverlay=w1-gpio,gpiopin=4
dtoverlay=gpio-fan,gpiopin=14,temp=60000
dtoverlay=vc4-kms-v3d
dtoverlay=disable-bt                       # 把 PL011 串口让给 GPIO（/dev/ttyAMA0）
enable_uart=1
```

``` bash
dtoverlay -l ; dtoverlay -h w1-gpio ; sudo dtoverlay w1-gpio gpiopin=4      # 运行时加载（见 [设备树 overlay](0822_Linux_Driver_DTOverlay.md)）
vcgencmd measure_temp ; vcgencmd get_throttled ; vcgencmd get_config int    # 温度、降频标志（0x50005 = 欠压/降频）、固件配置
raspi-config                                                                # 启用 I2C/SPI/摄像头/Overlay FS（只读根，见 [squashfs 与只读根文件系统](0873_Linux_Embedded_SquashfsRO.md)）
pinctrl get 4 ; pinctrl set 4 op dh                                         # 引脚复用与 GPIO（新工具，取代 raspi-gpio）
```

引脚与设备见 [GPIO](0445_Driver_Hardware_GPIO.md)、[pinctrl
子系统](0817_Linux_Driver_Pinctrl.md)；I2C/SPI 见
[I2C](https://junxnone.github.io/xwiki/#/0444_Hardware_Board_Interconnect)。

## 自编译内核

``` bash
sudo apt install git bc bison flex libssl-dev make libncurses-dev
git clone --depth=1 -b rpi-6.6.y https://github.com/raspberrypi/linux ; cd linux
# 本机编译（慢）：make bcm2711_defconfig ；交叉编译（快，在 x86 主机）：
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- bcm2711_defconfig       # Pi 4/400/CM4；Pi 5 用 bcm2712_defconfig；Pi 3 bcmrpi3 → bcm2711? 用 bcm2711_defconfig 的对应 defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- menuconfig               # 见 [内核配置 menuconfig](0354_Linux_Kernel_Config.md)
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image modules dtbs
sudo make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- INSTALL_MOD_PATH=/mnt/rootfs modules_install
sudo cp arch/arm64/boot/Image /mnt/boot/kernel8-custom.img ; sudo cp arch/arm64/boot/dts/broadcom/*.dtb /mnt/boot/ ; sudo cp arch/arm64/boot/dts/overlays/*.dtb* /mnt/boot/overlays/
echo 'kernel=kernel8-custom.img' | sudo tee -a /mnt/boot/config.txt           # 指向自编译内核；保留原内核便于回退
```

工具链见 [交叉编译工具链](0872_Linux_Embedded_Toolchain.md)，内核编译见
[编译与安装内核](0355_Linux_Kernel_Build.md)；也可
`rpi-update`（测试内核/固件）、`sudo apt install linux-image-rpi-*`
官方包。

## 写驱动与调试

| 主题             | 做法                                                                                                                                     |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| 外部模块           | `sudo apt install raspberrypi-kernel-headers`（或 `linux-headers-rpi-v8`），Makefile 同 [最小内核模块](0424_Driver_Module_Hello.md)               |
| 设备树 overlay 开发 | `dtc -@ -I dts -O dtb -o my.dtbo my.dts`，复制到 `/boot/firmware/overlays/`，`dtoverlay=my`，见 [设备树 overlay](0822_Linux_Driver_DTOverlay.md) |
| GPIO 驱动实验      | 点灯：`gpio-leds`，见 [LED 子系统](0830_Linux_Driver_LED.md)；按键 `gpio-keys`，见 [input 子系统](0829_Linux_Driver_Input.md)                          |
| 串口控制台          | `enable_uart=1`，USB-TTL 接 GPIO14/15，`console=serial0,115200`，见 [UART 与 tty 子系统](0824_Linux_Driver_UARTtty.md)                          |
| 早期调试           | `earlycon`，见 [earlyprintk 与 netconsole](0863_Linux_Debug_Earlyprintk.md)                                                               |
| 看启动信息          | `dmesg`、`vcdbg log msg`（GPU 日志）                                                                                                        |
| 内核崩溃调试         | `pstore`/`ramoops` 支持有限，串口 + `panic=10`，见 [oops 与 panic 分析](0462_Driver_Debug_Oops.md)                                                 |
| QEMU 模拟        | `qemu-system-aarch64 -M raspi3b`（有限）                                                                                                   |
| JTAG           | Pi 4 通过 GPIO 的 ARM JTAG（`enable_jtag_gpio=1`），见 [JTAG 与 OpenOCD](0857_Linux_Driver_JTAG.md)                                            |
| 实时             | PREEMPT\_RT 补丁/`linux-image-rpi-*-rt`，见 [PREEMPT\_RT](0791_Linux_RT_PREEMPTRT.md)                                                      |

## 与主线关系

树莓派内核**逐步向上游合入**（Pi 4/5 大部分外设在主线 6.x），但
VideoCore（`vc4`、`bcm2835-isp`、`unicam`、`rp1`）、固件接口等仍有大量派生补丁。**向主线贡献**见
[第一个内核补丁](0869_Linux_Dev_FirstPatch.md)；发行版：Raspberry Pi
OS（Debian）、Ubuntu、Arch ARM、Yocto `meta-raspberrypi`（见 [Yocto
recipe 与 layer](0870_Linux_Embedded_YoctoRecipe.md)）、Buildroot。

## 常见问题

| 现象                      | 处理                                                                                                     |
| ----------------------- | ------------------------------------------------------------------------------------------------------ |
| 彩虹方块/降频                 | 供电不足（`vcgencmd get_throttled`），5V/3A 电源，见 [thermal 框架](0797_Linux_Kernel_thermal.md)                   |
| 自编译内核无法启动               | 缺 dtb/overlays、`kernel=` 名称错、`cmdline.txt` 根设备（PARTUUID）、`modules` 版本不匹配（`uname -r` 与 `/lib/modules/`） |
| 串口 `ttyAMA0` vs `ttyS0` | Pi 3/4 蓝牙占用 PL011，见 `disable-bt` 或 `miniuart-bt`                                                       |
| I2C/SPI 设备不出现           | `dtparam=i2c_arm=on`，加载 `i2c-dev`，`i2cdetect -y 1`                                                     |
| 摄像头                     | `libcamera`，见 [Media Controller](0845_Linux_Driver_MediaController.md)                                 |

## Reference

  - [Raspberry Pi
    内核编译](https://www.raspberrypi.com/documentation/computers/linux_kernel.html)
  - [config.txt
    文档](https://www.raspberrypi.com/documentation/computers/config_txt.html)
