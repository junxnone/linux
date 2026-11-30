-----

| Title     | Driver Hardware USB                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:21:59Z`                               |
| Updated @ | `2026-11-30T03:21:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/447) |

-----

# USB 驱动

**USB（Universal Serial
Bus）**是**主机主导的树形总线**：主机控制器（xHCI）轮询所有设备，设备不能主动发起传输。Linux
的 USB 子系统分三层：**主机控制器驱动**、**USB 核心**（枚举、描述符解析、URB 调度）、**设备/接口驱动**（鼠标、U
盘、串口、摄像头）。设备匹配见 [总线 设备 驱动](0436_Driver_Model_Bus.md)。

## 拓扑与描述符

``` mermaid
flowchart TD
    A["xHCI 主机控制器 PCIe 设备"] --> B["Root Hub"]
    B --> C["Hub 集线器"]
    B --> D["设备 U 盘"]
    C --> E["设备 键盘"]
    C --> F["设备 摄像头"]
    D --> G["配置 Configuration"]
    G --> H["接口 Interface 0 Mass Storage"]
    H --> I["端点 Endpoint 批量输入输出"]
```

图中：

  - 设备经过 **Hub** 级联，最多 5 层、127 个设备；所有设备由**主机**按总线地址轮询。
  - **设备描述符**含 VID/PID/类；一个设备有一个或多个**配置**；配置含若干**接口**（一个功能，如 UVC
    摄像头有视频控制接口与视频流接口）；接口含若干**端点**（数据管道）。
  - **USB 驱动绑定到接口**（而不是整个设备），所以一个设备的多个接口可由不同驱动处理。

| 传输类型            | 特点            | 典型用途       |
| --------------- | ------------- | ---------- |
| 控制（Control）     | 双向、可靠，用于枚举与配置 | 所有设备的枚举/请求 |
| 批量（Bulk）        | 可靠、无带宽保证      | U 盘、打印机    |
| 中断（Interrupt）   | 定期轮询、有延迟保证    | 键盘、鼠标、HID  |
| 等时（Isochronous） | 固定带宽、不重传      | 音频、视频（UVC） |

表中"中断"是 USB 主机**定时轮询**设备的传输类型，并不是硬件中断；键盘按键延迟取决于轮询间隔。

| 速度          | 名称                 | 速率            |
| ----------- | ------------------ | ------------- |
| Low / Full  | USB 1.x            | 1.5 / 12 Mbps |
| High        | USB 2.0            | 480 Mbps      |
| Super       | USB 3.0 / 3.2 Gen1 | 5 Gbps        |
| SuperSpeed+ | 3.2 Gen2 / Gen 2x2 | 10 / 20 Gbps  |
| USB4        | 基于 Thunderbolt     | 40 Gbps       |

## 观察

``` bash
lsusb                                          # 设备列表 ID 1d6b:0002 Linux Foundation root hub
lsusb -t                                       # 树形，含驱动名与速度 (480M / 5000M)
lsusb -v -d 046d:c52b | less                   # 完整描述符
ls /sys/bus/usb/devices/                       # 1-1 1-1:1.0 (总线-端口 / 接口)
cat /sys/bus/usb/devices/1-1/{idVendor,idProduct,speed,product,manufacturer}
dmesg -T | grep -i usb | tail                  # 插入/枚举日志 见 dmesg 文章
udevadm monitor --udev --kernel                # 事件，见 udev 规则
sudo usbmon                                    # 抓 USB 包：modprobe usbmon + Wireshark 选 usbmonN，见 wireshark
```

`lsusb -t` 末尾 `480M` 表示 USB 2.0 速度；`5000M` 才是 USB 3.0——常见排查："U 盘很慢"原来插在
USB 2.0 口或线材不支持。

## 编写 USB 驱动

