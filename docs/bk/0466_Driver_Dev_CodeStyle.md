-----

| Title     | Driver Dev CodeStyle                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:38Z`                               |
| Updated @ | `2026-11-30T03:38:38Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/466) |

-----

# 代码风格 checkpatch

向 Linux
内核提交代码，第一道门槛是**编码风格**：内核有一份明确的风格文档（`Documentation/process/coding-style.rst`），并提供自动检查工具
**`checkpatch.pl`**。风格不合规的补丁常常**连内容都不会被审阅**就被要求重发。养成"写完即检查"的习惯，能节省大量往返。后续流程见
[git 与补丁](0467_Driver_Dev_Patch.md)、[邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。

## 核心规则

| 规则   | 内核约定                                                                             |
| ---- | -------------------------------------------------------------------------------- |
| 缩进   | **Tab（宽度 8）**，不用空格；不是 4 空格                                                       |
| 行宽   | 建议 ≤ **80 列**（`checkpatch` 现为 100 的 warning）；**不要拆开用户可见字符串**（便于 grep）            |
| 大括号  | 函数的 `{` 另起一行；`if/for/while/switch` 的 `{` 与关键字同行；`else` 与 `}` 同行                  |
| 单语句  | 单条语句的 `if` 可省略大括号，但**一个分支用了大括号则所有分支都用**                                          |
| 空格   | 关键字后加空格（`if (x)`、`for (;;)`），函数调用不加（`foo(x)`）；二元运算符两侧加空格；指针 `*` 贴着变量名（`char *p`） |
| 命名   | 小写 + 下划线（`my_device_init`）；全局名要有子系统前缀；**不用驼峰、不用匈牙利命名**；宏与常量大写                    |
| 函数   | 短小，只做一件事（局部变量 ≤ 5\~10 个）；**一个屏幕能看完**                                             |
| 注释   | 说**为什么**而非做什么；多行注释 `/* ... */`，`//` 只用于单行；公开 API 用 kernel-doc `/** */`           |
| 内联   | 不要给大函数加 `inline`；让编译器决定                                                          |
| 类型   | 用内核类型 `u8/u16/u32/u64`（内核内部）、`__u32`（UAPI）；不要自定义 `typedef` 结构体                   |
| 返回值  | 成功 0，失败负 errno；`bool` 函数名读起来像谓词（`is_ready()`）                                    |
| 错误处理 | 使用集中的 `goto` 清理（`goto err_free;`）而不是层层嵌套                                         |
| 条件编译 | 避免在 `.c` 里散布 `#ifdef`，放到头文件用空 stub                                               |
| 宏    | 多语句宏用 `do { ... } while (0)`；参数加括号；避免副作用；优先用 `static inline`                     |

表中缩进用 **Tab 8** 是内核最明显的特征：深层嵌套（超过 3
层）会让代码向右溢出，是内核有意的"设计压力"——促使你重构而不是写深嵌套。

## 示例对比

``` c
/* 不合规 */
int MyFunc(int x){
    if(x>0){
        for(int i=0;i<x;i++){ doSomething(i); }
    }
    else return -1;
    return 0;
}

/* 合规 */
int my_func(int x)
{
    int i;

    if (x <= 0)
        return -EINVAL;

    for (i = 0; i < x; i++)
        do_something(i);

    return 0;
}
```

错误处理惯用法：

``` c
static int my_probe(struct platform_device *pdev)
{
    struct my_dev *d;
    int ret;

    d = kzalloc(sizeof(*d), GFP_KERNEL);          /* sizeof(*d) 而不是 sizeof(struct my_dev) */
    if (!d)
        return -ENOMEM;

    d->base = ioremap(...);
    if (!d->base) {
        ret = -ENOMEM;
        goto err_free;
    }

    ret = request_irq(...);
    if (ret)
        goto err_unmap;

    return 0;

err_unmap:
    iounmap(d->base);
err_free:
    kfree(d);
    return ret;
}
```

关键习惯：`sizeof(*ptr)`、`kzalloc` 代替 `kmalloc+memset`、**反序清理标签**、尽早返回减少嵌套。

## checkpatch.pl

内核树里的 `scripts/checkpatch.pl` 检查补丁的**风格、常见错误、提交信息格式**：

``` bash
# 检查补丁文件
./scripts/checkpatch.pl 0001-mydrv-add-foo.patch
# 检查最近一次提交
./scripts/checkpatch.pl -g HEAD
./scripts/checkpatch.pl -g HEAD~3..HEAD          # 最近 3 个
# 检查源文件（而不是补丁）
./scripts/checkpatch.pl --file --no-tree drivers/misc/mydrv.c
# 更严格，附带建议修复（会修改文件，谨慎）
./scripts/checkpatch.pl --strict --fix-inplace --file mydrv.c
./scripts/checkpatch.pl --strict -g HEAD
# 只看某类问题
./scripts/checkpatch.pl --types=LONG_LINE,SPACING ... 
```

输出分三级：

| 级别                  | 含义                                      | 处理          |
| ------------------- | --------------------------------------- | ----------- |
| `ERROR`             | 明确违规（缩进用空格、缺少 `Signed-off-by`、括号）       | **必须修复**    |
| `WARNING`           | 很可能有问题（行过长、`printk` 无级别、未知 `Fixes:` 格式） | 通常修复，有理由可保留 |
| `CHECK`（`--strict`） | 偏好性建议（对齐、括号）                            | 视子系统习惯      |

``` text
WARNING: line length of 105 exceeds 100 columns
#42: FILE: drivers/misc/mydrv.c:42:
ERROR: code indent should use tabs where possible
WARNING: Missing or malformed SPDX-License-Identifier tag in line 1
WARNING: Prefer 'unsigned int' to bare use of 'unsigned'
CHECK: Alignment should match open parenthesis
total: 1 errors, 2 warnings, 1 checks, 85 lines checked
```

**目标：`total: 0 errors, 0 warnings`**（`CHECK` 视情况）。注意：checkpatch
是**启发式**工具，会有误报；子系统维护者偏好优先于它，但需在提交说明里解释偏离的原因。

## 其他必备检查

| 工具                                   | 作用                                                                                                         |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| `scripts/get_maintainer.pl`          | 找出该补丁应发给谁（维护者、邮件列表），见 [邮件列表与 send-email](0468_Driver_Dev_Mailing.md)                                       |
| `make C=1`（`C=2`）                    | 用 **sparse** 做静态检查（`__user`、锁平衡、字节序注解），见 [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md) |
| `make W=1` / `W=12`                  | 额外编译警告，新代码要保持无警告                                                                                           |
| `scripts/coccicheck`                 | **Coccinelle** 语义补丁：检测并修复 API 误用                                                                           |
| `make dt_binding_check`              | 校验设备树绑定 YAML，见 [设备树](0439_Driver_Model_DeviceTree.md)                                                      |
| `make htmldocs`                      | 检查 kernel-doc 注释                                                                                           |
| `scripts/kernel-doc -none file.c`    | 检查 kernel-doc 格式                                                                                           |
| clang-format（`.clang-format` 内核树根目录） | 自动格式化：`clang-format -i file.c`（只作参考，不要整文件重排）                                                               |
| `clang-tidy`/`smatch`/`cppcheck`     | 其他静态分析                                                                                                     |

``` bash
make W=1 C=1 drivers/misc/mydrv.o 2>&1 | head -40
make coccicheck MODE=report M=drivers/misc/
```

## kernel-doc 注释

``` c
/**
 * my_read_reg() - read a device register
 * @dev: the device
 * @reg: register offset
 * @val: filled with the register value on success
 *
 * Context: May sleep.
 * Return: 0 on success, negative errno on failure.
 */
int my_read_reg(struct my_dev *dev, u32 reg, u32 *val);
```

格式：`函数名() - 一句话描述`，参数 `@name:`，`Context:`（可否睡眠）、`Return:` 说明返回值。

## 常见问题

1.  **到底 80 还是 100 列**：新代码尽量 ≤ 80；确实影响可读性时到 100 可接受；字符串不拆分。
2.  **checkpatch 报 `Prefer ... over ...`**：是用法建议（如
    `kzalloc`、`sizeof(*p)`、`pr_info`）。
3.  **能不能用 clang-format 整个文件**：不要，会产生巨大的无关 diff，审阅者会拒绝。
4.  **修复风格的补丁**：对已有代码做纯风格改动一般不被欢迎（制造冲突），除非 `drivers/staging`（新手练手区）。
5.  **许可证头**：第一行写 `// SPDX-License-Identifier: GPL-2.0`，见
    [开源许可证](0193_Linux_License_GPL.md)。
6.  **在非内核项目**：许多项目借用该风格，可使用 `.editorconfig` 与 `clang-format` 配置。

## 相关文章

  - [git 与补丁](0467_Driver_Dev_Patch.md)
  - [邮件列表与 send-email](0468_Driver_Dev_Mailing.md)
  - [kselftest](0469_Driver_Dev_kselftest.md)
  - [最小内核模块](0424_Driver_Module_Hello.md)
