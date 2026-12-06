-----

| Title     | Linux Dev KUnit                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:29Z`                               |
| Updated @ | `2026-12-06T04:39:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/866) |

-----

# KUnit

**KUnit** 是内核**内置的单元测试框架**（5.5+）：测试代码与被测代码一起编译，作为内核模块或内置运行，**输出 TAP
格式结果**；可在 **UML（User-Mode Linux）** 中**几秒内**无需虚拟机地运行，也可在
QEMU/真机上运行。适合测试**纯逻辑**函数（数据结构、算法、解析器、驱动中的纯函数部分）。

## 示例

``` c
// drivers/foo/foo_test.c
#include <kunit/test.h>
#include "foo.h"

static void foo_add_test_basic(struct kunit *test) {
    KUNIT_EXPECT_EQ(test, 3, foo_add(1, 2));              // 失败继续
    KUNIT_ASSERT_EQ(test, 0, foo_add(0, 0));              // 失败立即终止本用例
    KUNIT_EXPECT_NE(test, 5, foo_add(1, 2));
    KUNIT_EXPECT_STREQ(test, "ok", foo_name());
    KUNIT_EXPECT_NULL(test, foo_lookup("nope"));
    KUNIT_EXPECT_MEMEQ(test, a, b, len);
}
static int foo_test_init(struct kunit *test) { test->priv = kunit_kzalloc(test, sizeof(struct foo), GFP_KERNEL); return 0; }  // 每个用例前
static void foo_test_exit(struct kunit *test) { /* 清理（kunit_kzalloc 自动释放） */ }

static struct kunit_case foo_test_cases[] = {
    KUNIT_CASE(foo_add_test_basic),
    KUNIT_CASE_PARAM(foo_param_test, foo_gen_params),     // 参数化测试
    {}
};
static struct kunit_suite foo_test_suite = { .name = "foo", .init = foo_test_init, .exit = foo_test_exit, .test_cases = foo_test_cases };
kunit_test_suite(foo_test_suite);
MODULE_LICENSE("GPL");
```

``` make
# Kconfig
config FOO_KUNIT_TEST
    tristate "KUnit tests for foo" if !KUNIT_ALL_TESTS
    depends on KUNIT
    default KUNIT_ALL_TESTS
# Makefile
obj-$(CONFIG_FOO_KUNIT_TEST) += foo_test.o
```

## 运行

``` bash
# 用 kunit.py 在 UML 中运行（最快）
./tools/testing/kunit/kunit.py run --kunitconfig=drivers/foo/.kunitconfig
./tools/testing/kunit/kunit.py run 'foo*'                          # 按套件名过滤
./tools/testing/kunit/kunit.py run --arch=x86_64 --raw_output      # 在 QEMU（无 UML）运行
./tools/testing/kunit/kunit.py run --kconfig_add CONFIG_KASAN=y --arch=x86_64    # 带 KASAN
```

`.kunitconfig` 文件只需列出要启用的配置：

``` text
CONFIG_KUNIT=y
CONFIG_FOO_KUNIT_TEST=y
```

在真机或 QEMU 中作为模块运行：`insmod foo_test.ko`，结果出现在 `dmesg` 与
`/sys/kernel/debug/kunit/foo/results`（需 `CONFIG_KUNIT_DEBUGFS`）。

## 输出（TAP）

``` text
KTAP version 1
1..1
    KTAP version 1
    # Subtest: foo
    1..2
    ok 1 foo_add_test_basic
    not ok 2 foo_param_test
# foo: pass:1 fail:1 skip:0 total:2
```

## 断言与特性

| 宏                                                                                 | 说明                                                                         |
| --------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `KUNIT_EXPECT_*`（`EQ/NE/LT/GT/TRUE/FALSE/NULL/NOT_NULL/ERR_PTR_EQ/STREQ/MEMEQ`）   | 失败**记录并继续**                                                                |
| `KUNIT_ASSERT_*`                                                                  | 失败**立即中止**当前用例                                                             |
| `kunit_kzalloc`/`kunit_kmalloc`                                                   | **资源托管**，测试结束自动释放（类似 devres）                                               |
| `kunit_skip(test, ...)`                                                           | 跳过用例                                                                       |
| **函数打桩（static stub / `KUNIT_STATIC_STUB_REDIRECT`）、`kunit_activate_static_stub`** | 替换被测代码依赖的函数                                                                |
| **fake 设备**（`kunit_device_register`）                                              | 创建伪设备以测试 devm 等                                                            |
| 异常测试                                                                              | `KUNIT_EXPECT_KASAN_FAIL`、`KUNIT_EXPECT_...` 预期的 WARN（`kunit_warn_assert`） |

## 与其它测试对比

| 方式                                       | 适用                                                                      |
| ---------------------------------------- | ----------------------------------------------------------------------- |
| **KUnit**                                | 内核内**白盒单元测试**，快（UML 秒级），测试**函数/模块内部**                                   |
| **kselftest**（`tools/testing/selftests`） | 用户态程序测试**内核接口**（系统调用、sysfs），见 [kselftest](0469_Driver_Dev_kselftest.md) |
| LTP                                      | 用户态黑盒大测试集                                                               |
| syzkaller                                | 模糊测试，见 [syzkaller 模糊测试](0861_Linux_Debug_Syzkaller.md)                  |
| KernelCI                                 | 在多硬件上运行测试，见 KernelCI 与 0-day                                            |
| `CONFIG_*_SELFTEST`（旧式内置自测）              | 逐步迁移到 KUnit                                                             |

## 适用与技巧

1.  **把可测的纯逻辑从硬件访问中拆出来**（解析器、状态机、算法），驱动里硬件依赖用
    [regmap](0816_Linux_Driver_Regmap.md) 的 `regmap_init_ram` 或打桩替换。
2.  测试放在 `_test.c`，`MODULE_IMPORT_NS(EXPORTED_FOR_KUNIT_TESTING)`
    使用内部符号（`VISIBLE_IF_KUNIT`、`EXPORT_SYMBOL_IF_KUNIT`）。
3.  CI 中用 `kunit.py` + KASAN/UBSAN 运行，见 [KASAN 与
    lockdep](0465_Driver_Debug_KASAN.md)。
4.  参数化测试覆盖边界值，`KUNIT_ARRAY_PARAM`。
5.  UML 无法测试需要真实硬件/特定架构的代码，这类用 QEMU 或 kselftest。

## Reference

  - [内核文档 KUnit](https://docs.kernel.org/dev-tools/kunit/index.html)
