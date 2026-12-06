-----

| Title     | Linux Kernel Userfaultfd                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:41Z`                               |
| Updated @ | `2026-12-06T03:49:41Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/734) |

-----

# userfaultfd

**userfaultfd** 让**用户态**处理**缺页异常**：把一段内存注册给
`userfaultfd`，进程访问这些尚未提供数据的页时，内核不自己处理，而是把事件通过文件描述符通知用户态线程，由它**提供页内容**后唤醒访问者。是**虚拟机热迁移后拷贝（post-copy）**、快照懒加载、垃圾回收、检查点恢复的基础。缺页原理见
[缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## 流程

``` mermaid
sequenceDiagram
    participant A as 工作线程 访问内存
    participant K as 内核缺页处理
    participant H as 处理线程 持有 uffd
    A->>K: 访问已注册但未映射的页
    K->>H: 通过 uffd 事件 UFFD_EVENT_PAGEFAULT 地址 标志
    H->>K: ioctl UFFDIO_COPY 提供页内容
    K->>A: 页就绪 唤醒 重试访问
```

图中：缺页线程**阻塞**，直到用户态处理线程通过 `UFFDIO_COPY`/`ZEROPAGE`/`CONTINUE`
填充页；对访问者透明。

## 示例

``` c
#include <linux/userfaultfd.h>
#include <sys/syscall.h>
int uffd = syscall(SYS_userfaultfd, O_CLOEXEC | O_NONBLOCK | UFFD_USER_MODE_ONLY);
struct uffdio_api api = { .api = UFFD_API, .features = 0 };
ioctl(uffd, UFFDIO_API, &api);

void *region = mmap(NULL, len, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0);
struct uffdio_register reg = { .range = { (unsigned long)region, len }, .mode = UFFDIO_REGISTER_MODE_MISSING };
ioctl(uffd, UFFDIO_REGISTER, &reg);

// 处理线程
struct uffd_msg msg;
read(uffd, &msg, sizeof msg);                       // 阻塞等待缺页
if (msg.event == UFFD_EVENT_PAGEFAULT) {
    struct uffdio_copy c = { .dst = msg.arg.pagefault.address & ~(page-1), .src = (unsigned long)src_page, .len = page };
    ioctl(uffd, UFFDIO_COPY, &c);                   // 填页并唤醒
}
```

## 注册模式

| 模式                  | 触发          | 用途                              |
| ------------------- | ----------- | ------------------------------- |
| `MISSING`           | 访问**未映射**页  | 懒加载、post-copy 迁移                |
| `WP`（write-protect） | **写**保护页    | 增量快照、脏页跟踪（替代 soft-dirty）、GC 写屏障 |
| `MINOR`             | 页在页缓存已有但未映射 | hugetlbfs/shmem 的"次级缺页"，加速迁移    |

## 典型应用

| 场景                        | 说明                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------- |
| **KVM/QEMU post-copy 迁移** | 目的主机先运行 VM，缺的页通过 uffd 向源端按需拉取，缩短停机，见 [KVM 与 QEMU](0298_Linux_Virtualization_KVM.md) |
| **Firecracker/容器快照懒恢复**   | 从快照文件按需加载内存页，毫秒级启动                                                                  |
| **CRIU 检查点/恢复**           | `lazy-pages` 模式                                                                     |
| **GC 与并发拷贝**              | 用 WP 模式实现写屏障                                                                        |
| **调试/模糊测试**               | 观察访问模式                                                                              |
| **dirty tracking**        | WP 模式跟踪脏页（比 soft-dirty 精确）                                                          |

## 权限与安全

``` bash
cat /proc/sys/vm/unprivileged_userfaultfd         # 0：非特权需 CAP_SYS_PTRACE 或使用 UFFD_USER_MODE_ONLY
ls /dev/userfaultfd                                # 5.11+ 通过 /dev 节点授权（比 sysctl 更细）
```

历史上 uffd 可被用于**延长内核中缺页处理的停顿**，辅助竞争条件利用（扩大 race
window）；因此默认限制非特权使用，`UFFD_USER_MODE_ONLY`
仅处理用户态触发的缺页。

## 性能与注意

  - 每次缺页需要**线程切换 + ioctl**，延迟约几十微秒，**不适合热点路径**；常配合预取、批量填充（`UFFDIO_COPY`
    一次多页）。
  - 应处理 `UFFD_EVENT_REMOVE`/`REMAP`/`FORK` 事件（需要对应 feature）。
  - 与大页、THP、KSM 的交互需要小心，见 [THP 与 HugePages 调优](0652_Linux_Perf_THP.md)。
  - 内存模型见 [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)、[mmap 与
    brk](0389_Linux_Kernel_Memory_mmap.md)。

## Reference

  - [内核文档
    userfaultfd](https://docs.kernel.org/admin-guide/mm/userfaultfd.html)
  - `man 2 userfaultfd`
