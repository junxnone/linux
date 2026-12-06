-----

| Title     | Linux Kernel Coroutine                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:39:08Z`                               |
| Updated @ | `2026-12-06T03:39:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/718) |

-----

# 协程与用户态线程

**协程**是在用户态调度的**轻量并发单元**：切换不经过内核，开销约几十纳秒，一个进程可承载百万协程。Go 的 goroutine、Rust
async、Python asyncio、C++20 协程、`libco`、`boost.context` 都属于这一类。与内核线程（见
[fork exec clone](0368_Linux_Kernel_ForkExecClone.md)）形成对比。

## 对比

| 项目     | 内核线程                  | 协程/用户态线程              |
| ------ | --------------------- | --------------------- |
| 调度     | 内核（抢占式）               | 用户态（通常协作式，或运行时抢占）     |
| 切换成本   | 约 1–5 µs（系统调用、TLB、缓存） | 约 20–100 ns           |
| 栈大小    | 默认 8MB（虚拟），实际按需       | 几 KB（Go 2KB 起可增长）     |
| 数量     | 数千到数万                 | 数十万到百万                |
| 能否利用多核 | 可以                    | 需配合多线程运行时（M:N 调度）     |
| 阻塞系统调用 | 只阻塞自己                 | **会阻塞所在内核线程**，需要运行时处理 |

## 实现方式

``` mermaid
flowchart LR
    A["有栈协程 stackful 每个协程独立栈 切换寄存器与栈指针"] --> B["Go goroutine libco boost.context ucontext"]
    C["无栈协程 stackless 编译器转换为状态机 保存在堆上"] --> D["Rust async C++20 Python generator JS async"]
```

图中：**有栈协程**切换时保存/恢复寄存器与栈指针，可在任意嵌套调用深处暂停；**无栈协程**由编译器转为状态机，只能在 `await`
处暂停，开销更小。

## 上下文切换示例（ucontext）

``` c
#include <ucontext.h>
static ucontext_t main_ctx, co_ctx;
static char stack[64 * 1024];
void co_fn(void) { puts("in coroutine"); swapcontext(&co_ctx, &main_ctx); puts("resumed"); }
int main(void) {
    getcontext(&co_ctx);
    co_ctx.uc_stack.ss_sp = stack; co_ctx.uc_stack.ss_size = sizeof stack;
    co_ctx.uc_link = &main_ctx;
    makecontext(&co_ctx, co_fn, 0);
    swapcontext(&main_ctx, &co_ctx);     // 切入
    puts("back in main");
    swapcontext(&main_ctx, &co_ctx);     // 再次切入
}
```

`swapcontext` 会保存信号掩码（有系统调用）；高性能库用手写汇编只保存必要寄存器。

## 与 I/O 多路复用结合

协程的核心价值：**用同步风格写代码，底层由事件循环异步执行**。

``` mermaid
flowchart LR
    A["协程 read socket 数据未到"] --> B["运行时 注册 fd 到 epoll 并 挂起协程"]
    B --> C["调度器 切换到 其他就绪协程"]
    C --> D["epoll_wait 返回 fd 可读"]
    D --> E["恢复 协程 继续 read"]
```

图中：阻塞 I/O 被运行时转换为"挂起协程 + epoll/io\_uring 等待"，所以单线程也能处理大量连接，见
[epoll](0401_Linux_Kernel_Network_epoll.md)、[io\_uring](0402_Linux_Kernel_Network_iouring.md)。

## 注意与陷阱

| 问题         | 说明                                                                   |
| ---------- | -------------------------------------------------------------------- |
| 阻塞调用卡死调度   | 在协程里用阻塞 `sleep`、`read`、数据库驱动会卡住线程；Go 运行时自动让出，Python/Node 要用异步版本      |
| CPU 密集任务   | 协作式协程不会被抢占，会饿死其他协程（Go 1.14+ 有异步抢占）                                   |
| 线程本地存储     | 协程可能在不同线程恢复，TLS 失效，见 [线程本地存储 TLS](0716_Linux_Kernel_TLS.md)          |
| 栈溢出与大小     | 固定栈需要预估，深递归危险；Go 用可增长栈                                               |
| 调试/剖析      | 栈不是线程栈，gdb/perf 需要运行时支持，见 [火焰图读法 CPU 篇](0649_Linux_Perf_FlameCPU.md) |
| 锁          | 不要在持有互斥锁时 `await`/切换                                                 |
| 与信号、`fork` | 兼容性复杂                                                                |

## 选型

| 语言/库     | 模型                                                                                        |
| -------- | ----------------------------------------------------------------------------------------- |
| Go       | 有栈协程，M:N，运行时抢占                                                                            |
| Rust     | 无栈 async/await，Tokio 运行时                                                                  |
| Python   | 无栈 asyncio（单线程事件循环）                                                                       |
| Java 21+ | **虚拟线程**（Loom），有栈，挂载到平台线程                                                                 |
| C/C++    | libco、libdill、boost.fiber、C++20 `co_await`                                                |
| Linux 内核 | **没有**协程；但有 workqueue、`kthread` 等，见 [tasklet 与 workqueue](0378_Linux_Kernel_Workqueue.md) |

## Reference

  - [Go 调度器](https://go.dev/src/runtime/HACKING)
  - [C++20
    coroutines](https://en.cppreference.com/w/cpp/language/coroutines)
