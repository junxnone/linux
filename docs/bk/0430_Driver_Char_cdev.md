-----

| Title     | Driver Char cdev                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:39Z`                               |
| Updated @ | `2026-11-30T03:10:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/430) |

-----

# cdev 与设备号

**cdev**（`struct
cdev`）是内核里**字符设备的描述对象**：它把一个**设备号**（`dev_t`，主设备号+次设备号）与驱动的
[file\_operations](0429_Driver_Char_FileOperations.md) 绑定。用户
`open("/dev/xxx")` 时，内核据设备节点的 `(major, minor)` 找到 cdev，再调用其
`file_operations`。本文介绍设备号的分配、cdev 的注册，以及让 `/dev` 节点自动出现的 class/device
机制。设备分类见 [字符设备 块设备 网络设备](0422_Driver_Types.md)。

## 设备号

``` c
#include <linux/kdev_t.h>
dev_t devno = MKDEV(240, 0);          // 主 240 次 0
int major = MAJOR(devno);             // 取主设备号
int minor = MINOR(devno);             // 取次设备号
```

`dev_t` 是 32 位整数：**高 12 位主设备号，低 20 位次设备号**（`MINORBITS=20`）。

| 概念   | 说明                                                        |
| ---- | --------------------------------------------------------- |
| 主设备号 | 对应**驱动**（`/proc/devices` 列出），同一个驱动管理的所有设备共享               |
| 次设备号 | 区分该驱动管理的**多个设备实例**                                        |
| 设备节点 | `/dev` 下的特殊文件，记录 `(类型, major, minor)`，用 `mknod` 或 udev 创建 |

### 分配设备号

``` c
dev_t devno;

// 方式一：动态分配（推荐，避免冲突）
int ret = alloc_chrdev_region(&devno, /*first minor*/0, /*count*/4, "mydev");
// devno = 动态分配到的主设备号 + 起始次设备号；连续 4 个次设备号 0..3

// 方式二：静态指定（需确保不冲突，参考 Documentation/admin-guide/devices.txt）
devno = MKDEV(240, 0);
ret = register_chrdev_region(devno, 4, "mydev");

// 释放
unregister_chrdev_region(devno, 4);
```

``` bash
cat /proc/devices
# Character devices:
#   1 mem
#   4 tty
# 240 mydev          ← 动态分配的主设备号（常在 234–254 或 511 下降区间）
```

**推荐动态分配**：静态主设备号可能与其他驱动冲突（`/proc/devices` 先查），且无法随系统变化；动态分配后用 udev
自动创建节点即可（不需要事先知道主设备号）。

## 旧接口：register\_chrdev

``` c
int major = register_chrdev(0, "mydev", &my_fops);     // 0 = 动态分配主设备号，占用该主设备号下全部 256 个次设备号
unregister_chrdev(major, "mydev");
```

最简单，但**独占整个主设备号**，次设备号处理需要自己在 `open` 里区分；**新代码推荐 cdev 接口**，更灵活，见下。

## 注册 cdev

``` c
#include <linux/cdev.h>

struct cdev my_cdev;
cdev_init(&my_cdev, &my_fops);         // 初始化并关联 file_operations（cdev 嵌在自己的结构体中使用）
my_cdev.owner = THIS_MODULE;
ret = cdev_add(&my_cdev, devno, 1);    // 把 cdev 与设备号区间加入内核；此后设备**立刻可被用户打开**
...
cdev_del(&my_cdev);                    // 卸载时移除
```

| 函数                           | 作用                                                         |
| ---------------------------- | ---------------------------------------------------------- |
| `cdev_init(cdev, fops)`      | 初始化**静态/嵌入式** cdev                                         |
| `cdev_alloc()`               | 动态分配一个 cdev（`cdev_add` 失败/`cdev_del` 后自动释放）                |
| `cdev_add(cdev, dev, count)` | 注册：内核的 `cdev_map`（`kobj_map`）里登记 `[dev, dev+count)` → cdev |
| `cdev_del(cdev)`             | 注销；已打开的 fd 仍可使用到关闭                                         |
| `cdev_device_add()`（较新）      | 同时添加 cdev 与 device，使 `/dev` 节点与 sysfs 同步创建                 |

**注意**：`cdev_add`
一旦返回成功，设备就**立即可用**，所以此前必须把驱动状态完全初始化好；注销顺序相反（先停硬件/阻止新打开，再
`cdev_del`）。

## open 时如何找到驱动

``` mermaid
flowchart TD
    A["用户 open /dev/mydev"] --> B["VFS：打开设备节点 inode 是字符设备 i_rdev = dev_t"]
    B --> C["chrdev_open：在 cdev_map 中按 dev_t 查找 cdev"]
    C --> D["找到 → inode->i_cdev = cdev 并 filp->f_op = cdev->ops"]
    D --> E["调用 f_op->open：驱动 my_open 通过 container_of 取得设备结构"]
```

图中：

  - 设备节点（磁盘上的特殊文件）记录了 `dev_t`；`open` 时 `chrdev_open()` 用它在
    **`cdev_map`** 中查到 cdev，之后 `filp->f_op` 指向驱动的 `file_operations`，见
    [VFS](0391_Linux_Kernel_VFS.md)。
  - 驱动的 `open` 常通过 `container_of(inode->i_cdev, struct my_dev, cdev)`
    找到自己的设备结构，并存入 `filp->private_data`，见
    [file\_operations](0429_Driver_Char_FileOperations.md)。

## 自动创建设备节点：class 与 device

过去需要手工 `mknod /dev/mydev c 240 0`。现在由**设备模型 + udev**自动完成：驱动创建一个
**class** 和 **device**，内核在 sysfs 中生成条目并向 udev 发送 uevent，udev 据此创建 `/dev`
节点：

