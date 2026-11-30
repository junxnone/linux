-----

| Title     | Driver Model udev                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:35Z`                               |
| Updated @ | `2026-11-30T03:16:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/438) |

-----

# udev 规则

**udev** 是用户空间的设备管理器（`systemd-udevd`）。内核发现设备后发出 **uevent**，udev
收到后根据**规则文件**创建 `/dev`
节点、设置权限和所有者、创建稳定的符号链接名、加载驱动模块、运行脚本。没有
udev，设备节点要么权限不对，要么名字不稳定（`/dev/sdb` 会随插拔顺序变化）。内核侧对象见 [kobject 与
sysfs](0435_Driver_Model_kobject.md)，服务管理见
[systemd](0187_Linux_systemd.md)。

## 工作流程

``` mermaid
flowchart TD
    A["内核 设备添加 删除 变化"] --> B["uevent 经 netlink 发出 含 ACTION SUBSYSTEM DEVPATH MODALIAS"]
    B --> C["systemd-udevd 接收"]
    C --> D["按顺序读取规则文件 usr/lib/udev/rules.d 与 etc/udev/rules.d"]
    D --> E["匹配键 与 赋值键"]
    E --> F["创建或修改 dev 节点 权限 符号链接"]
    E --> G["RUN 运行程序 ENV 设置环境变量 TAG 标记"]
    E --> H["modprobe 按 MODALIAS 加载驱动"]
    F --> I["写入 udev 数据库 run udev data"]
```

图中：

  - 内核的 devtmpfs 先**创建基本的 `/dev` 节点**（权限默认 root），udev
    随后按规则**调整权限、属组、别名**。
  - 规则是**按文件名字典序、文件内从上到下**逐行执行；同一设备可被多行规则匹配，后面的赋值可覆盖前面的。
  - `MODALIAS` 触发驱动自动加载，见 [总线 设备 驱动](0436_Driver_Model_Bus.md)、[insmod
    rmmod modprobe](0425_Driver_Module_Tools.md)。

## 规则文件位置与优先级

| 路径                                               | 用途                                            |
| ------------------------------------------------ | --------------------------------------------- |
| `/usr/lib/udev/rules.d/`（或 `/lib/udev/rules.d/`） | 发行版/软件包自带，**不要改**                             |
| `/etc/udev/rules.d/`                             | **管理员自定义**，同名文件覆盖上者；文件名以 `NN-name.rules` 控制顺序 |
| `/run/udev/rules.d/`                             | 运行时临时规则                                       |

表中同名文件以 `/etc` 为准，所以覆盖官方规则的方法是复制到 `/etc/udev/rules.d/`
同名修改，或直接新增优先级更高（数字更小）的文件。

## 规则语法

一行规则由逗号分隔的"键"组成：**匹配键**（`==`、`!=`）筛选设备，**赋值键**（`=`、`+=`、`:=`）设定行为。

``` text
# /etc/udev/rules.d/99-mydev.rules
# 匹配 USB 串口芯片，创建稳定名字并开放权限
SUBSYSTEM=="tty", ATTRS{idVendor}=="10c4", ATTRS{idProduct}=="ea60", SYMLINK+="ttyCP2102", MODE="0660", GROUP="dialout"

# 内核 class 为 mydev 的设备：普通用户可访问
KERNEL=="mydev*", SUBSYSTEM=="mydev_class", MODE="0666"

# 设备出现时运行脚本
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="1234", RUN+="/usr/local/bin/on_plug.sh %k"

# 为存储盘按序列号创建稳定链接
SUBSYSTEM=="block", ENV{ID_SERIAL_SHORT}=="ABC123", SYMLINK+="mybackup"
```

