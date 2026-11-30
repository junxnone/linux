-----

| Title     | Driver Char CopyUser                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:49Z`                               |
| Updated @ | `2026-11-30T03:10:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/432) |

-----

# copy\_to\_user 与 copy\_from\_user

内核**不能直接信任用户空间的指针**：它可能指向无效地址、内核内存、尚未换入的页，或在内核使用期间被另一个线程改变。因此内核与用户空间交换数据，**必须通过专门的拷贝函数**——`copy_from_user`（用户
→ 内核）、`copy_to_user`（内核 → 用户）等。这是驱动 `read/write/ioctl`
的基本功，也是**内核安全的关键防线**。用户/内核边界见
[用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)。

## 为什么不能直接解引用

``` c
static ssize_t my_write(struct file *f, const char __user *ubuf, size_t n, loff_t *pos)
{
    char c = ubuf[0];            // 错误！直接解引用用户指针
}
```

直接访问用户指针的危险：

| 风险                | 说明                                                                                |
| ----------------- | --------------------------------------------------------------------------------- |
| **指针可能指向内核内存**    | 恶意用户传入内核地址，内核"代为"读写，等于**任意内核内存读写**（提权）                                            |
| **页可能未映射/已换出**    | 用户页可能在磁盘上（swap）或未分配，访问会触发缺页；在不允许缺页的上下文会崩溃                                         |
| **地址无效**          | 野指针、空指针，导致内核 oops                                                                 |
| **SMAP/PAN 硬件保护** | CPU 禁止内核态直接访问用户页（除非显式放行），否则触发异常，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md) |
| **并发修改（TOCTOU）**  | 用户线程在内核检查之后、使用之前修改内容                                                              |
| **架构差异**          | 用户/内核地址空间在某些架构（SPARC、旧 x86 32 位）是分离的，无法直接访问                                       |

内核用 **`__user`** 注解标记用户指针（编译期由 `sparse` 检查），提醒"这个指针不能直接用"。

## 基本函数

``` c
#include <linux/uaccess.h>

unsigned long copy_from_user(void *to, const void __user *from, unsigned long n);    // 用户 → 内核
unsigned long copy_to_user(void __user *to, const void *from, unsigned long n);      // 内核 → 用户
```

**返回值是"未能拷贝的字节数"**：返回 0 表示全部成功；**非 0 表示失败**（访问了无效地址），驱动通常返回 `-EFAULT`：

``` c
if (copy_from_user(kbuf, ubuf, n))     // 非 0 = 失败
    return -EFAULT;
if (copy_to_user(ubuf, kbuf, n))
    return -EFAULT;
```

| 函数                                                    | 作用                                                                                    |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `get_user(x, ptr)` / `put_user(x, ptr)`               | 拷贝**单个标量**（1/2/4/8 字节），失败返回 `-EFAULT`；比 `copy_*` 更简洁高效                                |
| `strncpy_from_user(dst, src, count)`                  | 从用户拷贝以 NUL 结尾的字符串，返回长度（不含 NUL）或 `-EFAULT`                                             |
| `strnlen_user(s, n)`                                  | 用户字符串长度                                                                               |
| `clear_user(to, n)`                                   | 把用户内存清零                                                                               |
| `access_ok(addr, size)`                               | **只检查地址范围是否在用户空间**（不保证已映射），多数拷贝函数内部已做；单独使用要小心                                         |
| `copy_struct_from_user(dst, ksize, src, usize)`       | 处理**新旧结构体大小不同**：用户给的更小则补零，更大则要求多出部分全为 0（ABI 演进用，见 [ioctl](0431_Driver_Char_ioctl.md)） |
| `memdup_user(src, n)`                                 | 分配内核内存并拷贝（失败返回 `ERR_PTR`），`strndup_user` 同理                                           |
| `copy_from_user_nofault()` / `copy_to_user_nofault()` | **不产生缺页处理**，失败直接返回（用于不能睡眠的路径，如 NMI/tracing/eBPF 的 `bpf_probe_read_user`）              |
| `__copy_from_user`、`__get_user`（双下划线版）                | **不做 `access_ok` 检查**，只在调用者已检查且追求性能时使用，**易出错，新代码避免**                                  |

## 内部如何实现

``` mermaid
flowchart TD
    A["copy_from_user to from n"] --> B["access_ok 检查地址范围在用户空间"]
    B -->|"失败"| X["返回 n 全部未拷贝"]
    B --> C["打开 SMAP 访问窗口 stac 允许内核访问用户页"]
    C --> D["逐块 rep movs 拷贝"]
    D --> E{"访问用户页时 缺页或页无效?"}
    E -->|"缺页 且 页合法"| F["缺页处理：换入页 继续拷贝 可能睡眠"]
    E -->|"地址非法"| G["异常表 fixup：跳到修复代码 返回未拷贝字节数"]
    F --> D
    D --> H["完成 关闭 SMAP 窗口 clac 返回 0"]
```

图中：

  - 拷贝前先做**范围检查**；通过后临时**放开 SMAP**（x86 的 `stac/clac`，ARM64 的
    PAN）才能访问用户页。
  - 访问过程中如果用户页**还没映射**（需要缺页换入），缺页处理程序会把它换进来——所以 `copy_*_user`
    **可能睡眠**，**不能在原子上下文（持自旋锁、中断）中调用**，见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)、[抢占模型](0374_Linux_Kernel_Sched_Preempt.md)。
  - 如果地址**根本非法**（缺页处理判定不在合法
    VMA），触发异常，内核通过\*\*异常表（`__ex_table`）**找到预设的修复代码，让拷贝函数**返回"未拷贝字节数"\*\*而不是
    oops。这就是内核"安全地"碰用户内存的机制。

## 正确使用的原则

