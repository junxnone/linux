-----

| Title     | Tools Trace SystemTap                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:31:56Z`                               |
| Updated @ | `2026-12-07T04:07:17Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/681) |

-----

# SystemTap

**SystemTap（stap）** 用类似 C 的脚本语言动态探测内核与用户程序：脚本被翻译为内核模块并加载，在
kprobe/uprobe/tracepoint 上运行。强大但需要内核调试符号与编译环境；在新系统上多被 [eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md) 取代，但 RHEL 系仍常用。

## 安装

``` bash
sudo apt install systemtap linux-headers-$(uname -r)       # 还需要 dbgsym：linux-image-$(uname -r)-dbgsym
stap-prep                                                  # 自动安装依赖
sudo stap -v -e 'probe begin { println("hello") exit() }'
```

## 脚本示例

``` c
# 谁在调用 open
probe syscall.openat {
    printf("%s(%d) open %s\n", execname(), pid(), filename)
}

# 函数延迟直方图
global start, lat
probe kernel.function("vfs_read") { start[tid()] = gettimeofday_us() }
probe kernel.function("vfs_read").return {
    if (tid() in start) { lat <<< gettimeofday_us() - start[tid()]; delete start[tid()] }
}
probe timer.s(10) { print(@hist_log(lat)); exit() }
```

``` bash
sudo stap -v script.stp
sudo stap -x 1234 script.stp           # 限定 PID，$target
sudo stap -L 'kernel.function("tcp_*")'   # 列出可探测点和参数
sudo stap -g unsafe.stp                # guru 模式，允许内嵌 C
```

## 常用探测点

| 探测点                                  | 说明                   |
| ------------------------------------ | -------------------- |
| `kernel.function("name")`            | 内核函数入口（`.return` 返回） |
| `syscall.*`                          | 系统调用                 |
| `process("/bin/x").function("f")`    | 用户函数                 |
| `kernel.trace("sched:sched_switch")` | tracepoint           |
| `timer.ms(100)`、`perf.hw.cpu_cycles` | 定时与性能事件              |

## 工作流程

``` mermaid
flowchart LR
    A["stap 脚本"] --> B["解析 与 类型检查 查找调试符号"]
    B --> C["生成 C 代码 编译为内核模块 .ko"]
    C --> D["staprun 加载 模块注册探针"]
    D --> E["输出到用户态 卸载"]
```

图中：SystemTap 每次运行都要**编译并加载内核模块**，启动慢、需要完整工具链与 `debuginfo`，也因此对生产环境更谨慎。

## 对比 eBPF

| 项目 | SystemTap         | eBPF/bpftrace                                                     |
| -- | ----------------- | ----------------------------------------------------------------- |
| 安全 | 内核模块，可能崩溃内核       | verifier 保证安全，见 [eBPF verifier](0782_Linux_Kernel_BPFVerifier.md) |
| 启动 | 慢（编译）             | 快                                                                 |
| 依赖 | debuginfo、headers | BTF（CO-RE，见 [BTF 与 CO-RE](0778_Linux_Kernel_BTFCORE.md)）          |
| 能力 | 极强，可内嵌 C          | 受 verifier 限制，逐版本增强                                               |
| 适用 | 旧内核、RHEL 7/8、复杂探测 | 新内核首选                                                             |

## Reference

  - [SystemTap](https://sourceware.org/systemtap/)
