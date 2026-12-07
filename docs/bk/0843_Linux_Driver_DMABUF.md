-----

| Title     | Linux Driver DMABUF                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:29:58Z`                               |
| Updated @ | `2026-12-07T03:45:16Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/843) |

-----

# DMA-BUF 与零拷贝

不同设备/驱动之间（摄像头 → ISP → GPU → 显示、解码器 → 显示、GPU →
编码器）共享一块缓冲时，**拷贝会浪费带宽和时延**。**DMA-BUF**
是内核的**跨设备/跨进程缓冲区共享框架**：缓冲区用**文件描述符（fd）**表示，导出者分配，多个导入者通过 fd
**映射同一块物理内存**，实现**零拷贝**。

## 角色与流程

``` mermaid
flowchart LR
    A["导出者 exporter 如 GPU DRM 驱动 V4L2 相机 分配缓冲"] -->|dma_buf_export 得到 fd| B["dma_buf 对象"]
    B -->|fd 经 Unix socket SCM_RIGHTS 或 ioctl 传递| C["导入者 importer 如 显示 编码器 GPU"]
    C -->|dma_buf_attach + map_attachment 获得 DMA 地址 sg_table| D["设备 DMA 直接读写同一物理内存"]
    E["同步 dma_fence 保证 生产者写完 才读"] --> D
```

图中：导出者把缓冲封装为 `struct dma_buf` 并给出 fd；导入者 **attach** 后为自己的设备 **map** 得到
DMA 地址（含 IOMMU 映射，见 [IOMMU 驱动](0821_Linux_Driver_IOMMU.md)）；**fence**
作为同步原语，表明"写完成"。

## 驱动 API（导出）

``` c
static const struct dma_buf_ops my_ops = {
    .map_dma_buf = my_map, .unmap_dma_buf = my_unmap, .release = my_release, .mmap = my_mmap, .vmap = my_vmap,
};
DEFINE_DMA_BUF_EXPORT_INFO(exp_info);
exp_info.ops = &my_ops; exp_info.size = size; exp_info.flags = O_RDWR; exp_info.priv = obj;
struct dma_buf *buf = dma_buf_export(&exp_info);
int fd = dma_buf_fd(buf, O_CLOEXEC);                      // 返回给用户态

// 导入者
struct dma_buf *b = dma_buf_get(fd);
struct dma_buf_attachment *att = dma_buf_attach(b, dev);
struct sg_table *sgt = dma_buf_map_attachment_unlocked(att, DMA_BIDIRECTIONAL);   // 得到 DMA 地址列表
/* 设备编程使用 sgt */
dma_buf_unmap_attachment_unlocked(att, sgt, DMA_BIDIRECTIONAL); dma_buf_detach(b, att); dma_buf_put(b);
```

## 用户态使用

| 路径                        | 说明                                                                                                                                                     |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **DRM PRIME**             | `drmPrimeHandleToFD` / `drmPrimeFDToHandle`：GPU 缓冲导出为 fd，Wayland/EGL（`EGL_EXT_image_dma_buf_import`）、VA-API、Vulkan（`VK_EXT_external_memory_dma_buf`）导入 |
| **V4L2**                  | `VIDIOC_EXPBUF` 导出、`V4L2_MEMORY_DMABUF` 导入，见 [V4L2 框架](0450_Driver_Media_V4L2.md)                                                                      |
| **dma-heap**              | `/dev/dma_heap/system`、`/dev/dma_heap/linux,cma`：用户态直接从堆分配 DMA-BUF（取代 Android ION）                                                                     |
| mmap                      | 用户态 `mmap(fd)` CPU 访问时需 `DMA_BUF_IOCTL_SYNC` 保证缓存一致                                                                                                    |
| Wayland `linux-dmabuf` 协议 | 客户端把 GPU 缓冲直接交给合成器，无拷贝                                                                                                                                 |

``` bash
ls -l /dev/dma_heap/ ; sudo cat /sys/kernel/debug/dma_buf/bufinfo            # 所有 dma_buf：大小、导出者、附着者
ls -l /proc/<PID>/fd | grep dmabuf ; cat /proc/<PID>/fdinfo/<fd>              # exp_name、size、count
```

``` c
// 用户态：从 CMA 堆分配 DMA-BUF
int heap = open("/dev/dma_heap/linux,cma", O_RDONLY | O_CLOEXEC);
struct dma_heap_allocation_data a = { .len = 4 << 20, .fd_flags = O_RDWR | O_CLOEXEC };
ioctl(heap, DMA_HEAP_IOCTL_ALLOC, &a);                                          // a.fd 即 DMA-BUF fd
// CPU 访问前后同步
struct dma_buf_sync s = { .flags = DMA_BUF_SYNC_START | DMA_BUF_SYNC_RW }; ioctl(a.fd, DMA_BUF_IOCTL_SYNC, &s);
```

## 同步：dma\_fence

| 概念          | 说明                                                                     |
| ----------- | ---------------------------------------------------------------------- |
| `dma_fence` | 一次异步操作完成的信号（GPU 渲染完成、解码完成）                                             |
| 隐式同步        | 缓冲上挂 fence（`dma_resv`），读者自动等待写者                                        |
| 显式同步        | 用户态传递 `sync_file` fd（`sync_file`、timeline semaphore），Wayland/Vulkan 采用 |
| 死锁/超时       | fence 未被信号会让依赖者挂起；`dma_fence` 有超时与 `dma_fence_wait_timeout`            |

## 与其他共享方式

| 方式                                | 特点                                       |
| --------------------------------- | ---------------------------------------- |
| 普通共享内存（`memfd`/`shm`）             | CPU 之间共享，设备 DMA 需自行 pin                  |
| **DMA-BUF**                       | **设备间**与进程间共享，带 DMA 映射与同步                |
| `udmabuf`                         | 把 memfd 变成 DMA-BUF，用于虚拟机 GPU（virtio-gpu） |
| 用户态指针 + `get_user_pages`（USERPTR） | 旧方式，易有一致性/pin 开销                         |

## 常见问题

| 现象            | 原因                                                                                                     |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| 导入失败 `EINVAL` | 设备 DMA 约束不同（地址范围、连续性）：导出者需要\*\*连续内存（CMA）\*\*或设备能 scatter-gather，见 [CMA 连续内存](0735_Linux_Kernel_CMA.md) |
| 画面撕裂/花屏       | 缺同步（fence）、CPU 访问未 `SYNC`、缓存一致性                                                                        |
| fd 泄漏         | `dmabuf` 不被释放，内存持续增长；`bufinfo` 监控                                                                      |
| 跨 GPU 共享性能差   | 需 P2P/IOMMU 支持，可能经系统内存                                                                                 |
| `cache` 属性    | WC/UC/cached 不一致，需遵守 `dma_buf_begin_cpu_access`                                                        |

多媒体链路见 [V4L2 M2M 编解码](0844_Linux_Driver_V4L2M2M.md)、[DRM 与
KMS](0453_Driver_Media_DRM.md)。

## Reference

  - [内核文档 dma-buf](https://docs.kernel.org/driver-api/dma-buf.html)
