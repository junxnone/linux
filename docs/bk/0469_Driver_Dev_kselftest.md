-----

| Title     | Driver Dev kselftest                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:54Z`                               |
| Updated @ | `2026-11-30T03:38:54Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/469) |

-----

# kselftest

**kselftest** 是内核源码树自带的**自测试套件**，位于
`tools/testing/selftests/`：按子系统组织的小程序/脚本，用来验证系统调用、内存管理、网络、cgroup、BPF、KVM
等功能是否正确。它的目标是**让开发者与 CI 轻松验证内核行为，并为每个补丁附带回归测试**。测试结果采用 **TAP**
格式，便于工具汇总。风格与补丁流程见 [git
与补丁](0467_Driver_Dev_Patch.md)，内存检测器见 [KASAN 与
lockdep](0465_Driver_Debug_KASAN.md)。

## 与其他测试的关系

| 套件                          | 层次                | 说明                                    |
| --------------------------- | ----------------- | ------------------------------------- |
| **kselftest**               | 用户态程序 + 内核（需运行内核） | 测试内核的**用户可见行为**（系统调用、sysfs、ioctl），最常用 |
| **KUnit**                   | 内核内单元测试           | 在内核里直接测函数（无需用户态），可在 UML/QEMU 快速运行     |
| **LTP**（Linux Test Project） | 用户态大型回归套件         | 外部项目，覆盖面广                             |
| **syzkaller**               | 模糊测试（fuzzing）     | 自动生成系统调用序列发现崩溃，常配合 KASAN              |
| **0-day / KernelCI / LKFT** | 持续集成服务            | 对每个邮件列表补丁/分支自动构建与测试                   |
| **fstests（xfstests）**       | 文件系统              | 文件系统专用                                |
| **perf/kselftest `bpf`**    | BPF               | `tools/testing/selftests/bpf` 极其庞大    |

表中 kselftest 的定位是"内核发布者/开发者随手可跑的验收测试"；补丁修复了 bug，最好**同时提供一个 kselftest
复现并验证**。

## 运行

``` bash
cd linux                                       # 内核源码树
make -C tools/testing/selftests TARGETS=timers run_tests        # 构建并运行 timers 测试
make -C tools/testing/selftests TARGETS="net cgroup" run_tests  # 多个目标
make -C tools/testing/selftests                                  # 全部构建（很慢，且需要依赖）
make -C tools/testing/selftests -j$(nproc) TARGETS=mm
make -C tools/testing/selftests TARGETS=mm install INSTALL_PATH=/tmp/kst    # 安装为可拷贝到目标机的包
/tmp/kst/run_kselftest.sh                       # 在目标机（如开发板/虚拟机）运行
/tmp/kst/run_kselftest.sh -c mm                 # 只运行 mm 集合
/tmp/kst/run_kselftest.sh -l                    # 列出测试
make -C tools/testing/selftests TARGETS=mm run_tests KSFT_TAP_LEVEL=1
```

测试可能需要 **root**、特定内核配置（每个目标目录有 `config` 文件，列出所需 `CONFIG_*`）：

``` bash
cat tools/testing/selftests/cgroup/config      # 需要的内核选项
./scripts/kconfig/merge_config.sh .config tools/testing/selftests/cgroup/config
make olddefconfig
```

`tools/testing/selftests/`
下常见目录：`breakpoints`、`cgroup`、`filesystems`、`futex`、`kvm`、`mm`、`net`、`netfilter`、`seccomp`、`timers`、`bpf`、`ftrace`、`kexec`、`ptrace`、`rtc`、`tc-testing`、`vm`、`x86`
等，对应
[cgroup](0412_Linux_Kernel_Container_cgroupv2.md)、[seccomp](0366_Linux_Kernel_seccomp.md)、[netfilter](0400_Linux_Kernel_Network_netfilter.md)、[futex](0369_Linux_Kernel_Futex.md)
等主题。

## 输出（TAP）

``` text
TAP version 13
1..3
# selftests: timers: nanosleep
ok 1 selftests: timers: nanosleep
# selftests: timers: posix_timers
not ok 2 selftests: timers: posix_timers # exit=1
# selftests: timers: skew_consistency
ok 3 selftests: timers: skew_consistency # SKIP
```

| 结果        | 含义                     |
| --------- | ---------------------- |
| `ok`      | 通过                     |
| `not ok`  | 失败                     |
| `# SKIP`  | 因条件不满足跳过（缺少内核配置/权限/硬件） |
| `# XFAIL` | 预期失败                   |

退出码约定：`KSFT_PASS=0`、`KSFT_FAIL=1`、`KSFT_XFAIL=2`、`KSFT_XPASS=3`、`KSFT_SKIP=4`。

## 编写一个 kselftest

目录结构：

``` text
tools/testing/selftests/mydrv/
├── Makefile
├── config               # 需要的内核选项
├── mydrv_test.c         # 或 shell 脚本
└── settings             # 可选：timeout=120
```

Makefile：

``` make
# SPDX-License-Identifier: GPL-2.0
TEST_GEN_PROGS := mydrv_test        # 编译得到的程序
TEST_PROGS := mydrv_run.sh          # 直接运行的脚本
CFLAGS += -O2 -Wall
include ../lib.mk
```

