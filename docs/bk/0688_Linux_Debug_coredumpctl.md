-----

| Title     | Linux Debug coredumpctl                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:45Z`                               |
| Updated @ | `2026-12-07T03:43:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/688) |

-----

# coredumpctl

在使用 systemd 的系统中，进程崩溃产生的 core dump 默认由 **`systemd-coredump`** 收集（通过
`/proc/sys/kernel/core_pattern` 的管道），保存并索引元数据。**`coredumpctl`**
用来列出、查看、导出和用 gdb 调试这些崩溃。基础见 [core
dump](0349_Linux_Debug_CoreDump.md)。

## 确认启用

``` bash
cat /proc/sys/kernel/core_pattern
# |/lib/systemd/systemd-coredump %P %u %g %s %t %c %h
ulimit -c                                 # 为 0 则不会生成 core；systemd 服务用 LimitCORE=infinity
sudo apt install systemd-coredump         # 未安装则 core_pattern 为 core
```

## 使用

``` bash
coredumpctl list                          # 所有崩溃
coredumpctl list nginx                    # 按程序名
coredumpctl list --since yesterday
coredumpctl info                          # 最近一次崩溃详情（信号、栈摘要、命令行、cgroup）
coredumpctl info 1234                     # 按 PID
coredumpctl gdb                           # 用 gdb 打开最近的 core
coredumpctl gdb 1234 -A "-ex 'bt full'"   # 附加 gdb 参数
coredumpctl dump 1234 -o core.1234        # 导出 core 文件
coredumpctl debug --debugger=lldb
coredumpctl list -F COREDUMP_EXE          # 按字段
```

`info` 输出示例：

``` text
           PID: 1234 (myapp)
           UID: 1000
        Signal: 11 (SEGV)
     Timestamp: Mon 2025-01-15 10:20:33 CST
  Command Line: /usr/bin/myapp --serve
    Executable: /usr/bin/myapp
       Storage: /var/lib/systemd/coredump/core.myapp.1000.xxx.zst (present)
       Message: Process 1234 (myapp) of user 1000 dumped core.
                Stack trace of thread 1234:
                #0 0x... crash_func (myapp + 0x1234)
```

## 配置

``` ini
# /etc/systemd/coredump.conf
[Coredump]
Storage=external              # external 保存到磁盘 / journal / none
Compress=yes
ProcessSizeMax=2G
ExternalSizeMax=2G
MaxUse=5G
KeepFree=2G
```

``` bash
sudo systemctl edit myapp     # [Service] LimitCORE=infinity
sudo sysctl kernel.core_pattern='|/lib/systemd/systemd-coredump %P %u %g %s %t %c %h'
```

## 排查流程

``` mermaid
flowchart TD
    A["服务崩溃 重启"] --> B["coredumpctl list 找崩溃记录"]
    B --> C["coredumpctl info 看信号 与 栈摘要"]
    C --> D["coredumpctl gdb 查看 bt full"]
    D --> E["需要符号 安装 debuginfo 或 带 -g 的构建"]
    E --> F["定位代码行 修复"]
```

图中：从列表到摘要再到 gdb 逐层深入；没有调试符号时栈只有地址，需安装 `*-dbgsym` 或用 `debuginfod`：`export
DEBUGINFOD_URLS=https://debuginfod.ubuntu.com`。

## 常见信号

| 信号           | 含义                             |
| ------------ | ------------------------------ |
| SIGSEGV (11) | 非法内存访问                         |
| SIGABRT (6)  | `abort()`，断言失败、`free()` 检测到堆损坏 |
| SIGBUS (7)   | 总线错误，对齐/mmap 文件被截断             |
| SIGFPE (8)   | 算术异常                           |
| SIGILL (4)   | 非法指令（CPU 指令集不匹配）               |

gdb 调试见 [gdb 调试](0350_Linux_Debug_gdb.md)，更多崩溃分析 [AddressSanitizer
崩溃分析](0689_Linux_Debug_ASan.md)。

## 注意

  - core 可能包含**敏感数据**（密码、密钥），注意权限与清理。
  - 容器内崩溃：core 由**宿主**的 `core_pattern` 处理，K8s 中需要额外收集方案。
  - 磁盘占用：`MaxUse` 自动清理旧 core。

## Reference

  - `man coredumpctl`、`man systemd-coredump`
