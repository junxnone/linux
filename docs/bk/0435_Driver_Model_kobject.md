-----

| Title     | Driver Model kobject                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:20Z`                               |
| Updated @ | `2026-11-30T03:16:20Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/435) |

-----

# kobject 与 sysfs

Linux 的**设备模型**用统一的数据结构描述所有设备、驱动、总线与类别，并通过 **sysfs**（挂载在
`/sys`）把这棵对象树**导出到用户空间**。基础单元是
**`kobject`**：它提供引用计数、层级关系（目录）和
uevent。理解它，才能理解 `/sys` 下的目录结构、驱动如何导出属性，以及 udev
如何得知设备出现，见 [udev 规则](0438_Driver_Model_udev.md)。

## 核心结构

``` mermaid
flowchart TD
    A["struct kobject 名字 引用计数 父指针 kset ktype"] --> B["sysfs 目录 /sys/..."]
    C["struct kset kobject 集合"] --> A
    D["struct kobj_type ktype release 回调 sysfs_ops 默认属性"] --> A
    E["struct device 内嵌 kobject"] --> A
    F["struct device_driver 内嵌 kobject"] --> A
    G["struct bus_type"] --> C
```

图中：

  - **kobject** 是最小对象：一个 kobject 对应 sysfs 中的**一个目录**；父子关系决定目录层级。
  - **ktype** 定义对象的"类型行为"：引用计数归零时的 `release` 回调，以及属性读写的 `sysfs_ops`。
  - **kset** 是同类 kobject 的集合（如 `/sys/bus/pci/devices`），也负责 uevent 过滤。
  - `struct device`、`struct device_driver`、`struct class` 等都**内嵌**
    kobject，所以注册设备/驱动时 sysfs 条目自动出现。

## sysfs 顶层目录

| 路径                                                   | 内容                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------------- |
| `/sys/devices`                                       | **按拓扑**的全部设备树（真实层级：PCI 总线 → 设备 → 子设备）                            |
| `/sys/bus/<总线>/devices` / `drivers`                  | 每个总线上的设备（符号链接）与驱动                                                |
| `/sys/class/<类>`                                     | 按**功能**分类（net、block、input、drm、tty…），指向 devices 中的实体              |
| `/sys/block`                                         | 块设备                                                              |
| `/sys/module/<模块>`                                   | 已加载模块的参数等，见 [模块参数](0426_Driver_Module_Param.md)                  |
| `/sys/kernel`、`/sys/fs`、`/sys/firmware`、`/sys/power` | 内核/文件系统/固件/电源接口，见 [procfs 与 sysfs](0358_Linux_Kernel_ProcSys.md) |

``` bash
ls /sys/class/net/                               # 网卡
readlink -f /sys/class/net/eth0                  # 指向 /sys/devices/pci0000:00/.../net/eth0
cat /sys/class/net/eth0/address /sys/class/net/eth0/mtu
ls /sys/bus/pci/devices/0000:00:02.0/            # PCI 设备属性：vendor device driver 链接 ...
```

## 属性（attribute）：每个值一个文件

sysfs 的约定：**一个属性文件只含一个值**（文本），脚本友好。驱动用 `DEVICE_ATTR_*` 宏声明属性：

``` c
static ssize_t rate_show(struct device *dev, struct device_attribute *attr, char *buf)
{
    struct my_dev *d = dev_get_drvdata(dev);
    return sysfs_emit(buf, "%u\n", d->rate);                  // sysfs_emit 代替 sprintf，防止溢出
}
static ssize_t rate_store(struct device *dev, struct device_attribute *attr, const char *buf, size_t n)
{
    struct my_dev *d = dev_get_drvdata(dev);
    unsigned int v;
    if (kstrtouint(buf, 0, &v)) return -EINVAL;               // 解析并校验用户输入
    d->rate = v;
    return n;                                                  // 返回消耗的字节数
}
static DEVICE_ATTR_RW(rate);                                  // 生成 dev_attr_rate，文件名 rate

static struct attribute *my_attrs[] = { &dev_attr_rate.attr, NULL };
ATTRIBUTE_GROUPS(my);                                          // 生成 my_groups，挂到 driver/class 的 dev_groups
```

| 宏                      | 权限   | 回调                         |
| ---------------------- | ---- | -------------------------- |
| `DEVICE_ATTR_RO(name)` | 0444 | `name_show`                |
| `DEVICE_ATTR_RW(name)` | 0644 | `name_show` + `name_store` |
| `DEVICE_ATTR_WO(name)` | 0200 | `name_store`               |

表中命名约定很重要：宏会按 `<name>_show/_store` 查找函数。属性读写能让用户 `cat/echo` 访问，见
[ioctl](0431_Driver_Char_ioctl.md) 的对比：简单配置优先 sysfs。

``` bash
cat /sys/class/mydev/mydev0/rate
echo 9600 | sudo tee /sys/class/mydev/mydev0/rate
```

## 创建与引用计数

``` c
struct kobject *kobj = kobject_create_and_add("mykobj", kernel_kobj);   // 在 /sys/kernel/mykobj
sysfs_create_group(kobj, &my_group);
...
sysfs_remove_group(kobj, &my_group);
kobject_put(kobj);                                                       // 引用计数减 1，为 0 时调用 ktype->release
```

  - `kobject_get/put` 管理生命周期：**只要有人持有引用，对象不会被释放**；sysfs 文件打开时也持有引用。
  - 对象内嵌 kobject 时，`release` 里用 `container_of` 释放外层结构；**不要**直接 `kfree`
    一个被引用的 kobject。
  - 绝大多数驱动不直接用 kobject，而是用 `device_create`/`class`，由设备模型代劳，见 [cdev
    与设备号](0430_Driver_Char_cdev.md)。

## uevent：通知用户空间

kobject 添加/删除/变化时，内核发出 **uevent**（经 netlink 与 `/sys/.../uevent`）：

``` bash
udevadm monitor --kernel --udev          # 实时看到 add / remove / change 事件
cat /sys/class/net/eth0/uevent           # INTERFACE=eth0 IFINDEX=2
```

udev 据此创建 `/dev` 节点、加载模块（`MODALIAS`）、执行规则，见 [udev
规则](0438_Driver_Model_udev.md)、[insmod rmmod
modprobe](0425_Driver_Module_Tools.md)。

## 常见问题

1.  **属性读写返回 `Input/output error`**：`show/store` 返回了负值或未实现该方向。
2.  **`store` 里忘记返回 `n`**：用户会反复重试写入。
3.  **一个文件放多个值**：违反 sysfs 约定；使用多个属性或 debugfs。
4.  **为什么 `/sys/class/xxx/yyy` 是符号链接**：类目录是**视图**，真实对象在 `/sys/devices`。
5.  **想知道设备绑定了哪个驱动**：`readlink /sys/bus/pci/devices/<BDF>/driver`，见 [总线
    设备 驱动](0436_Driver_Model_Bus.md)。
6.  **调试用接口放哪里**：`debugfs`（不稳定 ABI），而非 sysfs。

## 相关文章

  - [总线 设备 驱动](0436_Driver_Model_Bus.md)
  - [udev 规则](0438_Driver_Model_udev.md)
  - [procfs 与 sysfs](0358_Linux_Kernel_ProcSys.md)
  - [ioctl](0431_Driver_Char_ioctl.md)
