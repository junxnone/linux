-----

| Title     | Linux Kernel TLS                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:38:53Z`                               |
| Updated @ | `2026-12-07T03:54:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/716) |

-----

# 线程本地存储 TLS

**线程本地存储（TLS, Thread-Local Storage）**
让每个线程拥有一份**独立的变量副本**，无需加锁即可避免多线程共享。`errno`、`__thread`
变量、C++ `thread_local` 都依赖它。实现涉及编译器、链接器、动态加载器和内核（`FS`/`GS` 段寄存器）。

## 使用

``` c
__thread int counter = 0;            // GCC/Clang
_Thread_local int x;                 // C11
thread_local std::string buf;        // C++11
// 每个线程看到各自独立的 counter
```

`errno` 就是 TLS：`#define errno (*__errno_location())`。

## 实现（x86-64）

``` mermaid
flowchart LR
    A["线程创建 clone CLONE_SETTLS"] --> B["为线程分配 TLS 块 与 TCB 线程控制块"]
    B --> C["FS 段基址寄存器 指向 TCB"]
    C --> D["访问 __thread 变量 编译为 fs 前缀 偏移寻址 mov fs:offset"]
```

图中：每个线程的 `FS` 基址指向自己的 TCB；TLS 变量是相对 `FS` 的固定偏移，访问**只需一条指令**，无需函数调用或加锁。

``` asm
# x86-64 访问 __thread int counter（local-exec 模型）
mov  eax, DWORD PTR fs:counter@tpoff
```

## 访问模型

TLS 变量在不同链接场景下有四种模型（代价递增）：

| 模型                 | 场景                       | 开销                          |
| ------------------ | ------------------------ | --------------------------- |
| **local-exec**     | 可执行文件自己的变量               | 最快：`fs:偏移` 常量               |
| **initial-exec**   | 动态库，加载期（启动时）确定偏移，GOT 取偏移 | 快                           |
| **local-dynamic**  | 动态库内部变量                  | 调用 `__tls_get_addr` 一次后相对寻址 |
| **global-dynamic** | 动态库，可 `dlopen`           | 每次访问调用 `__tls_get_addr`，最慢  |

``` bash
gcc -ftls-model=initial-exec -fPIC -shared lib.c        # 指定模型
readelf -l a.out | grep TLS ; readelf -S a.out | grep tdata
objdump -d lib.so | grep tls_get_addr
```

`.tdata`（已初始化 TLS 模板）与 `.tbss`（零初始化）节在线程创建时被**复制/清零**到每线程的 TLS 块中。动态库用
`dlopen` 加载后的 TLS 由动态链接器（`ld.so`）在 `dtv`（动态线程向量）中管理，见 [ELF
加载与动态链接](0717_Linux_Kernel_ELFLoad.md)。

## 内核视角

  - `clone(CLONE_SETTLS, tls)`：线程创建时设置新线程的 TLS 基址（x86-64 写
    `FS_BASE`，ARM64 写 `TPIDR_EL0`）。
  - `arch_prctl(ARCH_SET_FS, addr)`：glibc 在进程启动时为主线程设置。
  - 上下文切换时保存/恢复 `FS/GS` 基址，见 [fork exec
    clone](0368_Linux_Kernel_ForkExecClone.md)、[task\_struct](0367_Linux_Kernel_TaskStruct.md)。
  - 内核自己的"每 CPU 变量"（`GS` 基址指向 per-CPU 区）是类似概念，见 [per-CPU
    变量](0763_Linux_Kernel_PerCPU.md)。

## 典型坑

| 问题                     | 说明                                                                                 |
| ---------------------- | ---------------------------------------------------------------------------------- |
| 线程池里复用线程时 TLS 状态**残留** | `thread_local` 对象在线程退出才析构；池化线程会持有旧数据                                               |
| 协程/用户态调度与 TLS          | 协程切换线程后 TLS 地址可能变（编译器缓存 `fs:` 基址导致错误），见 [协程与用户态线程](0718_Linux_Kernel_Coroutine.md) |
| `dlopen` 的库用大量 TLS     | 全局动态 TLS 有静态预留空间限制（`GLIBC_TUNABLES=glibc.rtld.optional_static_tls`）                |
| 内存占用                   | 每线程一份副本，大对象 × 线程数                                                                  |
| 在信号处理函数中使用 TLS         | 安全性依实现而定，避免                                                                        |
| 静态链接/musl 实现差异         | 动态模型细节不同                                                                           |

## Reference

  - [ELF Handling For Thread-Local Storage
    (Drepper)](https://www.akkadia.org/drepper/tls.pdf)
  - `man 3 pthread_key_create`（替代的运行时 API）
