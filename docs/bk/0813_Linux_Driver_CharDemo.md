-----

| Title     | Linux Driver CharDemo                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:20:48Z`                               |
| Updated @ | `2026-12-06T04:20:48Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/813) |

-----

# 完整字符设备实战

综合 [file\_operations](0429_Driver_Char_FileOperations.md)、[cdev
与设备号](0430_Driver_Char_cdev.md)、[ioctl](0431_Driver_Char_ioctl.md)、[copy\_to\_user
与 copy\_from\_user](0432_Driver_Char_CopyUser.md)、[poll 与
select](0433_Driver_Char_poll.md)，实现一个**环形缓冲字符设备
`/dev/ringbuf`**：支持阻塞/非阻塞读写、`poll`、`ioctl`（清空/查询大小）、并发安全。

## 设计

``` mermaid
flowchart LR
    A["用户 write"] --> B["环形缓冲 4096 字节 mutex 保护"]
    B --> C["用户 read"]
    B -->|写入后 wake_up| D["读等待队列"]
    B -->|读取后 wake_up| E["写等待队列"]
    F["poll epoll"] --> B
    G["ioctl RB_CLEAR RB_GET_LEN"] --> B
```

图中：一个互斥量保护环形缓冲；读写双方各有等待队列；`poll` 报告可读/可写；`ioctl` 提供管理操作。

## 代码

``` c
// ringbuf.c
#include <linux/module.h>
#include <linux/fs.h>
#include <linux/cdev.h>
#include <linux/device.h>
#include <linux/uaccess.h>
#include <linux/mutex.h>
#include <linux/wait.h>
#include <linux/poll.h>
#include <linux/slab.h>

#define DEV_NAME "ringbuf"
#define BUF_SZ   4096
#define RB_IOC_MAGIC 'r'
#define RB_CLEAR   _IO(RB_IOC_MAGIC, 0)
#define RB_GET_LEN _IOR(RB_IOC_MAGIC, 1, int)

struct rb_dev {
    struct cdev cdev;
    char *buf; size_t head, tail, len;           // head 写位置，tail 读位置，len 当前数据量
    struct mutex lock;
    wait_queue_head_t rq, wq;
};
static dev_t devno; static struct class *cls; static struct rb_dev *rb;

static int rb_open(struct inode *i, struct file *f) { f->private_data = container_of(i->i_cdev, struct rb_dev, cdev); return 0; }

static ssize_t rb_read(struct file *f, char __user *ubuf, size_t n, loff_t *off) {
    struct rb_dev *d = f->private_data; size_t done = 0;
    if (mutex_lock_interruptible(&d->lock)) return -ERESTARTSYS;
    while (d->len == 0) {
        mutex_unlock(&d->lock);
        if (f->f_flags & O_NONBLOCK) return -EAGAIN;
        if (wait_event_interruptible(d->rq, d->len > 0)) return -ERESTARTSYS;
        if (mutex_lock_interruptible(&d->lock)) return -ERESTARTSYS;
    }
    n = min(n, d->len);
    while (done < n) {                                         // 可能分两段（环绕）
        size_t chunk = min(n - done, (size_t)BUF_SZ - d->tail);
        if (copy_to_user(ubuf + done, d->buf + d->tail, chunk)) { mutex_unlock(&d->lock); return -EFAULT; }
        d->tail = (d->tail + chunk) % BUF_SZ; done += chunk;
    }
    d->len -= done;
    mutex_unlock(&d->lock);
    wake_up_interruptible(&d->wq);                              // 腾出空间，唤醒写者
    return done;
}

static ssize_t rb_write(struct file *f, const char __user *ubuf, size_t n, loff_t *off) {
    struct rb_dev *d = f->private_data; size_t done = 0;
    if (mutex_lock_interruptible(&d->lock)) return -ERESTARTSYS;
    while (d->len == BUF_SZ) {
        mutex_unlock(&d->lock);
        if (f->f_flags & O_NONBLOCK) return -EAGAIN;
        if (wait_event_interruptible(d->wq, d->len < BUF_SZ)) return -ERESTARTSYS;
        if (mutex_lock_interruptible(&d->lock)) return -ERESTARTSYS;
    }
    n = min(n, (size_t)BUF_SZ - d->len);
    while (done < n) {
        size_t chunk = min(n - done, (size_t)BUF_SZ - d->head);
        if (copy_from_user(d->buf + d->head, ubuf + done, chunk)) { mutex_unlock(&d->lock); return -EFAULT; }
        d->head = (d->head + chunk) % BUF_SZ; done += chunk;
    }
    d->len += done;
    mutex_unlock(&d->lock);
    wake_up_interruptible(&d->rq);
    return done;
}

static __poll_t rb_poll(struct file *f, poll_table *wait) {
    struct rb_dev *d = f->private_data; __poll_t m = 0;
    poll_wait(f, &d->rq, wait); poll_wait(f, &d->wq, wait);
    mutex_lock(&d->lock);
    if (d->len > 0) m |= EPOLLIN | EPOLLRDNORM;
    if (d->len < BUF_SZ) m |= EPOLLOUT | EPOLLWRNORM;
    mutex_unlock(&d->lock);
    return m;
}

static long rb_ioctl(struct file *f, unsigned int cmd, unsigned long arg) {
    struct rb_dev *d = f->private_data; int len;
    switch (cmd) {
    case RB_CLEAR:   mutex_lock(&d->lock); d->head = d->tail = d->len = 0; mutex_unlock(&d->lock); wake_up_interruptible(&d->wq); return 0;
    case RB_GET_LEN: mutex_lock(&d->lock); len = d->len; mutex_unlock(&d->lock); return put_user(len, (int __user *)arg);
    default: return -ENOTTY;                                    // 未知命令必须返回 ENOTTY
    }
}

static const struct file_operations fops = { .owner = THIS_MODULE, .open = rb_open, .read = rb_read, .write = rb_write,
    .poll = rb_poll, .unlocked_ioctl = rb_ioctl, .llseek = no_llseek };

static int __init rb_init(void) {
    int ret;
    rb = kzalloc(sizeof(*rb), GFP_KERNEL); if (!rb) return -ENOMEM;
    rb->buf = kmalloc(BUF_SZ, GFP_KERNEL); if (!rb->buf) { ret = -ENOMEM; goto e1; }
    mutex_init(&rb->lock); init_waitqueue_head(&rb->rq); init_waitqueue_head(&rb->wq);
    ret = alloc_chrdev_region(&devno, 0, 1, DEV_NAME); if (ret) goto e2;
    cdev_init(&rb->cdev, &fops); rb->cdev.owner = THIS_MODULE;
    ret = cdev_add(&rb->cdev, devno, 1); if (ret) goto e3;
    cls = class_create(DEV_NAME); if (IS_ERR(cls)) { ret = PTR_ERR(cls); goto e4; }     // 6.4+ 单参数
    if (IS_ERR(device_create(cls, NULL, devno, NULL, DEV_NAME))) { ret = -ENODEV; goto e5; }
    return 0;
e5: class_destroy(cls);
e4: cdev_del(&rb->cdev);
e3: unregister_chrdev_region(devno, 1);
e2: kfree(rb->buf);
e1: kfree(rb); return ret;
}
static void __exit rb_exit(void) {
    device_destroy(cls, devno); class_destroy(cls); cdev_del(&rb->cdev);
    unregister_chrdev_region(devno, 1); kfree(rb->buf); kfree(rb);
}
module_init(rb_init); module_exit(rb_exit); MODULE_LICENSE("GPL");
```