测试程序使用 **kselftest 的 harness（`kselftest_harness.h`）**，类似常见的单元测试框架：

``` c
// SPDX-License-Identifier: GPL-2.0
#include <fcntl.h>
#include <errno.h>
#include <unistd.h>
#include "../kselftest_harness.h"

FIXTURE(mydev) {
    int fd;
};

FIXTURE_SETUP(mydev)
{
    self->fd = open("/dev/mydev", O_RDWR);
    if (self->fd < 0 && errno == ENOENT)
        SKIP(return, "mydev not present");        // 缺少设备时跳过
    ASSERT_GE(self->fd, 0);
}

FIXTURE_TEARDOWN(mydev)
{
    close(self->fd);
}

TEST_F(mydev, write_read_roundtrip)
{
    char out[8] = "hello", in[8] = {0};

    ASSERT_EQ(write(self->fd, out, 6), 6);
    ASSERT_EQ(lseek(self->fd, 0, SEEK_SET), 0);
    ASSERT_EQ(read(self->fd, in, 6), 6);
    EXPECT_STREQ(in, "hello");
}

TEST_F(mydev, invalid_ioctl)
{
    EXPECT_EQ(ioctl(self->fd, 0xdeadbeef), -1);
    EXPECT_EQ(errno, ENOTTY);                       // 对应 ioctl 文章：未知命令返回 ENOTTY
}

TEST_HARNESS_MAIN
```

| 宏                                            | 含义                                                                      |
| -------------------------------------------- | ----------------------------------------------------------------------- |
| `TEST(name)` / `TEST_F(fixture, name)`       | 无 / 有夹具的测试用例                                                            |
| `FIXTURE`/`FIXTURE_SETUP`/`FIXTURE_TEARDOWN` | 夹具与前后置                                                                  |
| `ASSERT_*`（失败则终止用例）/ `EXPECT_*`（失败继续）        | 断言                                                                      |
| `SKIP(statement, fmt, ...)`                  | 跳过                                                                      |
| `FIXTURE_VARIANT`                            | 参数化变体                                                                   |
| `ksft_*` 函数族                                 | 另一种较轻的风格（`ksft_print_header()`、`ksft_test_result_pass()`、`ksft_exit()`） |

shell 脚本测试要 `source ../kselftest/ktap_helpers.sh` 并使用返回码约定。

## KUnit：内核内的单元测试

``` bash
# 使用 UML（User Mode Linux）快速运行，无需 QEMU
./tools/testing/kunit/kunit.py run                              # 构建并运行全部 KUnit
./tools/testing/kunit/kunit.py run --kunitconfig=drivers/misc/ 'mydrv*'
./tools/testing/kunit/kunit.py run --arch=x86_64 --qemu_args='-enable-kvm'      # 用 QEMU
```

``` c
#include <kunit/test.h>
static void parse_rate_test(struct kunit *test)
{
    KUNIT_EXPECT_EQ(test, my_parse_rate("9600"), 9600);
    KUNIT_EXPECT_EQ(test, my_parse_rate("abc"), -EINVAL);
}
static struct kunit_case my_cases[] = { KUNIT_CASE(parse_rate_test), {} };
static struct kunit_suite my_suite = { .name = "mydrv", .test_cases = my_cases };
kunit_test_suite(my_suite);
```

KUnit 适合**纯逻辑函数**（解析、算法、数据结构）；kselftest 适合**需要真实用户态接口或硬件**的场景。

## 结合 QEMU 与 CI

``` bash
# 用 virtme-ng 在当前内核树的虚拟机中运行 selftest
vng --build ; vng -- make -C tools/testing/selftests TARGETS=cgroup run_tests
# 自己的 qemu：见 QEMU 调试内核（ 用 initramfs 把 selftests 安装包带进去 ）
```

CI（GitHub Actions、KernelCI）通常：构建内核 + `make kselftest-install` → QEMU 启动
→ 运行 `run_kselftest.sh` → 解析 TAP 汇总，见 [QEMU
调试内核](0464_Driver_Debug_QEMU.md)。

## 常见问题

1.  **大量测试 SKIP**：缺内核配置（对照目录下 `config`）、缺 root 权限、缺依赖库；先合并 `config`
    重新编译内核。
2.  **运行 `run_tests` 把机器搞崩溃**：部分测试（`kvm`、`bpf`、`mm`
    压力）较激进，**不要在生产机上跑**，使用虚拟机。
3.  **测试超时**：默认每个测试 45 秒，`settings` 文件设置 `timeout=`。
4.  **想为 bug 修复补测试**：补丁同一系列里加 `selftests/` 下的测试，并在提交说明说明复现步骤，见 [git
    与补丁](0467_Driver_Dev_Patch.md)。
5.  **在 ARM 板上用**：`make TARGETS=xxx install` 后 scp 整个包，目标机只需 shell 与基本库。
6.  **和 LTP 如何选**：kselftest 紧贴内核开发、随内核发布；LTP 覆盖面广、独立发布，两者互补。

## 相关文章

  - [git 与补丁](0467_Driver_Dev_Patch.md)
  - [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)
  - [QEMU 调试内核](0464_Driver_Debug_QEMU.md)
  - [代码风格 checkpatch](0466_Driver_Dev_CodeStyle.md)
