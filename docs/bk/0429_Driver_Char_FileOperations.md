-----

| Title     | Driver Char FileOperations                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:34Z`                               |
| Updated @ | `2026-11-30T03:10:34Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/429) |

-----

# file\_operations

字符设备驱动与用户空间交互的核心是 **`struct
file_operations`**：一张**函数指针表**，每个成员对应一个文件系统调用（`open`、`read`、`write`、`ioctl`、`mmap`、`poll`……）。用户程序
`open("/dev/mydev")` 后调用 `read`/`write`，内核经
[VFS](0391_Linux_Kernel_VFS.md) 找到该设备的 `file_operations`
并调用相应成员。驱动开发者的工作，就是**实现这些回调**。设备分类见
[字符设备 块设备 网络设备](0422_Driver_Types.md)。

## 调用路径

``` mermaid
flowchart TD
    A["用户 read fd buf n"] --> B["系统调用 ksys_read → vfs_read"]
    B --> C["struct file *filp：f_op 指向 file_operations"]
    C --> D["filp->f_op->read 或 read_iter → 驱动的 my_read"]
    D --> E["驱动：访问硬件或内部缓冲 copy_to_user 把数据交给用户"]
```

图中：

  - 打开设备文件时，内核根据设备号找到驱动注册的 `cdev`（见 [cdev
    与设备号](0430_Driver_Char_cdev.md)），把 `cdev->ops`（即
    `file_operations`）赋给新建的 `struct file` 的 `f_op`。
  - 之后所有对该 fd 的文件操作都**多态分发**到驱动函数，见
    [VFS](0391_Linux_Kernel_VFS.md)、[系统调用路径](0364_Linux_Kernel_Syscall.md)。
  - 用户空间与内核之间的数据传递必须用 `copy_to_user`/`copy_from_user`，见 [copy\_to\_user
    与 copy\_from\_user](0432_Driver_Char_CopyUser.md)。

## 结构体与常用成员

``` c
#include <linux/fs.h>

static const struct file_operations my_fops = {
    .owner          = THIS_MODULE,       // 必填：增加模块引用计数，防止设备打开时模块被卸载
    .open           = my_open,
    .release        = my_release,        // 最后一个引用关闭时调用（对应 close）
    .read           = my_read,
    .write          = my_write,
    .llseek         = my_llseek,         // 或 default_llseek / no_llseek
    .unlocked_ioctl = my_ioctl,          // 见 ioctl 文章
    .compat_ioctl   = compat_ptr_ioctl,  // 32 位程序跑在 64 位内核
    .mmap           = my_mmap,           // 见 mmap 驱动
    .poll           = my_poll,           // 见 poll 与 select
    .fasync         = my_fasync,         // 异步通知 SIGIO
};
```

| 成员                                                                | 对应用户调用              | 说明                                                  |
| ----------------------------------------------------------------- | ------------------- | --------------------------------------------------- |
| `open(inode, file)`                                               | `open`              | 初始化、检查权限、分配每次打开的私有数据                                |
| `release(inode, file)`                                            | `close`（最后一个引用）     | 释放资源                                                |
| `read(file, buf, count, ppos)`                                    | `read`              | 把数据拷给用户，返回字节数                                       |
| `write(file, buf, count, ppos)`                                   | `write`             | 从用户取数据，返回字节数                                        |
| `read_iter` / `write_iter`                                        | `read/readv/pread`  | 现代接口，基于 `iov_iter`，支持向量 I/O 与异步，**新代码推荐**           |
| `llseek(file, off, whence)`                                       | `lseek`             | 改变偏移；不支持随机访问的设备用 `no_llseek`                        |
| `unlocked_ioctl(file, cmd, arg)`                                  | `ioctl`             | 设备特定控制，见 [ioctl](0431_Driver_Char_ioctl.md)         |
| `mmap(file, vma)`                                                 | `mmap`              | 把设备/内核内存映射给用户，见 [mmap 驱动](0434_Driver_Char_mmap.md) |
| `poll(file, wait)`                                                | `poll/select/epoll` | 报告就绪状态，见 [poll 与 select](0433_Driver_Char_poll.md)  |
| `fsync`、`flush`、`fasync`、`splice_*`、`fallocate`、`unlocked_ioctl`… | 同名                  | 按需实现                                                |

