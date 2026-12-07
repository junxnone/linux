-----

| Title     | Linux Debug OopsRead                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:33:09Z`                               |
| Updated @ | `2026-12-07T03:43:06Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/690) |

-----

# 内核 oops 速读

内核发生**非法操作**（空指针解引用、页错误、非法指令、`BUG()`）时会打印 **oops** 信息；若在不可恢复上下文或设置了
`panic_on_oops`，则变成 **panic**。学会读 oops 能快速判断问题模块与代码位置。实战见 [oops 与 panic
分析](0462_Driver_Debug_Oops.md)。

## 示例

``` text
BUG: kernel NULL pointer dereference, address: 0000000000000010
#PF: supervisor read access in kernel mode
#PF: error_code(0x0000) - not-present page
PGD 0 P4D 0
Oops: 0000 [#1] PREEMPT SMP NOPTI
CPU: 3 PID: 1234 Comm: myapp Tainted: G           OE      6.5.0-21-generic #21-Ubuntu
Hardware name: Dell Inc. ... BIOS 1.2 05/05/2024
RIP: 0010:mydrv_read+0x2a/0x90 [mydrv]
Code: 48 8b 47 10 ... <48> 8b 40 10 ...
RSP: 0018:ffffb3c4c1b8fe28 EFLAGS: 00010246
RAX: 0000000000000000 RBX: ffff9d4c8a2b3000 ...
Call Trace:
 <TASK>
 vfs_read+0xa6/0x330
 ksys_read+0x67/0xf0
 __x64_sys_read+0x19/0x30
 do_syscall_64+0x5b/0x80
 entry_SYSCALL_64_after_hwframe+0x6e/0xd8
 </TASK>
Modules linked in: mydrv(OE) ...
```

## 逐段解读

| 部分                                       | 含义                                                                                             |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------- |
| 第一行                                      | **错误类型与地址**：`NULL pointer dereference, address: 0x10` 说明访问了 `NULL + 0x10`（结构体偏移 0x10 的字段，指针为空） |
| `Oops: 0000 [#1]`                        | oops 序号（\#1 第一次；之后可能连锁）                                                                        |
| `PREEMPT SMP`                            | 内核特性                                                                                           |
| `CPU: 3 PID: 1234 Comm: myapp`           | **哪个 CPU、哪个进程**触发                                                                              |
| `Tainted: G OE`                          | **污染标志**：`P` 专有模块、`O` 外部（out-of-tree）模块、`E` 未签名模块、`W` 之前有警告、`D` 之前 oops/BUG；`G` 表示无专有模块        |
| `RIP: 0010:mydrv_read+0x2a/0x90 [mydrv]` | **出错指令**：函数 `mydrv_read`，偏移 0x2a，函数总长 0x90，位于模块 `mydrv`                                        |
| `Code:`                                  | 出错处机器码，`<xx>` 标出出错指令                                                                           |
| 寄存器                                      | 如 `RAX=0` 提示空指针来源                                                                              |
| `Call Trace`                             | **调用栈**，从下往上是调用顺序（最上是出错函数）                                                                     |
| `Modules linked in`                      | 加载的模块                                                                                          |

## 定位源码

``` bash
# 1 把 RIP 偏移转换为源码行
gdb vmlinux -ex 'list *(mydrv_read+0x2a)'              # 内核 / 模块（需 debuginfo 或带 -g 的 .ko）
gdb mydrv.ko -ex 'list *(mydrv_read+0x2a)'
addr2line -e mydrv.ko -f -i 0x2a                       # 模块相对地址（需 -g）
# 2 用内核脚本解码
./scripts/decode_stacktrace.sh vmlinux < oops.txt
./scripts/faddr2line mydrv.ko mydrv_read+0x2a/0x90
# 3 反汇编查看出错指令
objdump -dS mydrv.ko | less                            # 在 mydrv_read+0x2a 处
```

`faddr2line` 可正确处理内联函数，比 `addr2line` 更适合内核。

## 分析流程

``` mermaid
flowchart TD
    A["oops 日志 dmesg 或 pstore"] --> B["读第一行 错误类型"]
    B --> C["RIP 函数与模块 是谁的代码"]
    C --> D["转源码行 看哪个指针为空 或 越界"]
    D --> E["Call Trace 向下 找谁传入了坏参数"]
    E --> F["Tainted 与 Modules 判断是否第三方模块 引起"]
    F --> G["修复 或 提交上游 bug 报告"]
```

图中：先看类型与位置，再还原源码；调用栈告诉你**坏数据从哪来**；`Tainted`
决定是否能向上游报告（专有/外部模块污染的内核常被拒绝）。

## 常见 oops 类型

| 信息                                        | 含义                                                                   |
| ----------------------------------------- | -------------------------------------------------------------------- |
| `NULL pointer dereference`                | 空指针（地址很小）                                                            |
| `unable to handle page fault for address` | 访问了未映射地址（野指针）                                                        |
| `general protection fault`                | 非规范地址或段违规，常因内存损坏                                                     |
| `kernel BUG at file:line`                 | 代码里的 `BUG()`/`BUG_ON()` 断言触发                                         |
| `invalid opcode`                          | 非法指令（`BUG()`、代码损坏）                                                   |
| `Unable to handle kernel paging request`  | ARM 上的页错误，同上                                                         |
| `softlockup / hard LOCKUP / RCU stall`    | 非 oops：CPU 长时间不让出，见 [watchdog 与软死锁检测](0727_Linux_Kernel_Watchdog.md) |
| `Kernel panic - not syncing: ...`         | 无法恢复，系统停止                                                            |

## 保存现场

  - 日志：`journalctl -k -b -1`（上次启动）、[pstore 与
    ramoops](0687_Linux_Debug_pstore.md)、`netconsole`、[kdump 与
    crash](0351_Linux_Debug_kdump.md)。
  - 触发策略：`sysctl kernel.panic_on_oops=1 kernel.panic=10`（panic 并 10
    秒后重启）。
  - 复现：开启 [KASAN 与
    lockdep](0465_Driver_Debug_KASAN.md)、`CONFIG_DEBUG_*`、`slub_debug=FZP`
    提前暴露内存错误。

## Reference

  - [内核文档 Bug
    hunting](https://docs.kernel.org/admin-guide/bug-hunting.html)
  - [Tainted
    kernels](https://docs.kernel.org/admin-guide/tainted-kernels.html)