## 构建与测试

``` bash
make && sudo insmod ringbuf.ko && ls -l /dev/ringbuf
echo hello > /dev/ringbuf ; cat /dev/ringbuf               # 读出 hello，随后阻塞等待
# 并发：生产者/消费者
(for i in $(seq 100); do echo "msg $i" > /dev/ringbuf; done) & cat /dev/ringbuf
# 非阻塞 + poll
python3 - <<'EOF'
import os, select, fcntl, struct
fd = os.open('/dev/ringbuf', os.O_RDWR | os.O_NONBLOCK)
p = select.poll(); p.register(fd, select.POLLIN); print(p.poll(500))   # 空：[]
os.write(fd, b'abc'); print(p.poll(500))                                # [(fd, POLLIN)]
print(fcntl.ioctl(fd, 0x80047201, b'\0\0\0\0'))                         # RB_GET_LEN = _IOR('r',1,int)
EOF
sudo chmod 666 /dev/ringbuf ; sudo rmmod ringbuf
```

## 检查清单

| 项目           | 做法                                                                                                 |
| ------------ | -------------------------------------------------------------------------------------------------- |
| 并发安全         | mutex 保护共享状态；`copy_*_user` 可能睡眠，所以**不能用自旋锁**，见 [mutex 与 rwsem 实现](0767_Linux_Kernel_MutexRwsem.md) |
| 阻塞/非阻塞       | `O_NONBLOCK` 返回 `-EAGAIN`，见 [阻塞与非阻塞 IO](0810_Linux_Driver_BlockingIO.md)                           |
| 信号           | 所有睡眠/加锁用 `_interruptible`，返回 `-ERESTARTSYS`                                                        |
| `ioctl` 未知命令 | 返回 `-ENOTTY`                                                                                       |
| 用户指针         | 只用 `copy_*_user`/`put_user`，见 [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md)    |
| 错误路径         | `goto` 逆序释放，加载失败不泄漏，见 [模块加载流程](0809_Linux_Driver_ModuleLoad.md)                                    |
| 卸载           | 先销毁设备节点再释放资源；确保无进程在使用                                                                              |
| 调试           | `dmesg`、`pr_debug`+dynamic debug、KASAN/lockdep，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)     |

## 进阶练习

  - 改用 **misc** 设备注册，见 [misc 设备](0812_Linux_Driver_Misc.md)。
  - 加入 `fasync`，见 [异步通知 fasync](0811_Linux_Driver_Fasync.md)。
  - 用 `kfifo` 替代手写环形缓冲，见 [内核链表与哈希表](0804_Linux_Driver_ListHash.md)。
  - 增加 **sysfs 属性** 显示统计，见 [kobject 与
    sysfs](0435_Driver_Model_kobject.md)。
  - 改写为 platform 驱动 + 设备树，见 [platform
    驱动](0437_Driver_Model_Platform.md)。
  - 用 `mmap` 暴露缓冲，见 [mmap 驱动](0434_Driver_Char_mmap.md)。

## Reference

  - 《Linux Device Drivers》第 3、6 章
  - [内核文档 chrdev](https://docs.kernel.org/driver-api/basics.html)