### 1\. 一次拷贝到内核，之后只用副本（防 TOCTOU）

``` c
// 错误：双重获取
if (copy_from_user(&hdr, ubuf, sizeof hdr)) return -EFAULT;
if (hdr.len > MAX) return -EINVAL;
if (copy_from_user(buf, ubuf + sizeof hdr, hdr.len)) ...        // OK
...
// 之后又从 ubuf 读 hdr.len 去使用 → 用户可能已改写，校验失效

// 正确：只拷贝一次，用内核副本做校验与使用
if (copy_from_user(&hdr, ubuf, sizeof hdr)) return -EFAULT;      // hdr 在内核栈上，用户无法再改
if (hdr.len > MAX) return -EINVAL;
```

### 2\. 先校验，后分配/拷贝

``` c
if (count > MAX_LEN) return -EINVAL;                  // 限制大小，防止用户让内核分配/拷贝海量内存
buf = kmalloc(count, GFP_KERNEL);
if (!buf) return -ENOMEM;
if (copy_from_user(buf, ubuf, count)) { kfree(buf); return -EFAULT; }
```

注意**整数溢出**：`n * size` 的乘法用
`array_size()`/`size_mul()`/`check_mul_overflow()`，见下表。

### 3\. 不泄漏内核数据

``` c
struct my_status st;              // 栈上未初始化的结构体，含填充字节
memset(&st, 0, sizeof st);        // 先清零！填充与未赋值字段可能包含内核栈上的敏感数据
st.value = 42;
if (copy_to_user(ubuf, &st, sizeof st)) return -EFAULT;     // 否则泄漏栈内容（信息泄漏漏洞）
```

内核也提供 `CONFIG_INIT_STACK_ALL_ZERO`/`init_on_alloc` 缓解，见
[内核加固](0417_Linux_Kernel_Security_Hardening.md)，但不应依赖。

### 4\. 长度与边界检查

| 检查       | 方法                                                                  |
| -------- | ------------------------------------------------------------------- |
| 用户给的长度上限 | 与固定最大值/缓冲区大小比较，使用 `min_t()` 截断                                      |
| 乘法溢出     | `check_mul_overflow()`、`array_size()`、`struct_size()`               |
| 偏移越界     | `*ppos` 与 `i_size`/缓冲区大小比较                                          |
| 返回已处理字节数 | 部分传输返回实际数量，见 [file\_operations](0429_Driver_Char_FileOperations.md) |

### 5\. 并发与上下文

  - 拷贝过程**可能睡眠**：**不要持有自旋锁**时调用；需要在锁内操作先把数据拷到内核缓冲，再释放锁，或用互斥锁，见
    [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md)。
  - 在中断/软中断/tasklet 中不能使用；要传数据给用户，放入缓冲区由进程上下文（`read`）取走。

## 不涉及用户内存的情形

`kernel_read/write`、套接字内核接口（`kernel_sendmsg`）、`kmap_local_page`（直接访问页）等用于**内核对内核**的数据传递；不要把
`copy_*_user` 用于内核指针（`set_fs(KERNEL_DS)` 的做法已被移除，现代内核用
`copy_from_kernel_nofault` 等专门接口）。

## 与 mmap 的对比

`copy_*_user` 每次都要**拷贝数据**（两次内存访问）。高吞吐场景（视频帧、大块 DMA 缓冲）用 **`mmap`**
让用户直接访问内核/设备缓冲，**零拷贝**，见 [mmap
驱动](0434_Driver_Char_mmap.md)、[DMA](0442_Driver_Hardware_DMA.md)；`splice`/`sendfile`
在管道/套接字间零拷贝搬页，见 [管道与 FIFO](0404_Linux_IPC_Pipe.md)。

## 调试

``` bash
dmesg -T | grep -iE 'segfault|general protection|BUG: unable|user access'    # 见 dmesg 文章
sudo bpftrace -e 'kprobe:_copy_to_user { @[comm] = sum(arg2); }'               # 各进程拷贝给用户的字节数，见 eBPF 与 bpftrace
sudo perf top -e cycles 2>/dev/null | head           # copy_user_enhanced_fast_string 占比高 → 大量数据拷贝，见 perf top
```

`CONFIG_HARDENED_USERCOPY` 对拷贝的**内核对象**做检查（必须在合法 slab
对象/栈范围内，不跨对象边界），违规会触发 `usercopy:
Kernel memory exposure attempt detected`，见 [伙伴系统与
slab](0383_Linux_Kernel_Memory_BuddySlab.md)。`CONFIG_DEBUG_ATOMIC_SLEEP`
能发现在原子上下文调用 `copy_*_user`。

## 常见问题

1.  **`copy_from_user` 返回非零就 `return -EFAULT`**：标准写法；不要把返回值当拷贝的字节数。
2.  **能在持自旋锁时用吗**：不能（可能睡眠）；先拷贝到内核缓冲再加锁，或改用互斥锁。
3.  **为什么用户态能传内核地址？** 用户可以传任何数值作为指针，`access_ok` 会拒绝落在内核空间的地址。
4.  **`copy_to_user` 返回部分失败**：一部分数据可能已写入，驱动要决定回滚或返回部分成功。
5.  **在 `ioctl` 中传结构体里含指针**：指针本身也是用户指针，要再次用 `copy_*_user`，并注意 compat 布局。
6.  **ABI 稳定**：用户结构体里的字段含义与大小一旦发布，不能随意更改，见
    [ioctl](0431_Driver_Char_ioctl.md)。

## 相关文章

  - [file\_operations](0429_Driver_Char_FileOperations.md)
  - [ioctl](0431_Driver_Char_ioctl.md)
  - [用户态与内核态](0363_Linux_Kernel_UserKernelMode.md)
  - [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)
