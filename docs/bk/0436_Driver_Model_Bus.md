-----

| Title     | Driver Model Bus                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:25Z`                               |
| Updated @ | `2026-11-30T03:16:25Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/436) |

-----

# 总线 设备 驱动

Linux 驱动模型的核心是 **总线（bus）— 设备（device）— 驱动（driver）**
三者的**匹配机制**：设备由硬件枚举（PCI）或固件描述（设备树、ACPI）而来，驱动由模块注册，**总线负责把二者配对**，配对成功就调用驱动的
`probe()`。这样驱动不需要知道设备在哪，设备也不需要知道驱动是谁。对象树与 sysfs 见 [kobject 与
sysfs](0435_Driver_Model_kobject.md)，设备分类见 [字符设备 块设备
网络设备](0422_Driver_Types.md)。

## 匹配模型

``` mermaid
flowchart TD
    A["设备出现 PCI 枚举 设备树节点 ACPI 条目 USB 插入"] --> B["device_add 加入总线的设备链表"]
    C["驱动注册 driver_register 或 module_xxx_driver"] --> D["加入总线的驱动链表"]
    B --> E["总线 match 回调 比较 ID"]
    D --> E
    E -->|"匹配"| F["调用 bus 的 probe 再调用 driver->probe dev"]
    E -->|"不匹配"| G["等待 之后新驱动或设备出现再试"]
    F --> H["设备绑定驱动 sysfs 出现 driver 链接"]
```

图中：

  - **设备先出现还是驱动先注册都无所谓**：每次新增一方，总线都会对另一侧的全部对象尝试匹配，所以加载模块（驱动注册）后会立刻绑定已存在的设备，反之热插拔设备出现时也会自动找到已加载的驱动。
  - **匹配规则由总线定义**：PCI 比较 vendor/device ID，USB 比较接口类/ID，platform 比较名字或设备树
    `compatible`，见 [platform 驱动](0437_Driver_Model_Platform.md)。
  - 匹配成功才调用 `probe()`；`remove()` 在设备移除或驱动卸载时调用。

## 三个结构体

``` c
struct bus_type {            // 总线：定义如何匹配与探测
    const char *name;
    int (*match)(struct device *dev, struct device_driver *drv);
    int (*probe)(struct device *dev);
    void (*remove)(struct device *dev);
    int (*uevent)(const struct device *dev, struct kobj_uevent_env *env);
    /* ... */
};

struct device {              // 设备：硬件实例
    struct kobject kobj;
    struct device *parent;           // 在拓扑中的父设备
    struct bus_type *bus;
    struct device_driver *driver;    // 绑定后指向驱动
    void *driver_data;               // 驱动私有数据
    struct device_node *of_node;     // 设备树节点
    /* ... */
};

struct device_driver {       // 驱动
    const char *name;
    struct bus_type *bus;
    int (*probe)(struct device *dev);
    void (*remove)(struct device *dev);
    const struct of_device_id *of_match_table;   // 设备树匹配表
    /* ... */
};
```

| 结构              | 回答的问题       | 在 sysfs 中                                     |
| --------------- | ----------- | --------------------------------------------- |
| `bus_type`      | 这类设备如何匹配、探测 | `/sys/bus/<name>/`                            |
| `device`        | 有什么硬件、挂在哪   | `/sys/devices/...`、`/sys/bus/<name>/devices/` |
| `device_driver` | 谁来驱动哪类设备    | `/sys/bus/<name>/drivers/`                    |

表中每一行对应 sysfs 中一类目录，用 `ls /sys/bus/` 可以看到所有已注册的总线。

## 以 PCI 驱动为例

``` c
static const struct pci_device_id my_ids[] = {
    { PCI_DEVICE(0x8086, 0x1234) },            // vendor 0x8086 (Intel), device 0x1234
    { }
};
MODULE_DEVICE_TABLE(pci, my_ids);               // 导出别名，使 udev/modprobe 能按硬件 ID 自动加载模块

static int my_probe(struct pci_dev *pdev, const struct pci_device_id *id)
{
    int ret = pcim_enable_device(pdev);         // devm 托管版本：失败/卸载自动清理
    if (ret) return ret;
    /* 映射 BAR、申请中断、注册 cdev ... */
    return 0;
}
static void my_remove(struct pci_dev *pdev) { /* 停止硬件 */ }

static struct pci_driver my_driver = {
    .name = "mypci", .id_table = my_ids, .probe = my_probe, .remove = my_remove,
};
module_pci_driver(my_driver);                   // 展开成 module_init/exit 与 pci_register_driver
```

