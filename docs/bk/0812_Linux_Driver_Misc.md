-----

| Title     | Linux Driver Misc                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:20:41Z`                               |
| Updated @ | `2026-12-06T04:20:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/812) |

-----

# misc 设备

**misc 设备（杂项设备）** 是**最简单的字符设备注册方式**：主设备号固定为
**10**，驱动只需提供次设备号（或让内核动态分配），**自动创建
`/dev/xxx` 节点**与 sysfs 类，无需手动管理 `cdev`、设备号、class。适合**单一用途的小设备**。

## 对比传统字符设备注册

| 步骤           | 传统 `cdev`                        | **misc**                                  |
| ------------ | -------------------------------- | ----------------------------------------- |
| 设备号          | `alloc_chrdev_region`            | 主设备号固定 10，次设备号动态 `MISC_DYNAMIC_MINOR` 或固定 |
| 注册 `cdev`    | `cdev_init` + `cdev_add`         | 无需                                        |
| 创建 class 与节点 | `class_create` + `device_create` | **自动**                                    |
| 代码量          | 约 30–50 行样板                      | 约 10 行                                    |
| 灵活性          | 可多设备、自定义主设备号                     | 只适合简单场景                                   |

见 [cdev 与设备号](0430_Driver_Char_cdev.md)。

## 示例

``` c
#include <linux/module.h>
#include <linux/miscdevice.h>
#include <linux/fs.h>
#include <linux/uaccess.h>

static ssize_t my_read(struct file *f, char __user *buf, size_t n, loff_t *off) {
    const char msg[] = "hello from misc\n";
    return simple_read_from_buffer(buf, n, off, msg, sizeof msg - 1);    // 处理偏移与边界的助手
}
static const struct file_operations my_fops = { .owner = THIS_MODULE, .read = my_read, .llseek = default_llseek };

static struct miscdevice my_misc = {
    .minor = MISC_DYNAMIC_MINOR,            // 动态次设备号
    .name  = "mymisc",                      // 生成 /dev/mymisc
    .fops  = &my_fops,
    .mode  = 0666,                          // 默认权限（也可用 udev 规则设置）
};
static int __init my_init(void) { return misc_register(&my_misc); }
static void __exit my_exit(void) { misc_deregister(&my_misc); }
module_init(my_init); module_exit(my_exit); MODULE_LICENSE("GPL");
```

``` bash
make && sudo insmod mymisc.ko
ls -l /dev/mymisc ; cat /dev/mymisc
cat /proc/misc                                   # 已注册 misc 设备：次设备号 名称
ls /sys/class/misc/mymisc/ ; cat /sys/class/misc/mymisc/dev
sudo rmmod mymisc
```

## 主要字段

| 字段         | 说明                                                                |
| ---------- | ----------------------------------------------------------------- |
| `minor`    | 次设备号：`MISC_DYNAMIC_MINOR` 或固定值（如 `WATCHDOG_MINOR`、`TUN_MINOR` 常量） |
| `name`     | 节点名 `/dev/<name>`                                                 |
| `fops`     | `file_operations`：read/write/ioctl/mmap/poll                      |
| `nodename` | 自定义 `/dev` 子路径（如 `net/tun`）                                       |
| `mode`     | 默认节点权限                                                            |
| `parent`   | 父设备（挂在设备模型下，便于 sysfs 与电源管理）                                       |
| `groups`   | 附加 sysfs 属性组                                                      |

## 与设备模型结合（推荐写法）

``` c
static int my_probe(struct platform_device *pdev) {
    struct my_dev *d = devm_kzalloc(&pdev->dev, sizeof(*d), GFP_KERNEL);
    d->misc.minor = MISC_DYNAMIC_MINOR;
    d->misc.name = devm_kasprintf(&pdev->dev, GFP_KERNEL, "my%d", pdev->id);
    d->misc.fops = &my_fops;
    d->misc.parent = &pdev->dev;                  // 关联设备
    platform_set_drvdata(pdev, d);
    return misc_register(&d->misc);
}
// remove：misc_deregister(&d->misc)；在 fops 里用 container_of(file->private_data, ...) 取私有数据
```

misc 在 `open` 时把 `file->private_data` 设为 `struct miscdevice *`，可用
`container_of` 取回外层结构，见
[内核链表与哈希表](0804_Linux_Driver_ListHash.md)。platform 驱动见
[platform 驱动](0437_Driver_Model_Platform.md)。

## 使用场景

| 设备                                                                        | 说明                                                     |
| ------------------------------------------------------------------------- | ------------------------------------------------------ |
| `/dev/watchdog`                                                           | 看门狗，见 [watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md) |
| `/dev/kvm`、`/dev/vhost-net`、`/dev/net/tun`、`/dev/fuse`、`/dev/userfaultfd` | 内核功能入口                                                 |
| `/dev/hwrng`、`/dev/mei`、`/dev/uinput`、`/dev/ptmx`                         | 各种小设备                                                  |
| 自定义调试/控制接口                                                                | 最快的"用户态与内核通信"入口                                        |

## 限制

  - 次设备号空间有限（主设备号 10 下共 256 个），且\*\*没有多设备（多个实例共享主设备号区间）\*\*的能力：需要大量设备时用
    `cdev` + 动态主设备号。
  - 不适合有复杂子系统（输入、块、网络、V4L2）的设备：用对应子系统框架。
  - 权限默认 `root:root 0600`：用 `.mode` 或 udev 规则设置，见 [udev
    规则](0438_Driver_Model_udev.md)。

## 选择

``` mermaid
flowchart TD
    A["要暴露用户态接口"] --> B{"只是一个简单字符设备"}
    B -->|是| C["misc_register"]
    B -->|否 多实例 或 专用设备号| D["cdev + class"]
    A --> E{"属于已有子系统 输入 LED GPIO hwmon"}
    E -->|是| F["使用该子系统框架 自动获得标准接口"]
    A --> G{"仅需导出少量参数"}
    G -->|是| H["sysfs / debugfs 属性 无需设备节点"]
```

图中：优先**标准子系统**；其次 misc；确实需要多个实例/自己控制设备号才用 `cdev`；仅参数配置用 sysfs/debugfs，见
[kobject 与 sysfs](0435_Driver_Model_kobject.md)。

## Reference

  - [内核文档 misc
    devices](https://docs.kernel.org/driver-api/misc_devices.html)
  - `drivers/char/misc.c`