**不实现某个成员**（`NULL`）时，对应的系统调用返回错误（如 `read` 为 NULL 则 `EINVAL`；`ioctl` 为
NULL 则 `ENOTTY`）。

## 一个完整的字符设备示例

``` c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/uaccess.h>
#include <linux/slab.h>
#include <linux/mutex.h>

#define BUF_SIZE 1024
static dev_t devno;
static struct cdev my_cdev;
static struct class *my_class;
static char kbuf[BUF_SIZE];
static size_t kbuf_len;
static DEFINE_MUTEX(buf_lock);

static int my_open(struct inode *inode, struct file *filp)
{
    pr_info("mydev: open by %s[%d]\n", current->comm, current->pid);
    return 0;
}
static int my_release(struct inode *inode, struct file *filp) { return 0; }

static ssize_t my_read(struct file *filp, char __user *buf, size_t count, loff_t *ppos)
{
    ssize_t ret;
    mutex_lock(&buf_lock);
    if (*ppos >= kbuf_len) { ret = 0; goto out; }               // EOF：返回 0
    if (count > kbuf_len - *ppos) count = kbuf_len - *ppos;     // 不超过剩余数据
    if (copy_to_user(buf, kbuf + *ppos, count)) { ret = -EFAULT; goto out; }
    *ppos += count;                                              // 更新文件偏移（让 read 能继续）
    ret = count;
out:
    mutex_unlock(&buf_lock);
    return ret;
}

static ssize_t my_write(struct file *filp, const char __user *buf, size_t count, loff_t *ppos)
{
    ssize_t ret;
    if (count > BUF_SIZE) count = BUF_SIZE;
    mutex_lock(&buf_lock);
    if (copy_from_user(kbuf, buf, count)) { ret = -EFAULT; goto out; }
    kbuf_len = count;
    ret = count;
out:
    mutex_unlock(&buf_lock);
    return ret;
}

static const struct file_operations my_fops = {
    .owner = THIS_MODULE, .open = my_open, .release = my_release,
    .read = my_read, .write = my_write, .llseek = default_llseek,
};

static int __init my_init(void)
{
    int ret = alloc_chrdev_region(&devno, 0, 1, "mydev");       // 动态分配设备号
    if (ret) return ret;
    cdev_init(&my_cdev, &my_fops);
    ret = cdev_add(&my_cdev, devno, 1);
    if (ret) goto err_region;
    my_class = class_create("mydev");                            // 6.4 起签名变为 class_create(name)；旧版 class_create(THIS_MODULE, name)
    if (IS_ERR(my_class)) { ret = PTR_ERR(my_class); goto err_cdev; }
    device_create(my_class, NULL, devno, NULL, "mydev");        // udev 据此创建 /dev/mydev
    return 0;
err_cdev:   cdev_del(&my_cdev);
err_region: unregister_chrdev_region(devno, 1);
    return ret;
}
static void __exit my_exit(void)
{
    device_destroy(my_class, devno);
    class_destroy(my_class);
    cdev_del(&my_cdev);
    unregister_chrdev_region(devno, 1);
}
module_init(my_init); module_exit(my_exit);
MODULE_LICENSE("GPL");
```

测试：

``` bash
make && sudo insmod mydev.ko
ls -l /dev/mydev                          # crw------- ... 240, 0（由 udev 创建，权限见 udev 规则）
echo "hello" | sudo tee /dev/mydev        # 写入
sudo cat /dev/mydev                       # 读出 hello
sudo rmmod mydev
```

## read/write 的约定

1.  **返回值**：成功返回**实际传输的字节数**；EOF 返回 `0`；出错返回**负的
    errno**（`-EFAULT`、`-EINVAL`、`-EAGAIN`、`-EINTR`…）。
