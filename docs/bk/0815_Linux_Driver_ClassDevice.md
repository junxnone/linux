-----

| Title     | Linux Driver ClassDevice                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:02Z`                               |
| Updated @ | `2026-12-06T04:21:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/815) |

-----

# class 与 device

设备模型中，**bus/device/driver** 描述**物理连接与匹配**，**class（设备类）**
按**功能**对设备分类（`input`、`net`、`block`、`tty`、`leds`、`hwmon`），并在
`/sys/class/<class>/` 下提供统一视图、驱动 `/dev` 节点创建。`device_create`
创建设备节点背后就是它。设备模型总览见 [kobject 与
sysfs](0435_Driver_Model_kobject.md)。

## 层次关系

``` mermaid
flowchart TD
    A["/sys/devices 物理拓扑树 platform pci usb 总线下的设备"] --> B["struct device"]
    C["/sys/bus/总线名/devices 与 drivers 按总线匹配"] --> B
    D["/sys/class/类名/设备 按功能分类 的符号链接"] --> B
    B --> E["uevent 通知 udev 创建 /dev 节点"]
```

图中：同一个 `struct device`
有三个"视图"：**物理拓扑**（`/sys/devices`）、**总线视图**（`/sys/bus`）、**功能视图**（`/sys/class`，多为指向前者的符号链接）。

``` bash
ls -l /sys/class/ | head ; ls -l /sys/class/net/eth0       # → ../../devices/pci0000:00/.../net/eth0
ls /sys/bus/ ; ls /sys/devices | head
udevadm info -a -p /sys/class/leds/input3::capslock | head -20     # 沿父链显示属性，写 udev 规则用
```

## 创建 class 与设备

``` c
static struct class *my_class; static dev_t devno;

my_class = class_create("myclass");                       // 6.4+ 单参数；旧版 class_create(THIS_MODULE, "myclass")
if (IS_ERR(my_class)) return PTR_ERR(my_class);
my_class->dev_groups = my_dev_groups;                     // 给 class 下所有设备统一加 sysfs 属性组
struct device *dev = device_create(my_class, parent, devno, drvdata, "mydev%d", id);   // 触发 uevent → udev 建 /dev/mydev0
if (IS_ERR(dev)) ...
// 卸载
device_destroy(my_class, devno);
class_destroy(my_class);
```

| 字段/函数                                                 | 说明                                                                  |
| ----------------------------------------------------- | ------------------------------------------------------------------- |
| `class_create` / `class_destroy`                      | 创建/销毁类，出现 `/sys/class/myclass`                                      |
| `device_create(cls, parent, devt, drvdata, fmt, ...)` | 创建 `struct device`、sysfs 目录、**uevent**；`devt` 非零时 udev 生成 `/dev` 节点 |
| `device_create_with_groups`                           | 同时创建属性组                                                             |
| `dev_set_drvdata/dev_get_drvdata`                     | 设备私有指针                                                              |
| `class->devnode(dev, &mode)`                          | 自定义 `/dev` 节点名与权限（`mode`）                                           |
| `class->dev_release` / 设备 `release`                   | 引用计数归零回调（**释放结构体在这里**，不能在 remove 里直接 free 仍被引用的 device）             |

## sysfs 属性

``` c
static ssize_t speed_show(struct device *dev, struct device_attribute *attr, char *buf) {
    struct my_dev *d = dev_get_drvdata(dev);
    return sysfs_emit(buf, "%d\n", d->speed);              // 用 sysfs_emit，而不是 sprintf
}
static ssize_t speed_store(struct device *dev, struct device_attribute *attr, const char *buf, size_t n) {
    struct my_dev *d = dev_get_drvdata(dev); int v;
    if (kstrtoint(buf, 0, &v)) return -EINVAL;
    d->speed = v; return n;
}
static DEVICE_ATTR_RW(speed);                              // 生成 dev_attr_speed
static struct attribute *my_attrs[] = { &dev_attr_speed.attr, NULL };
ATTRIBUTE_GROUPS(my);                                      // 生成 my_groups
```

规则：**每个文件一个值**，文档放在 `Documentation/ABI/`，见 [内核 API
稳定性与兼容](0802_Driver_Dev_APIStability.md)。

## uevent 与 udev

`device_create`/`device_add` 通过 [netlink](0755_Linux_Kernel_Netlink.md)
发 `KOBJ_ADD` 事件，携带 `DEVNAME`、`MAJOR/MINOR`、`SUBSYSTEM`；`udevd` 按规则创建
`/dev` 节点、设权限、建符号链接，见 [udev 规则](0438_Driver_Model_udev.md)。

``` bash
sudo udevadm monitor --kernel --udev --property
sudo udevadm test /sys/class/myclass/mydev0 2>&1 | tail
```

## 与 `cdev` / `misc`

字符设备常见组合：`cdev_add`（注册设备号与 fops）+ `device_create`（创建 sysfs/uevent/节点），见
[cdev 与设备号](0430_Driver_Char_cdev.md)。`misc_register` 把二者封装好，见 [misc
设备](0812_Linux_Driver_Misc.md)。现代推荐直接 `cdev_device_add(&cdev,
&dev)`，把 `cdev` 与 `device` 生命周期绑定（避免 remove 时 UAF）：

``` c
device_initialize(&d->dev); d->dev.class = my_class; d->dev.devt = devno; d->dev.release = my_release;
dev_set_name(&d->dev, "mydev%d", id);
cdev_init(&d->cdev, &fops); d->cdev.owner = THIS_MODULE;
ret = cdev_device_add(&d->cdev, &d->dev);        // 失败 put_device；成功后用 cdev_device_del + put_device 销毁
```

## 常见问题

| 现象          | 原因                                           |
| ----------- | -------------------------------------------- |
| `/dev` 里没节点 | `devt` 为 0、udev 未运行、规则问题；容器里 `/dev` 是独立的     |
| 卸载后崩溃       | 用户仍打开设备；设备结构体在 remove 里被释放，改用引用计数与 `release` |
| 属性读写异常      | `show` 返回长度、`store` 必须返回消费字节数 `n`            |
| 权限不对        | `class->devnode` 或 udev 规则设置                 |

## Reference

  - [内核文档 device
    model](https://docs.kernel.org/driver-api/driver-model/overview.html)
