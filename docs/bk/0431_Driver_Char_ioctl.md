-----

| Title     | Driver Char ioctl                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:44Z`                               |
| Updated @ | `2026-11-30T03:10:44Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/431) |

-----

# ioctl

`read`/`write`
只适合传输**数据流**。设备还有大量**控制类操作**：设置波特率、查询状态、配置分辨率、启动/停止、传递结构化参数……这类"设备特定的命令"通过
**`ioctl`（I/O control）**系统调用完成：`ioctl(fd, cmd,
arg)`。它是字符设备/V4L2/DRM/网卡配置等接口的主力，但也是**最容易设计失误**的接口。对应的回调是
[file\_operations](0429_Driver_Char_FileOperations.md) 的
`unlocked_ioctl`。

## 基本用法

用户态：

``` c
#include <sys/ioctl.h>
int fd = open("/dev/mydev", O_RDWR);
struct my_config cfg = { .rate = 115200, .mode = 1 };
if (ioctl(fd, MYDEV_SET_CONFIG, &cfg) < 0) perror("ioctl");     // cmd 命令号，arg 通常是指针
ioctl(fd, MYDEV_GET_STATUS, &status);
ioctl(fd, MYDEV_RESET);                                          // 无数据
```

驱动里：

``` c
static long my_ioctl(struct file *filp, unsigned int cmd, unsigned long arg)
{
    struct my_dev *dev = filp->private_data;
    void __user *argp = (void __user *)arg;
    struct my_config cfg;

    switch (cmd) {
    case MYDEV_SET_CONFIG:
        if (copy_from_user(&cfg, argp, sizeof cfg)) return -EFAULT;      // 取用户数据
        if (cfg.rate > 4000000) return -EINVAL;                            // 校验参数
        return apply_config(dev, &cfg);
    case MYDEV_GET_STATUS:
        { struct my_status st = read_status(dev);
          if (copy_to_user(argp, &st, sizeof st)) return -EFAULT;          // 返回数据
          return 0; }
    case MYDEV_RESET:
        return reset_hw(dev);
    default:
        return -ENOTTY;                                                     // 不认识的命令：规范返回 ENOTTY
    }
}
```

要点：

  - 参数 `arg` 是 `unsigned long`，**通常是用户空间指针**（需要 `copy_*_user`，见
    [copy\_to\_user 与
    copy\_from\_user](0432_Driver_Char_CopyUser.md)）；也可以直接传整数值。
  - 未知命令返回 **`-ENOTTY`**（用户看到 "Inappropriate ioctl for device"）。
  - **`unlocked_ioctl`**：不持有"大内核锁（BKL）"，驱动需**自己加锁**，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)；旧的带 `inode`
    参数的 `ioctl` 成员已移除。

## 命令号的编码

命令号 `cmd` 是一个 32 位整数，**按位编码**了"方向、数据大小、设备类型、序号"，用宏生成：

``` c
#include <linux/ioctl.h>
#define MYDEV_MAGIC 'k'                                          // 类型码：8 位，选一个不冲突的字符（参考 Documentation/userspace-api/ioctl/ioctl-number.rst）
#define MYDEV_RESET       _IO(MYDEV_MAGIC, 0)                    // 无数据
#define MYDEV_SET_CONFIG  _IOW(MYDEV_MAGIC, 1, struct my_config) // 用户 → 内核（write）
#define MYDEV_GET_STATUS  _IOR(MYDEV_MAGIC, 2, struct my_status) // 内核 → 用户（read）
#define MYDEV_XFER        _IOWR(MYDEV_MAGIC, 3, struct my_xfer)  // 双向
```

``` text
 31 30 | 29 ......... 16 | 15 ...... 8 | 7 ....... 0
 dir   |     size        |    type     |    nr
 2 位  |    14 位        |    8 位     |   8 位
```