2.  **允许部分传输**：返回值小于 `count` 是合法的，调用者会再次调用；不要为凑满 `count`
    而长时间阻塞（除非是字节流语义）。
3.  **文件偏移 `*ppos`**：随机访问设备（如存储）需维护；流式设备（串口）可忽略。读写后要更新 `*ppos`，否则 `cat`
    会无限循环读到同样的数据。
4.  **阻塞与非阻塞**：无数据时，阻塞模式应睡眠等待（`wait_event_interruptible`），`O_NONBLOCK`（`filp->f_flags
    & O_NONBLOCK`）则返回 `-EAGAIN`；睡眠要**可被信号打断**并返回 `-ERESTARTSYS`，见
    [信号机制](0370_Linux_Kernel_Signal.md)。
5.  **并发**：多个进程可同时打开/读写同一个设备，共享数据需加锁，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。
6.  **用户指针不可信**：只能通过 `copy_*_user` 访问，见 [copy\_to\_user 与
    copy\_from\_user](0432_Driver_Char_CopyUser.md)。

## 每次打开的私有数据：private\_data

多个设备实例或每次打开需要独立状态时，在 `open` 里保存：

``` c
struct my_dev { struct cdev cdev; struct mutex lock; /* ...硬件状态... */ };

static int my_open(struct inode *inode, struct file *filp)
{
    struct my_dev *dev = container_of(inode->i_cdev, struct my_dev, cdev);   // 从 cdev 找到外层设备结构
    filp->private_data = dev;                                                  // 之后 read/write 用 filp->private_data
    return 0;
}
```

`container_of(ptr, type, member)`：由成员指针反推所在结构体，内核代码里无处不在。

## 现代接口：read\_iter / write\_iter

``` c
static ssize_t my_read_iter(struct kiocb *iocb, struct iov_iter *to)
{
    size_t n = min(iov_iter_count(to), kbuf_len - (size_t)iocb->ki_pos);
    if (copy_to_iter(kbuf + iocb->ki_pos, n, to) != n) return -EFAULT;
    iocb->ki_pos += n;
    return n;
}
```

`iov_iter` 统一了普通缓冲、分散/聚集向量（`readv`）、内核缓冲、页列表等，也是
[io\_uring](0402_Linux_Kernel_Network_iouring.md) 异步 I/O 的基础；新驱动推荐使用，并配合
`fops.read_iter`。

## 调试

``` bash
cat /proc/devices | grep mydev            # 注册的主设备号
dmesg -T | tail                           # 见 dmesg 文章
strace -e trace=openat,read,write cat /dev/mydev      # 看用户调用，见 strace 文章
sudo bpftrace -e 'kprobe:vfs_read /comm=="cat"/ { printf("read\n"); }'        # 见 eBPF 与 bpftrace
ls /sys/class/mydev/mydev/                # class 创建的 sysfs 目录，见 kobject 与 sysfs
```

## 常见问题

1.  **`cat /dev/mydev` 无限输出**：`read` 没更新 `*ppos` 或没在末尾返回 0。
2.  **`open` 失败 `Permission denied`**：设备节点权限（udev 规则/组），见 [udev
    规则](0438_Driver_Model_udev.md)、[权限](0184_Linux_Permission.md)。
3.  **`No such device or address`（ENXIO）**：设备号没有对应的 cdev。
4.  **卸载模块时报"in use"**：有进程仍打开设备，`.owner = THIS_MODULE` 保证引用计数；`lsof
    /dev/mydev`，见 [lsof](0252_Tools_Process_lsof.md)。
5.  **多线程读写数据错乱**：缺少锁。
6.  **`ioctl` 返回 `Inappropriate ioctl for device`（ENOTTY）**：未实现
    `unlocked_ioctl` 或命令号不识别。

## 相关文章

  - [cdev 与设备号](0430_Driver_Char_cdev.md)
  - [ioctl](0431_Driver_Char_ioctl.md)
  - [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md)
  - [VFS](0391_Linux_Kernel_VFS.md)
