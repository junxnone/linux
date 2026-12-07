-----

| Title     | Linux Debug SysRq                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:31Z`                               |
| Updated @ | `2026-12-07T03:43:21Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/686) |

-----

# Magic SysRq

**Magic SysRq** 是内核提供的**紧急按键组合**：即使系统几乎卡死，只要内核还在响应中断，就可以通过 `Alt + SysRq
+ <命令键>` 让内核执行同步磁盘、重新挂载只读、终止进程、安全重启等操作。是"救命稻草"，也是触发崩溃转储的方式。

## 启用

``` bash
cat /proc/sys/kernel/sysrq              # 0 禁用，1 全开，或位掩码
sudo sysctl kernel.sysrq=1
echo 'kernel.sysrq=1' | sudo tee /etc/sysctl.d/90-sysrq.conf
```

位掩码：2 控制台日志级别、4 键盘、8 调试、16 sync、32 只读重挂载、64 信号、128 重启/关机、256 实时任务。Ubuntu
默认 `176`（16+32+128）。

## 键盘组合

``` text
Alt + SysRq(PrtSc) + <键>
```

| 键     | 作用                              |
| ----- | ------------------------------- |
| `r`   | 键盘由 raw 模式取回（脱离 X）              |
| `e`   | 向所有进程发 SIGTERM（除 init）          |
| `i`   | 向所有进程发 SIGKILL（除 init）          |
| `s`   | 同步所有文件系统（**sync**）              |
| `u`   | 重新挂载为只读（**unmount**）            |
| `b`   | 立即重启（不做同步，**reboot**）           |
| `o`   | 关机                              |
| `f`   | 手动触发 **OOM killer**，杀最占内存的进程    |
| `c`   | **触发内核崩溃（panic）**，配合 kdump 生成转储 |
| `t`   | 打印所有任务状态与栈                      |
| `m`   | 打印内存信息                          |
| `w`   | 打印不可中断（D）状态任务的栈                 |
| `l`   | 打印所有 CPU 的栈（软死锁排查）              |
| `p`   | 打印当前寄存器                         |
| `0-9` | 设置控制台日志级别                       |
| `h`   | 帮助                              |

## 安全重启口诀：REISUB

系统死机时依次按（每步间隔几秒）：

**R**（取回键盘）→ **E**（TERM 所有进程）→ **I**（KILL 所有进程）→ **S**（同步磁盘）→
**U**（只读重挂载）→ **B**（重启）。

英文谚语 "Reboot Even If System Utterly Broken"（反过来 BUSIER 是 "Busier"）。

``` mermaid
flowchart LR
    A["R 夺回键盘"] --> B["E 终止进程"]
    B --> C["I 强杀进程"]
    C --> D["S 同步磁盘"]
    D --> E["U 只读挂载"]
    E --> F["B 重启 数据一致"]
```

图中：先尽量结束用户态进程，再同步与只读重挂载文件系统，最后才重启，大幅降低文件系统损坏风险，对比直接按电源键或 `B`。

## 无键盘使用（远程/串口）

``` bash
echo s | sudo tee /proc/sysrq-trigger        # 同步
echo u | sudo tee /proc/sysrq-trigger        # 只读重挂载
echo b | sudo tee /proc/sysrq-trigger        # 重启
echo c | sudo tee /proc/sysrq-trigger        # 触发 panic（生成 vmcore）
echo w | sudo tee /proc/sysrq-trigger ; sudo dmesg | tail -50    # 查看 D 状态进程栈
echo l | sudo tee /proc/sysrq-trigger        # 所有 CPU 回溯
```

串口控制台发送 BREAK + 命令键；虚拟机中用 `virsh send-key vm KEY_LEFTALT KEY_SYSRQ
KEY_B`。

## 调试用法

| 场景           | 命令                                                                                                           |
| ------------ | ------------------------------------------------------------------------------------------------------------ |
| 系统几乎无响应但内核活着 | `echo f` 触发 OOM，`echo w` 看 D 进程，见 [OOM 分析](0320_Linux_Perf_OOM.md)、[进程状态 D 与 Z](0560_Tools_Process_State.md) |
| 疑似内核死锁       | `echo l`、`echo t`，见 [死锁与卡死排查](0352_Linux_Debug_Deadlock.md)                                                  |
| 需要内存转储       | `echo c` + [kdump 与 crash](0351_Linux_Debug_kdump.md)                                                        |
| 优雅重启卡死的服务器   | REISUB                                                                                                       |

## 注意

  - 安全考虑：本地有物理访问者可用，生产服务器可限制为只允许 sync/重启（`176`）。
  - 部分键盘/笔记本需要 `Fn`；SysRq 键即 PrtSc。
  - 内核完全冻结（中断关闭）时 SysRq 无效，需要硬件复位或 NMI watchdog，见 [watchdog
    与软死锁检测](0727_Linux_Kernel_Watchdog.md)。

## Reference

  - [内核文档 sysrq](https://docs.kernel.org/admin-guide/sysrq.html)
