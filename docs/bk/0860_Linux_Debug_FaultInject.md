-----

| Title     | Linux Debug FaultInject                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:35:01Z`                               |
| Updated @ | `2026-12-06T04:35:01Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/860) |

-----

# 故障注入 fault injection

软件的**错误处理路径**最难测试：`kmalloc` 失败、磁盘读写出错、超时，在正常环境几乎不发生，导致**错误路径上的 bug
长期潜伏**（泄漏、崩溃、死锁）。**内核故障注入框架**可以**人为让某些操作失败**，验证代码的健壮性。

## 内置注入点

| 注入器                         | 作用                                                |
| --------------------------- | ------------------------------------------------- |
| `failslab`                  | `kmalloc/kmem_cache_alloc` 随机返回 NULL              |
| `fail_page_alloc`           | 页分配失败                                             |
| `fail_make_request`         | 块设备 IO 请求失败                                       |
| `fail_function`             | **指定内核函数返回错误值**（需标注 `ALLOW_ERROR_INJECTION`）      |
| `fail_futex`                | futex 操作失败                                        |
| `fail_mmc_request`          | MMC 请求失败                                          |
| NVMe fault injection        | NVMe 命令失败（`/sys/kernel/debug/nvme*/fault_inject`） |
| 用户态 `LD_PRELOAD` / `libfiu` | 用户态函数失败注入                                         |

## 通用控制接口（debugfs）

每个注入器有一套相同属性：

``` bash
cd /sys/kernel/debug/failslab ; ls
cat probability interval times space verbose task-filter ignore-gfp-wait
echo 10 | sudo tee probability               # 10% 概率失败
echo 1  | sudo tee interval                   # 每 N 次满足条件才考虑
echo -1 | sudo tee times                      # 最多注入次数（-1 无限）
echo 1  | sudo tee verbose                    # 注入时打印日志与栈
echo 1  | sudo tee task-filter                # 只对设置了 /proc/PID/make-it-fail 的任务注入
echo 1 | sudo tee /proc/self/make-it-fail     # 让当前 shell 及子进程成为注入对象
```

``` mermaid
flowchart LR
    A["代码 调用 kmalloc"] --> B["should_fail 钩子 failslab"]
    B --> C{"probability interval times 空间 与 任务过滤"}
    C -->|命中| D["返回 NULL 模拟失败 并 可选 打印栈"]
    C -->|未命中| E["正常分配"]
    D --> F["检查 调用方 错误处理 是否正确 泄漏 崩溃"]
```

图中：每次分配先经过 `should_fail`，按概率/间隔/次数/任务过滤判定是否失败，让**错误处理分支被真实执行**。

## 示例 1：测试驱动的 kmalloc 失败处理

``` bash
sudo mount -t debugfs none /sys/kernel/debug 2>/dev/null
echo 100 | sudo tee /sys/kernel/debug/failslab/probability
echo -1  | sudo tee /sys/kernel/debug/failslab/times
echo 1   | sudo tee /sys/kernel/debug/failslab/task-filter
echo N   | sudo tee /sys/kernel/debug/failslab/ignore-gfp-wait        # 允许对可睡眠分配注入
echo 1 | sudo tee /proc/self/make-it-fail                              # 当前 shell
sudo insmod mydrv.ko ; echo "insmod exit=$?"                           # 期望：返回 -ENOMEM，不崩溃、不泄漏
echo 0 | sudo tee /proc/self/make-it-fail
echo scan | sudo tee /sys/kernel/debug/kmemleak ; sudo cat /sys/kernel/debug/kmemleak        # 配合 [kmemleak](0858_Linux_Debug_kmemleak.md)
```

## 示例 2：fail\_function 让指定函数失败

``` bash
cd /sys/kernel/debug/fail_function
echo my_dma_alloc | sudo tee inject                       # 要被注入的函数（需 ALLOW_ERROR_INJECTION，见 /sys/kernel/debug/error_injection/list）
echo -12 | sudo tee my_dma_alloc/retval                   # 返回 -ENOMEM
echo 100 | sudo tee probability ; echo -1 | sudo tee times
cat /sys/kernel/debug/error_injection/list
```

源码标注（内核函数可注入）：

``` c
int my_dma_alloc(...) { ... }
ALLOW_ERROR_INJECTION(my_dma_alloc, ERRNO);     // 可作为 errno 类注入点
```

也可用 **eBPF `bpf_override_return`**（kprobe 程序）动态注入，见 [eBPF 与
bpftrace](0347_Tools_Trace_bpftrace.md)。

## 示例 3：块设备 IO 失败

``` bash
echo 1 | sudo tee /sys/block/sdb/make-it-fail
cd /sys/kernel/debug/fail_make_request
echo 10 | sudo tee probability ; echo -1 | sudo tee times
dd if=/dev/zero of=/dev/sdb bs=1M count=100 oflag=direct        # 观察应用/文件系统对 IO 错误的处理
dmesg | tail ; echo 0 | sudo tee /sys/block/sdb/make-it-fail
```

另有 `dm-flakey`（Device Mapper）按时间周期让设备失败/丢写，常用来验证数据库/文件系统的断电与错误恢复，见
[日志与崩溃一致性](0741_Linux_Kernel_Journaling.md)：

``` bash
sudo dmsetup create flaky --table "0 $(blockdev --getsz /dev/sdb) flakey /dev/sdb 0 5 5"        # 5s 正常 / 5s 异常
```

## 与其他测试配合

| 配合                 | 目的                                                                                  |
| ------------------ | ----------------------------------------------------------------------------------- |
| **kmemleak**、KASAN | 注入失败后检测泄漏、UAF，见 [kmemleak](0858_Linux_Debug_kmemleak.md)                            |
| lockdep            | 错误路径中的锁不匹配                                                                          |
| syzkaller          | 自动化：`syzkaller` 的 `fault-injection` 模式系统性对每个系统调用的第 N 次分配注入失败（`/proc/self/fail-nth`） |
| kselftest、KUnit    | 单元与集成测试，见 KUnit                                                                     |
| LTP                | Linux Test Project                                                                  |

`/proc/self/fail-nth`：写入 N 让**该任务第 N 次**可注入点失败，结合循环 N=1,2,3…
可**遍历所有失败点**：

``` bash
for n in $(seq 1 200); do echo $n | sudo tee /proc/self/fail-nth >/dev/null; ./test_prog || true; done
```

## 注意

  - 仅在测试内核/测试机使用，注入可能使系统不稳定。
  - 日志量大（`verbose`），要控制概率与次数。
  - 驱动**必须正确处理 NULL/错误**：`probe` 失败路径、`goto err` 清理；推荐 devm，见 [devres
    托管资源](0814_Linux_Driver_devres.md)。
  - 对用户态软件，同理可用 `LD_PRELOAD` 注入 `malloc/open/write/connect` 失败，或 **Chaos
    Engineering**（`tc netem` 丢包，见 [tc 流量控制](0578_Tools_Networks_tc.md)）。

## Reference

  - [内核文档
    fault-injection](https://docs.kernel.org/fault-injection/fault-injection.html)
