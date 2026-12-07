-----

| Title     | Linux Debug Syzkaller                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:35:08Z`                               |
| Updated @ | `2026-12-07T03:43:28Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/861) |

-----

# syzkaller 模糊测试

**syzkaller** 是 Google
开发的**覆盖率引导的内核模糊测试器（fuzzer）**：自动生成**系统调用序列**喂给内核，借助
**KCOV 覆盖率**反馈演化输入，配合 **KASAN/KCSAN/KMSAN/lockdep**
等检测器发现**崩溃、内存错误、死锁、数据竞争**。已发现数千个内核漏洞，**syzbot**
持续运行并向社区提交报告。

## 架构

``` mermaid
flowchart TD
    A["syz-manager 主机 管理 语料库 覆盖率 崩溃分类"] --> B["启动 虚拟机 QEMU 或 GCE 或 真机"]
    B --> C["syz-fuzzer 与 syz-executor 在目标内核中 执行 系统调用程序"]
    C -->|KCOV 覆盖率 崩溃日志| A
    A --> D["变异 语料库 优先 保留 带来新覆盖的程序"]
    A --> E["崩溃 最小化 复现程序 syz-repro C 复现代码 报告"]
```

图中：管理器在**虚拟机**里反复执行随机系统调用程序，**新覆盖的程序保留到语料库并继续变异**；一旦内核崩溃（oops/KASAN/WARN），自动**最小化并生成
C 复现程序**。

## 关键技术

| 技术                  | 说明                                                                                                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **syzlang**         | 系统调用描述语言（`sys/linux/*.txt`），描述参数类型、资源依赖（如 `fd` 来自 `open`），使生成的调用序列**语义合理**                                                                                              |
| **KCOV**            | `CONFIG_KCOV=y`，导出每个任务**执行的基本块覆盖**（`/sys/kernel/debug/kcov`），反馈引导                                                                                                       |
| 检测器                 | KASAN（越界/UAF）、KMSAN、KCSAN（见 [KCSAN 数据竞争检测](0859_Linux_Debug_KCSAN.md)）、lockdep、`WARN`/`BUG`、`panic_on_warn`、`hung task`，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md) |
| 故障注入                | `fail-nth` 遍历失败路径，见 [故障注入 fault injection](0860_Linux_Debug_FaultInject.md)                                                                                             |
| 远程覆盖（`kcov remote`） | 覆盖 USB、网络软中断、后台线程的代码                                                                                                                                                    |
| 外设/网络/USB 模糊        | 通过 `usbip`/`vhci`、`netdevsim`、`/dev/vhost`、`/dev/uhid` 等虚拟设备触达驱动                                                                                                        |

## 使用（简要）

``` bash
git clone https://github.com/google/syzkaller && cd syzkaller && make
# 1 准备带调试选项的内核：CONFIG_KCOV=y CONFIG_KASAN=y CONFIG_DEBUG_INFO_DWARF4=y CONFIG_PROVE_LOCKING=y CONFIG_DEBUG_KMEMLEAK ... 
# 2 准备根文件系统镜像（tools/create-image.sh 或 debootstrap）并配置 ssh
# 3 配置 my.cfg
cat > my.cfg <<'EOF'
{ "target": "linux/amd64", "http": "127.0.0.1:56741", "workdir": "./workdir",
  "kernel_obj": "/path/linux", "image": "/path/stretch.img", "sshkey": "/path/stretch.id_rsa",
  "syzkaller": "/path/syzkaller", "procs": 8, "type": "qemu",
  "vm": { "count": 4, "kernel": "/path/linux/arch/x86/boot/bzImage", "cpu": 2, "mem": 2048 } }
EOF
./bin/syz-manager -config=my.cfg                     # 浏览器打开 http://127.0.0.1:56741 看覆盖率、崩溃
```

Web 界面显示：执行次数、覆盖率、语料库大小、**崩溃列表**（含复现程序与最小化日志）。

## 分析一个崩溃

1.  查看 **report**（KASAN/oops），符号化栈（`scripts/decode_stacktrace.sh`，见 [内核
    oops 速读](0690_Linux_Debug_OopsRead.md)）。
2.  获得 **C 复现程序**（`repro.c`）：编译运行验证。
3.  定位源码、找到根因；对应 **KASAN
    类型**（slab-out-of-bounds、use-after-free、double-free）。
4.  写修复补丁，带 `Reported-by: syzbot+...@syzkaller.appspotmail.com` 与 `#syz
    fix:` 标签，见 [第一个内核补丁](0869_Linux_Dev_FirstPatch.md)。
5.  用 `git bisect` 找到引入提交，决定 `Fixes:` 与稳定版回移，见
    [稳定版回移流程](0868_Linux_Dev_StableBackport.md)。

## syzbot（社区自动化）

  - 站点 `syzkaller.appspot.com`：持续对各内核树模糊测试，邮件列表自动报告漏洞，每个 bug
    有**测试请求功能**：给 syzbot 发邮件 `#syz test: <git-repo>
    <branch>` 带补丁，让它**验证修复**。
  - 修复后 `#syz fix: subsystem: commit title` 关联提交，bug 自动关闭。
  - 对开发者的价值：**随时有最新漏洞列表**，且可以复现。

## 适用与局限

| 优势                                   | 局限                          |
| ------------------------------------ | --------------------------- |
| 发现**深层状态机/竞争/资源生命周期**漏洞，人工难想到        | 依赖**系统调用描述**，对复杂协议（需握手）覆盖有限 |
| 自动化、可水平扩展                            | 需要大量 CPU 时间（天-周）            |
| 与 KASAN/KCSAN 组合强                    | 部分驱动需要真实硬件（虚拟设备覆盖有限）        |
| 产出可复现的最小程序                           | 发现的 bug 需要人工分析和修复           |
| 对网络协议栈、文件系统、USB、vhost、io\_uring 特别有效 | 非内存安全类的逻辑错误难发现              |

## 对自己驱动做模糊测试

  - 为驱动**编写 syzlang 描述**（`ioctl` 命令、结构体）加入 syzkaller。
  - 使用虚拟设备/模拟器驱动（QEMU 自定义设备、`vkms`、`netdevsim`、`dummy_hcd`）。
  - 本地运行小规模 syzkaller 或使用 **AFL++ / libFuzzer**（用户态接口）、**kAFL**（虚拟化辅助）。
  - 配合 [KUnit](0866_Linux_Dev_KUnit.md) 做针对性单元测试。

## Reference

  - [syzkaller](https://github.com/google/syzkaller)
  - [syzbot dashboard](https://syzkaller.appspot.com/)