``` c
struct class *cls = class_create("mydev_class");                       // 6.4+：class_create(name)；之前为 class_create(THIS_MODULE, name)
struct device *dev = device_create(cls, NULL, devno, NULL, "mydev%d", 0);   // 在 /sys/class/mydev_class/mydev0，并触发 uevent
...
device_destroy(cls, devno);
class_destroy(cls);
```

``` mermaid
flowchart LR
    A["device_create"] --> B["sysfs：/sys/class/类名/设备名/ 含 dev 文件 major:minor"]
    B --> C["内核发 uevent ADD 含 MAJOR MINOR DEVNAME"]
    C --> D["devtmpfs 自动在 /dev 创建节点"]
    C --> E["udev 规则：设置权限 属组 符号链接"]
```

图中：

  - 内核的 **devtmpfs** 会为带 `devnode` 的设备**直接创建 `/dev` 节点**；**udev**
    再按规则调整权限、所有者、创建别名，见 [udev
    规则](0438_Driver_Model_udev.md)、[kobject 与
    sysfs](0435_Driver_Model_kobject.md)。
  - 设备节点默认通常 `crw------- root root`；让普通用户可访问需要 udev 规则（`MODE="0660",
    GROUP="dialout"`）或 class 的 `devnode` 回调设置 mode。

<!-- end list -->

``` bash
ls /sys/class/mydev_class/mydev0/ ; cat /sys/class/mydev_class/mydev0/dev       # 240:0
ls -l /dev/mydev0
udevadm info -a -n /dev/mydev0 | head
udevadm monitor --udev --kernel          # 加载模块时观察 uevent
```

## 管理多个设备

``` c
#define NDEV 4
struct my_dev {
    struct cdev cdev;
    struct mutex lock;
    char *buf;
} devs[NDEV];

alloc_chrdev_region(&base, 0, NDEV, "mydev");
for (i = 0; i < NDEV; i++) {
    cdev_init(&devs[i].cdev, &my_fops);
    devs[i].cdev.owner = THIS_MODULE;
    cdev_add(&devs[i].cdev, MKDEV(MAJOR(base), MINOR(base) + i), 1);
    device_create(cls, NULL, MKDEV(MAJOR(base), MINOR(base) + i), NULL, "mydev%d", i);
}
```

`open` 里用 `container_of(inode->i_cdev, ...)` 区分是哪一个设备，每个设备有自己的状态与锁。

## 更简单的方式：misc 设备

只需要**一个**简单字符设备时，用 **misc 设备**（固定主设备号 10，次设备号动态/指定，自动创建节点）：

``` c
#include <linux/miscdevice.h>
static struct miscdevice my_misc = {
    .minor = MISC_DYNAMIC_MINOR,
    .name  = "mymisc",                  // /dev/mymisc
    .fops  = &my_fops,
    .mode  = 0666,                       // 节点权限
};
misc_register(&my_misc);                 // 一步完成：分配设备号、cdev、device、节点
misc_deregister(&my_misc);
```

`/dev/kvm`、`/dev/fuse`、`/dev/uinput`、`/dev/hwrng` 都是 misc 设备；`cat
/proc/misc` 列出。适合小驱动，免去 cdev/class 的样板。

## 平台设备中的 cdev

在真实驱动里，cdev 通常在 `probe()`（设备与驱动匹配成功后）里创建，在 `remove()` 里销毁，设备数据挂在 `struct
device`/`platform_device` 上，见 [platform
驱动](0437_Driver_Model_Platform.md)、[总线 设备
驱动](0436_Driver_Model_Bus.md)。使用 `devm_*`
托管资源（`devm_kzalloc`、`devm_request_irq`、`devm_device_add`）可自动清理，减少错误路径代码。

## 排错

| 现象                                                             | 原因                                                |
| -------------------------------------------------------------- | ------------------------------------------------- |
| `/dev/mydev` 没有出现                                              | 没有 `device_create`；udev 未运行（容器/最小系统）；devtmpfs 未挂载 |
| `open` 返回 `ENODEV`/`ENXIO`                                     | cdev 未添加/已删除；设备号不匹配                               |
| `insmod` 报 `Device or resource busy`（alloc\_chrdev\_region 失败） | 静态主设备号已被占用，改用动态分配                                 |
| 卸载后再次加载设备号变化                                                   | 动态分配的特性，用 udev 自动建节点即可；不要硬编码                      |
| `class_create` 编译错误                                            | 内核版本差异（6.4 签名变化），用 `#if LINUX_VERSION_CODE` 兼容    |
| 重复加载提示 `sysfs: cannot create duplicate filename`               | 上次未清理干净（`device_destroy`/`class_destroy` 遗漏）      |

``` bash
cat /proc/devices | grep mydev
ls -l /dev/mydev*; ls /sys/class/ | grep mydev
dmesg -T | grep -i mydev                 # 见 dmesg 文章
```

## 常见问题

1.  **主设备号用动态还是静态**：动态分配，除非有历史兼容要求。
2.  **一个驱动支持多个设备怎么办**：多个次设备号 + 每设备一个结构体（含 cdev）。
3.  **cdev 要不要自己释放内存**：嵌入式（`cdev_init`）随外层结构释放；`cdev_alloc` 的由
    `cdev_del` 释放。
4.  **`cdev_add` 之后还没准备好**：务必在 `cdev_add` **之前**完成初始化，它之后设备立刻可用。
5.  **普通用户无法打开**：udev 规则与组权限，见 [用户组与 id](0205_Linux_Group.md)。

## 相关文章

  - [file\_operations](0429_Driver_Char_FileOperations.md)
  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
  - [udev 规则](0438_Driver_Model_udev.md)
  - [字符设备 块设备 网络设备](0422_Driver_Types.md)