| 字段            | 含义                                                                    | 提取宏              |
| ------------- | --------------------------------------------------------------------- | ---------------- |
| `dir`（方向，2 位） | `_IOC_NONE`/`_IOC_WRITE`/`_IOC_READ`，**以用户态视角**命名：`_IOW` = 用户**写**给内核 | `_IOC_DIR(cmd)`  |
| `size`（14 位）  | 参数结构体大小（≤ 16 KiB）                                                     | `_IOC_SIZE(cmd)` |
| `type`（8 位）   | "魔数"，标识设备/子系统，避免不同驱动命令号冲突                                             | `_IOC_TYPE(cmd)` |
| `nr`（8 位）     | 命令序号                                                                  | `_IOC_NR(cmd)`   |

好处：**驱动可根据 `_IOC_DIR`/`_IOC_SIZE`
自动校验**用户指针的读写方向与大小（`access_ok`），`strace`
也能解码出命令含义。**不要手写数值**，一定用 `_IO*` 宏，并把头文件（含结构体）放进用户态可见的 **uapi 头文件**。

### 结构体设计要点（ABI 一旦发布永不更改）

``` c
struct my_config {
    __u32 rate;
    __u32 mode;
    __u64 flags;          // 预留扩展
    __u32 reserved[4];    // 预留并要求用户置零，以便将来扩展
};
```

| 原则                                                       | 原因                                                   |
| -------------------------------------------------------- | ---------------------------------------------------- |
| 用定长类型（`__u32`、`__u64`、`__s16`），**不用 `long`/指针/`size_t`** | 32/64 位用户态布局一致，避免 compat 问题                          |
| 对齐与填充明确（显式 `__u32 pad`）                                  | 避免编译器插入隐式填充导致布局不同                                    |
| 预留字段并**校验为 0**                                           | 以后可以安全加字段（`copy_struct_from_user` 帮助处理新旧大小差异）        |
| 带版本/大小字段，或用 `flags` 扩展                                   | 向前兼容                                                 |
| 不把内核指针/地址泄漏给用户                                           | 安全，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md) |

## compat\_ioctl：32 位程序跑在 64 位内核

32 位用户程序传入的结构体布局（`long`、指针宽度、对齐）可能与 64 位内核不同。如果所有结构体只用定长类型且布局一致，直接用：

``` c
.compat_ioctl = compat_ptr_ioctl,        // 把 arg 转换为 64 位指针后调用 unlocked_ioctl
```

否则要自己实现 `compat_ioctl` 做结构体转换。

## ioctl 的利弊与替代

``` mermaid
flowchart TD
    A["要给设备提供新控制接口"] --> B{"数据流 vs 控制"}
    B -->|"字节流数据"| C["read write"]
    B -->|"简单标量配置 状态"| D["sysfs 属性 每个值一个文件 易脚本化"]
    B -->|"复杂结构化 命令 需要原子操作"| E["ioctl 慎重设计结构体 ABI"]
    B -->|"网络 多播事件 订阅"| F["netlink"]
    B -->|"调试用"| G["debugfs 非稳定 ABI"]
```

图中：简单的配置/状态优先用 **sysfs 属性**（可用 `cat/echo` 访问，易调试、自描述），见 [kobject 与
sysfs](0435_Driver_Model_kobject.md)、[模块参数](0426_Driver_Module_Param.md)；复杂、需要原子提交多个参数的命令才用
ioctl；网络与事件订阅用 netlink。

| 对比          | ioctl                 | sysfs 属性   | read/write |
| ----------- | --------------------- | ---------- | ---------- |
| 可脚本化（shell） | 否（需写程序）               | **是**      | 部分         |
| 结构化/原子多参数   | **是**                 | 否（每个文件一个值） | 否          |
| 自描述         | 否（需头文件文档）             | 文件名即含义     | 否          |
| ABI 风险      | **高**（结构体一旦固定难改）      | 中（文本格式更灵活） | 中          |
| 审计/安全       | 难（命令号多、参数复杂，是历史漏洞多发区） | 易          | 易          |