`MODULE_DEVICE_TABLE` 会生成 `modalias`，设备出现时内核发 uevent（带
`MODALIAS=pci:v00008086d00001234...`），udev 据此 `modprobe` 自动加载驱动，见
[insmod rmmod modprobe](0425_Driver_Module_Tools.md)、[udev
规则](0438_Driver_Model_udev.md)。PCI 细节见
[PCIe](0446_Driver_Hardware_PCIe.md)。

## 常见总线

| 总线        | 设备来源           | 匹配依据                                                                                    |
| --------- | -------------- | --------------------------------------------------------------------------------------- |
| PCI/PCIe  | 枚举配置空间         | vendor/device/class ID                                                                  |
| USB       | 主机控制器枚举        | VID/PID 或接口类，见 [USB 驱动](0447_Driver_Hardware_USB.md)                                    |
| platform  | 设备树/ACPI/板级代码  | `compatible`/ACPI ID/名字，见 [platform 驱动](0437_Driver_Model_Platform.md)                  |
| I2C / SPI | 设备树/ACPI 声明从设备 | `compatible`/名字，见 [I2C](0443_Driver_Hardware_I2C.md)、[SPI](0444_Driver_Hardware_SPI.md) |
| ACPI      | 固件表            | HID/CID，见 [ACPI](0440_Driver_Model_ACPI.md)                                             |
| virtio    | 虚拟机            | 设备类型，见 [KVM](0298_Linux_Virtualization_KVM.md)                                          |

## 观察与手动绑定

``` bash
ls /sys/bus/pci/devices | head
readlink /sys/bus/pci/devices/0000:00:02.0/driver          # 当前绑定的驱动（无则未绑定）
lspci -k                                                    # 见 lspci：每个设备及其内核驱动
ls /sys/bus/pci/drivers/                                    # 已注册的驱动

# 手动解绑/绑定（需要 root）
echo 0000:03:00.0 | sudo tee /sys/bus/pci/drivers/e1000e/unbind
echo 0000:03:00.0 | sudo tee /sys/bus/pci/drivers/vfio-pci/bind
echo vfio-pci | sudo tee /sys/bus/pci/devices/0000:03:00.0/driver_override    # 强制下次用哪个驱动
```

手动绑定常用于**设备直通**（把设备交给 `vfio-pci`，见
[KVM](0298_Linux_Virtualization_KVM.md)）和调试驱动。

## probe 的编写要点

  - **只做"让设备可用"**：申请资源（内存区、中断、时钟）、初始化硬件、注册上层接口（cdev、netdev、V4L2…）。
  - **失败返回负 errno**；`-EPROBE_DEFER`
    表示依赖的资源（时钟、regulator、GPIO）还没就绪，内核稍后重试。
  - **尽量用 `devm_*`
    托管资源**（`devm_kzalloc`、`devm_ioremap_resource`、`devm_request_irq`、`devm_clk_get`）：probe
    失败或 remove 时自动释放，大幅减少错误路径代码。
  - `remove` 里顺序与 `probe` **相反**，且要先阻止新请求再释放资源。

## 常见问题

1.  **驱动加载了但设备没有绑定**：ID 表没覆盖；`modinfo -F alias 模块`，对照 `cat
    /sys/bus/pci/devices/*/modalias`。
2.  **两个驱动抢同一设备**：先匹配到的绑定；用 `driver_override`
    或黑名单（`/etc/modprobe.d/`）控制。
3.  **`probe` 被反复延迟**：看 `/sys/kernel/debug/devices_deferred`，找出缺失的依赖。
4.  **热插拔设备不自动加载驱动**：缺少 `MODULE_DEVICE_TABLE` 或 udev 未运行。
5.  **`driver` 链接不存在**：设备没有驱动绑定，`dmesg` 看是否 `probe` 失败，见
    [dmesg](0277_Tools_OS_dmesg.md)。

## 相关文章

  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
  - [platform 驱动](0437_Driver_Model_Platform.md)
  - [udev 规则](0438_Driver_Model_udev.md)
  - [PCIe](0446_Driver_Hardware_PCIe.md)
