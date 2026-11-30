-----

| Title     | Driver Char mmap                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:16:14Z`                               |
| Updated @ | `2026-11-30T03:16:14Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/434) |

-----

# mmap 驱动

`read/write` 每次都要 `copy_*_user` 拷贝数据，见 [copy\_to\_user 与
copy\_from\_user](0432_Driver_Char_CopyUser.md)。对于**视频帧、显存、DMA
缓冲、寄存器区**这类大块或需要低延迟访问的内存，驱动可以实现
`.mmap`，让用户进程**把设备/内核内存直接映射到自己的地址空间**，之后像普通内存一样读写，**零拷贝**。用户侧映射基础见
[mmap](0389_Linux_Kernel_Memory_mmap.md)，虚拟内存见
[虚拟内存](0381_Linux_Kernel_Memory_VirtualMemory.md)。

## 基本流程

``` mermaid
flowchart TD
    A["用户 mmap fd 0 len PROT_RW MAP_SHARED"] --> B["内核创建 vm_area_struct VMA"]
    B --> C["调用驱动 f_op->mmap filp vma"]
    C --> D["驱动：建立页表映射 remap_pfn_range 或 vm_insert_page 或 fault 回调"]
    D --> E["用户访问该虚拟地址 直接命中设备或内核内存"]
```

图中：

  - 内核先为这次映射创建一个 **VMA**（描述用户地址区间与属性），再把它交给驱动的
    `.mmap`；驱动负责决定这段虚拟地址背后映射到**哪些物理页**。
  - 驱动有两种做法：**一次性映射全部**（`remap_pfn_range`），或**按需缺页时再映射**（`vm_operations_struct.fault`），见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## 映射物理区间：remap\_pfn\_range

适合寄存器、显存、预留内存（连续物理地址）：

``` c
static int my_mmap(struct file *f, struct vm_area_struct *vma)
{
    unsigned long size = vma->vm_end - vma->vm_start;
    if (size > DEV_SIZE) return -EINVAL;
    vm_flags_set(vma, VM_IO | VM_DONTEXPAND | VM_DONTDUMP);    // 6.3 前：vma->vm_flags |= ...
    vma->vm_page_prot = pgprot_noncached(vma->vm_page_prot);    // 寄存器：不缓存；帧缓冲可用 pgprot_writecombine
    return remap_pfn_range(vma, vma->vm_start, phys_base >> PAGE_SHIFT, size, vma->vm_page_prot);
}
```

| 函数/标志                                         | 作用                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------- |
| `remap_pfn_range(vma, addr, pfn, size, prot)` | 把物理页帧号区间映射到用户地址（一次建好页表）                                                         |
| `vm_iomap_memory(vma, start, len)`            | 针对 I/O 内存的更简单封装                                                                 |
| `vm_insert_page(vma, addr, page)`             | 映射单个内核页（`kmalloc`/`alloc_page` 得到）                                              |
| `pgprot_noncached` / `pgprot_writecombine`    | 设置缓存属性：寄存器要非缓存，显存常用写合并                                                          |
| `VM_IO` / `VM_DONTEXPAND` / `VM_DONTDUMP`     | 标记 I/O 映射、禁止 mremap 扩展、不写入 coredump，见 [core dump](0349_Linux_Debug_CoreDump.md) |

表中缓存属性选错会导致数据不一致或性能极差：寄存器映射用缓存会读到旧值。

## 映射内核缓冲：vm\_insert\_page 与 fault

内核缓冲（`alloc_pages`/`vmalloc`）物理上不一定连续，更适合**缺页时逐页映射**：

``` c
static vm_fault_t my_fault(struct vm_fault *vmf)
{
    struct my_dev *dev = vmf->vma->vm_private_data;
    pgoff_t off = vmf->pgoff;
    if (off >= dev->npages) return VM_FAULT_SIGBUS;
    struct page *page = vmalloc_to_page(dev->buf + off * PAGE_SIZE);
    get_page(page);
    vmf->page = page;                                          // 返回给内核去建页表
    return 0;
}
static const struct vm_operations_struct my_vm_ops = { .fault = my_fault };

static int my_mmap(struct file *f, struct vm_area_struct *vma)
{
    vma->vm_ops = &my_vm_ops;
    vma->vm_private_data = f->private_data;
    return 0;
}
```

DMA 一致性缓冲用 `dma_mmap_coherent()`，让 DMA 子系统处理缓存与映射细节，见
[DMA](0442_Driver_Hardware_DMA.md)。

## 用户态与同步

``` c
int fd = open("/dev/mydev", O_RDWR);
void *p = mmap(NULL, 4096, PROT_READ | PROT_WRITE, MAP_SHARED, fd, 0);   // 偏移 = 驱动定义的页号偏移
((volatile uint32_t *)p)[0] = 1;                                          // 写寄存器/共享内存
munmap(p, 4096);
```

注意事项：

  - 设备内存映射需用 `volatile`（寄存器）或适当的内存屏障，避免编译器/CPU 重排。
  - 多进程与设备**并发访问同一块内存**需要同步协议（序号、门铃寄存器、`poll` 通知），见 [poll 与
    select](0433_Driver_Char_poll.md)。
  - 映射的大小、偏移需按页对齐（4 KiB）。

## 安全与限制

| 问题          | 说明                                                                                |
| ----------- | --------------------------------------------------------------------------------- |
| 暴露不该暴露的物理内存 | 严格检查 `size/offset` 不超出设备区间，否则用户可读写任意物理内存（提权）                                      |
| `/dev/mem`  | 内核默认用 `CONFIG_STRICT_DEVMEM` 限制，见 [内核加固](0417_Linux_Kernel_Security_Hardening.md) |
| 内存生命周期      | 用户映射存在期间，驱动不可释放底层页；用引用计数（`get_page`）或在 `.close` 中处理                               |
| 缓存一致性       | 非 x86 平台要特别注意；使用 DMA API                                                          |

## 调试

``` bash
cat /proc/<pid>/maps | grep mydev       # 看映射区间与权限
cat /proc/<pid>/smaps | grep -A12 mydev
strace -e trace=mmap,munmap ./app       # 见 strace 文章
```

## 常见问题

1.  **mmap 返回 `ENODEV`**：驱动没有实现 `.mmap`。
2.  **访问时 `SIGBUS`**：fault 返回 `VM_FAULT_SIGBUS`（偏移越界）或底层页已释放。
3.  **读到的值不更新**：映射用了缓存属性，寄存器应 `pgprot_noncached`。
4.  **`mmap` 后修改不可见**：使用了 `MAP_PRIVATE`（写时复制），设备/共享内存要 `MAP_SHARED`。
5.  **偏移的含义**：`offset` 由驱动解释，常用来区分多个缓冲区（V4L2 的 buffer offset）。

## 相关文章

  - [file\_operations](0429_Driver_Char_FileOperations.md)
  - [mmap](0389_Linux_Kernel_Memory_mmap.md)
  - [DMA](0442_Driver_Hardware_DMA.md)
  - [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md)