``` c
#include <linux/usb.h>

static const struct usb_device_id my_ids[] = {
    { USB_DEVICE(0x1234, 0x5678) },                      // 按 VID/PID
    { USB_INTERFACE_INFO(USB_CLASS_HID, 1, 1) },         // 或按接口类
    { }
};
MODULE_DEVICE_TABLE(usb, my_ids);

static void my_complete(struct urb *urb)                  // URB 完成回调（原子上下文，不能睡眠）
{
    if (urb->status == 0)
        process(urb->transfer_buffer, urb->actual_length);
    usb_submit_urb(urb, GFP_ATOMIC);                      // 重新提交，持续接收
}

static int my_probe(struct usb_interface *intf, const struct usb_device_id *id)
{
    struct usb_device *udev = interface_to_usbdev(intf);
    struct usb_host_interface *alt = intf->cur_altsetting;
    struct usb_endpoint_descriptor *ep_in;
    int ret = usb_find_common_endpoints(alt, &ep_in, NULL, NULL, NULL);   // 找批量输入端点
    if (ret) return ret;

    struct urb *urb = usb_alloc_urb(0, GFP_KERNEL);
    void *buf = usb_alloc_coherent(udev, 64, GFP_KERNEL, &urb->transfer_dma);
    usb_fill_bulk_urb(urb, udev, usb_rcvbulkpipe(udev, usb_endpoint_num(ep_in)), buf, 64, my_complete, NULL);
    urb->transfer_flags |= URB_NO_TRANSFER_DMA_MAP;
    return usb_submit_urb(urb, GFP_KERNEL);               // 提交，异步完成
}
static void my_disconnect(struct usb_interface *intf) { /* usb_kill_urb; 释放资源 */ }

static struct usb_driver my_drv = { .name = "myusb", .id_table = my_ids, .probe = my_probe, .disconnect = my_disconnect };
module_usb_driver(my_drv);
```

要点：

  - 一切数据传输通过 **URB（USB Request Block）**：分配 → 填充 → `usb_submit_urb` →
    异步在**完成回调**里处理；同步 API 有
    `usb_control_msg`、`usb_bulk_msg`（会睡眠，仅进程上下文）。
  - **完成回调在原子上下文**，不能睡眠，重新提交用 `GFP_ATOMIC`。
  - **`disconnect`** 必须能被随时调用（拔掉设备）：先 `usb_kill_urb` 取消所有 URB，再释放。
  - 缓冲区要**可 DMA**（`kmalloc`/`usb_alloc_coherent`），不能在栈上，见
    [DMA](0442_Driver_Hardware_DMA.md)。

## 用户态驱动：libusb 与 usbfs

不需要内核驱动时，用户程序可以通过 **libusb**（经 `/dev/bus/usb/BBB/DDD`）直接收发：

``` bash
sudo apt install libusb-1.0-0-dev
# C: libusb_open_device_with_vid_pid(...); libusb_claim_interface(...); libusb_bulk_transfer(...)
```

适合调试、烧录工具、自定义设备。让普通用户访问需要 udev 规则：

``` text
SUBSYSTEM=="usb", ATTR{idVendor}=="1234", ATTR{idProduct}=="5678", MODE="0666"
```

见 [udev 规则](0438_Driver_Model_udev.md)。内核
`usbhid`、`usb-storage`、`uvcvideo`、`cdc_acm`（USB
串口）等是常见的内核驱动；`usbserial` 系列把 USB 转串口芯片映射为
`/dev/ttyUSB*`。

## 电源管理

USB \*\*自动挂起（autosuspend）\*\*会让空闲设备进入低功耗，可能引起"鼠标/Wi-Fi 无响应"：

``` bash
cat /sys/bus/usb/devices/1-1/power/control          # auto（允许挂起）| on（禁用）
echo on | sudo tee /sys/bus/usb/devices/1-1/power/control
cat /sys/bus/usb/devices/1-1/power/autosuspend_delay_ms
# 内核参数：usbcore.autosuspend=-1 全局禁用
```

见 [电源管理](0448_Driver_Hardware_PowerManagement.md)。

## 常见问题

1.  **插上没反应**：`dmesg` 看 `device descriptor read/64, error
    -71`（线材/端口/供电问题），换线与端口。
2.  **U 盘速度慢**：接在 USB 2.0 口；`lsusb -t` 看速度，检查是否为 UAS 驱动（`uas`）。
3.  **设备被 `usb-storage` 占用想用 libusb**：`modprobe -r` 或用
    `libusb_detach_kernel_driver`。
4.  **串口设备名变化**：用 udev 规则按序列号创建符号链接，见 [udev
    规则](0438_Driver_Model_udev.md)。
5.  **虚拟机里使用 USB 设备**：QEMU/libvirt USB 直通，见
    [KVM](0298_Linux_Virtualization_KVM.md)、[libvirt](0299_Linux_Virtualization_libvirt.md)。
6.  **USB 重置/断开循环**：供电不足（总线供电设备）、线材差，或设备固件重启。

## 相关文章

  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [udev 规则](0438_Driver_Model_udev.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [电源管理](0448_Driver_Hardware_PowerManagement.md)