内核社区对新增 ioctl 很谨慎（尤其是通用接口）；每个新命令号需在
`Documentation/userspace-api/ioctl/ioctl-number.rst` 登记。

## 常见错误与安全

| 问题                              | 说明                                                                                                                                                  |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| 不校验用户数据                         | 必须检查所有字段（范围、枚举值、大小），防止越界/整数溢出                                                                                                                       |
| **双重获取（double fetch）**          | 先 `copy_from_user` 读头部校验，之后又从用户内存读同一字段——用户可在两次读之间修改（TOCTOU）；应**一次拷贝到内核，之后只用副本**，见 [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md) |
| 把内核栈/堆未初始化数据 `copy_to_user` 给用户 | **信息泄漏**；结构体先 `memset` 清零或用 `= {0}`                                                                                                                 |
| 忘记加锁                            | 多个进程并发 ioctl，数据竞争，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)                                                                                       |
| 返回值滥用                           | 用负 errno 表示错误；成功返回 0 或非负值（可作为数据返回）                                                                                                                  |
| 睡眠在持锁                           | 在原子上下文不可 `copy_*_user`（可能缺页睡眠），见 [抢占模型](0374_Linux_Kernel_Sched_Preempt.md)                                                                         |
| 权限检查缺失                          | 敏感命令应检查 `capable(CAP_SYS_ADMIN)` 等，见 [capabilities](0413_Linux_Kernel_Container_Capabilities.md)                                                    |

## 调试与观察

``` bash
strace -e trace=ioctl ./app                       # 见 strace：ioctl(3, _IOC(_IOC_READ, 0x6b, 0x2, 0x10), 0x7ffe...) = 0
strace -e trace=ioctl -v ./app 2>&1 | head
sudo bpftrace -e 'tracepoint:syscalls:sys_enter_ioctl { printf("%s cmd=0x%x\n", comm, args->cmd); }'      # 见 eBPF 与 bpftrace
python3 -c 'import sys; c=0x80106b02; print("dir",c>>30,"size",(c>>16)&0x3fff,"type",chr((c>>8)&0xff),"nr",c&0xff)'
```

`strace` 对已知设备（V4L2、DRM、网卡）能把命令号解码成名字；自己的 ioctl 显示 `_IOC(dir, type, nr,
size)`，对照头文件。

## 一个完整示例的用户态与内核态配合

用户态：

``` c
struct my_config cfg = { .rate = 9600 };
ioctl(fd, MYDEV_SET_CONFIG, &cfg);                 // 内核：copy_from_user → 设置
struct my_status st;
ioctl(fd, MYDEV_GET_STATUS, &st);                  // 内核：填充 → copy_to_user
```

编译时用户态与驱动**共享同一个 uapi 头文件**（`#include <linux/mydev.h>`），保证命令号与结构体一致。

## 常见问题

1.  **`Inappropriate ioctl for device`**：fd 不是该设备，或命令号不对/驱动没处理（返回
    `-ENOTTY`）。
2.  **命令号冲突**：不同驱动使用相同类型码+序号；选择未使用的魔数并登记。
3.  **32 位程序在 64 位内核上 ioctl 失败**：缺 `compat_ioctl` 或结构体布局不同。
4.  **`ioctl` 返回 `EFAULT`**：用户指针非法，`copy_*_user` 失败。
5.  **想暴露大量统计/配置**：用 sysfs/debugfs/netlink，不要无限增加 ioctl。
6.  **`ioctl` 的 `arg` 当整数还是指针**：由命令定义；`_IO(...)` 无数据，`arg`
    可当整数；`_IOR/_IOW` 的 `arg` 是指针。

## 相关文章

  - [file\_operations](0429_Driver_Char_FileOperations.md)
  - [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md)
  - [kobject 与 sysfs](0435_Driver_Model_kobject.md)
  - [strace](0343_Tools_Trace_strace.md)