| 键                          | 含义                               |
| -------------------------- | -------------------------------- |
| `ACTION`                   | `add`/`remove`/`change`/`bind`   |
| `SUBSYSTEM` / `KERNEL`     | 子系统（tty、block、net…）/ 内核名（`sd*`）  |
| `ATTR{x}` / `ATTRS{x}`     | 当前设备 / **向上遍历父设备**的 sysfs 属性     |
| `ENV{x}`                   | 环境变量（如 udev 内置工具设置的 `ID_*`）      |
| `DRIVER`                   | 绑定的驱动名                           |
| `MODE` / `OWNER` / `GROUP` | 设置权限/所有者/属组                      |
| `SYMLINK+=`                | 创建符号链接                           |
| `NAME=`                    | 网卡重命名（块/字符设备节点名一般不改）             |
| `TAG+="systemd"`           | 打标签，与 systemd 单元 `.device` 联动    |
| `RUN+=`                    | 事件处理结束后运行程序（短任务；长任务用 systemd 服务） |
| `GOTO` / `LABEL`           | 跳转，控制规则流                         |

表中"匹配"类使用 `==`，"赋值"类使用 `=`；两者混用写错（如写成 `=` 当匹配）是最常见的规则错误。`%k` 等替换符如
`%k`（内核名）、`%n`（编号）、`$attr{x}` 可用于脚本参数。

## 调试规则

``` bash
udevadm info -a -n /dev/ttyUSB0                  # 显示设备及其所有父设备的属性（写规则时选择匹配键的来源）
udevadm info -q property -n /dev/sda | head      # 查看 udev 属性 ENV
udevadm monitor --udev --kernel                  # 实时事件（插拔设备观察）
udevadm test /sys/class/tty/ttyUSB0              # 模拟事件，显示每条规则的处理
sudo udevadm control --reload                    # 修改规则后重载（不自动应用到已有设备）
sudo udevadm trigger --action=add --subsystem-match=tty    # 对已有设备重新触发
```

`udevadm info -a` 输出按"设备 → 父设备"链，**只能在同一层级使用 `ATTR`，跨层级需用
`ATTRS`**，但同一条规则里不要混用过多不同层级的父属性。

## 常用实践

``` bash
# 1. 让普通用户访问某 USB 设备（如 Arduino、开发板）
echo 'SUBSYSTEM=="usb", ATTR{idVendor}=="2341", MODE="0666"' | sudo tee /etc/udev/rules.d/99-arduino.rules
sudo udevadm control --reload && sudo udevadm trigger

# 2. 为不同的串口设备起固定名字（按 USB 端口路径 或 序列号）
SUBSYSTEM=="tty", ENV{ID_PATH}=="pci-0000:00:14.0-usb-0:2:1.0", SYMLINK+="ttyLidar"

# 3. 查看稳定名字（不依赖插入顺序）
ls -l /dev/disk/by-id/ /dev/disk/by-uuid/ /dev/disk/by-path/ /dev/serial/by-id/
```

块设备的稳定别名（`by-uuid` 等）也由 udev 规则生成，挂载与 `fstab` 用它避免盘符漂移，见
[mount](0260_Tools_OS_mount.md)。

## 网卡命名

systemd 的 `net_setup_link` 规则把网卡命名为 `enp3s0`、`wlp2s0`（可预测命名），取代易变的
`eth0`。要自定义：`/etc/systemd/network/10-lan.link`（`[Match] MACAddress=…
[Link] Name=lan0`），见
[netplan](0268_Tools_Networks_NetworkManager.md)、[ip](0190_Tools_Networks_ip.md)。

## 常见问题

1.  **规则不生效**：忘了 `udevadm control --reload`；匹配键错误（`udevadm info -a`
    对照）；文件名没有 `.rules` 后缀；文件权限/语法错误（`journalctl -u
    systemd-udevd` 会有提示，见 [journalctl](0257_Tools_OS_journalctl.md)）。
2.  **规则对已插入设备无效**：需要 `udevadm trigger` 或重新插拔。
3.  **`MODE` 不生效**：被后面的规则覆盖；提高文件序号（`99-` 最后执行）。
4.  **`RUN` 里的脚本失败**：udev 环境没有 PATH 与用户环境，用绝对路径，输出重定向到日志；长任务用
    `systemd-run` 或服务。
5.  **容器中没有 udev**：容器共享宿主机内核，设备节点用 `--device` 传入，见
    [Docker](0295_Linux_Container_Docker.md)。
6.  **组权限不起作用**：用户需在该组中并重新登录，见 [用户组与 id](0205_Linux_Group.md)。

## 相关文章

  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [cdev 与设备号](0430_Driver_Char_cdev.md)
  - [systemd](0187_Linux_systemd.md)
