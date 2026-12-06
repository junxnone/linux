-----

| Title     | Linux Kernel ELFLoad                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:39:00Z`                               |
| Updated @ | `2026-12-06T03:39:00Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/717) |

-----

# ELF 加载与动态链接

运行 `./a.out` 时，内核的 `execve` 加载 **ELF**
可执行文件，若是动态链接程序，再交给\*\*动态链接器（ld.so）\*\*加载共享库并重定位。理解该过程能解释
`Segmentation fault` 的某些起因、`LD_PRELOAD`、PIE/ASLR、符号解析与启动延迟。ELF 结构见
[readelf objdump nm](0549_Tools_Dev_Binutils.md)。

## 整体流程

``` mermaid
flowchart TD
    A["execve /bin/prog"] --> B["内核 load_elf_binary 读 ELF 头 与 程序头"]
    B --> C["按 PT_LOAD 段 mmap 到内存 PIE 加随机基址"]
    C --> D{"有 PT_INTERP"}
    D -->|是 动态链接| E["同时映射 解释器 ld-linux.so"]
    D -->|否 静态链接| G["跳到程序入口 _start"]
    E --> F["内核 设置 栈 argv envp auxv 跳转到 ld.so 入口"]
    F --> H["ld.so 加载 DT_NEEDED 依赖库 重定位 初始化 TLS 与 构造函数"]
    H --> G
    G --> I["_start 到 __libc_start_main 到 main"]
```

图中：内核只负责把主程序和**解释器**映射进来并准备好栈；**加载依赖库、解析符号、重定位**都由用户态的 `ld.so`
完成，之后才跳到程序入口。

## 内核做什么

``` bash
readelf -h a.out | grep -E 'Type|Entry'          # EXEC 或 DYN(PIE)
readelf -l a.out                                  # 程序头：PT_LOAD、PT_INTERP、PT_DYNAMIC、PT_TLS、PT_GNU_STACK
readelf -p .interp a.out                          # /lib64/ld-linux-x86-64.so.2
cat /proc/self/maps | head                        # 实际映射
LD_SHOW_AUXV=1 /bin/true                          # 辅助向量 AT_PHDR AT_ENTRY AT_RANDOM
```

| 内容           | 说明                                                                                                       |
| ------------ | -------------------------------------------------------------------------------------------------------- |
| `PT_LOAD`    | 可加载段，权限 R/W/X（代码段 RX，数据段 RW）                                                                             |
| `PT_INTERP`  | 解释器路径                                                                                                    |
| `PT_DYNAMIC` | 动态链接信息（`DT_NEEDED`、符号表、重定位）                                                                              |
| **auxv**     | 内核传给用户态的辅助向量：程序头地址、入口、随机字节、vDSO 地址等，见 [vDSO](0365_Linux_Kernel_vDSO.md)                                  |
| ASLR         | 栈、堆、mmap、PIE 基址随机，`/proc/sys/kernel/randomize_va_space`，见 [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md) |

## ld.so 做什么

1.  读取 `DT_NEEDED` 依赖，按**搜索顺序**查找并 `mmap` 各 `.so`（`RPATH` →
    `LD_LIBRARY_PATH` → `RUNPATH` → `ld.so.cache` → 默认目录，见 [动态库与
    LD\_LIBRARY\_PATH](0551_Tools_Dev_SharedLib.md)）。
2.  **重定位**：修正地址相关的引用。
3.  **符号解析**：按加载顺序（全局作用域）查找，先到先得（`LD_PRELOAD` 优先）。
4.  初始化 TLS（见 [线程本地存储 TLS](0716_Linux_Kernel_TLS.md)）。
5.  执行各库的 `DT_INIT_ARRAY` 构造函数，最后到主程序。

## 延迟绑定（lazy binding）：PLT 与 GOT

``` mermaid
flowchart LR
    A["调用 printf 跳到 PLT 条目"] --> B["第一次 GOT 项指向 PLT 解析桩"]
    B --> C["_dl_runtime_resolve 查找 printf 地址"]
    C --> D["把地址写回 GOT"]
    D --> E["后续调用 PLT 直接跳 GOT 中的真实地址"]
```

图中：函数地址在**第一次调用时才解析**并缓存在 GOT，之后只多一次间接跳转，启动更快。

``` bash
LD_BIND_NOW=1 ./a.out                             # 启动时解析全部符号
gcc -Wl,-z,now -Wl,-z,relro -fPIE -pie app.c      # Full RELRO：GOT 解析后只读，防止篡改（安全加固）
LD_DEBUG=libs,symbols,bindings ./a.out 2>&1 | head -30
LD_DEBUG=statistics ./a.out                       # 启动耗时统计
ldd ./a.out ; ldd -r ./a.out                      # 依赖与未解析符号，见 [ldd](0124_Tools_ldd.md)
```

## 与安全

| 机制                                                | 作用          |
| ------------------------------------------------- | ----------- |
| PIE + ASLR                                        | 地址随机，增加利用难度 |
| RELRO                                             | GOT 只读      |
| NX（`PT_GNU_STACK` 无 X）                            | 栈不可执行       |
| `LD_PRELOAD`/`LD_LIBRARY_PATH` 对 setuid 程序**被忽略** | 防提权         |
| `AT_SECURE`                                       | 安全执行模式标志    |

## 优化启动

  - 减少依赖库数量与符号（`-fvisibility=hidden`）。
  - prelink（已淘汰）→ 使用 `-z now` 的取舍。
  - 静态链接（musl/glibc 静态）避免动态加载，但失去共享与更新便利。
  - 排查启动慢：`LD_DEBUG=statistics`、`strace -tt -e openat`。

## Reference

  - `man ld.so`、`man 5 elf`
  - [How programs get run: ELF binaries
    (LWN)](https://lwn.net/Articles/631631/)
