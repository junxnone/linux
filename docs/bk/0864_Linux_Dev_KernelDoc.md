-----

| Title     | Linux Dev KernelDoc                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:15Z`                               |
| Updated @ | `2026-12-06T04:39:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/864) |

-----

# kernel-doc 文档

**kernel-doc** 是内核的**源码内文档注释格式 +
提取工具**：在函数、结构体、枚举上方用特定格式的注释描述，`scripts/kernel-doc`
提取后由 **Sphinx** 生成 HTML/PDF（docs.kernel.org）。写好 kernel-doc 是向上游提交驱动/API
的要求之一。阅读文档见 [内核文档阅读方法](0702_Linux_Kernel_ReadDocs.md)。

## 注释格式

``` c
/**
 * mydrv_read_reg - 读取设备寄存器
 * @dev: 设备指针
 * @reg: 寄存器偏移
 * @val: 返回读取的值（输出）
 *
 * 从设备读取一个 32 位寄存器。调用者必须持有 @dev->lock。
 * 该函数可能睡眠。
 *
 * Context: 进程上下文，可能睡眠。
 * Return: 成功返回 0，失败返回负的 errno（如 %-EIO）。
 */
int mydrv_read_reg(struct mydrv *dev, u32 reg, u32 *val);

/**
 * struct mydrv_config - 驱动配置
 * @clk_rate: 时钟频率，单位 Hz
 * @mode: 工作模式，见 &enum mydrv_mode
 * @flags: 标志位 %MYDRV_FLAG_*
 */
struct mydrv_config { u32 clk_rate; enum mydrv_mode mode; unsigned long flags; };

/**
 * enum mydrv_mode - 工作模式
 * @MYDRV_MODE_IDLE: 空闲
 * @MYDRV_MODE_ACTIVE: 活动
 */
```

## 语法要点

| 元素           | 写法                                               |
| ------------ | ------------------------------------------------ |
| 起始           | `/**` 开头的块注释，紧邻被描述对象                             |
| 标题行          | `name - 简短描述`（一行）                                |
| 参数           | `@param: 说明`（结构体成员同理，**每个参数都要写**，否则警告）           |
| 返回值          | `Return:` 段                                      |
| 上下文          | `Context:` 段：能否睡眠、需要的锁                           |
| 引用           | `%CONSTANT`、`&struct_name`、`@param`、`function()` |
| 章节           | `Description:`、`Note:`、`Example:` 等；`DOC:` 自由段落  |
| 枚举/宏/typedef | `enum`、`typedef`、宏 `#define` 同样可文档化              |
| 可变参数         | `@...: 说明`                                       |
| 私有成员         | `/* private: */` ... `/* public: */` 隐藏结构体内部成员   |

## 检查与生成

``` bash
scripts/kernel-doc -none drivers/foo/foo.c                 # 检查格式，输出缺失的参数说明
scripts/kernel-doc -man file.c                              # 生成 man 页
scripts/kernel-doc -rst -function mydrv_read_reg file.c     # 输出 reStructuredText
make W=1 drivers/foo/foo.o                                  # 编译警告里包含 kernel-doc 检查
make htmldocs                                               # 完整构建文档（需 sphinx）
make SPHINXDIRS=driver-api htmldocs                         # 只构建某目录
make refcheckdocs                                           # 检查文档中的文件引用是否有效
```

## 把函数文档接入 Sphinx

在 `Documentation/driver-api/mydrv.rst` 中：

``` rst
My Driver
=========

.. kernel-doc:: drivers/foo/mydrv.c
   :export:

.. kernel-doc:: include/linux/mydrv.h
   :internal:

.. kernel-doc:: drivers/foo/mydrv.c
   :doc: Theory of operation
```

| 选项              | 说明                                 |
| --------------- | ---------------------------------- |
| `:export:`      | 仅文档化 `EXPORT_SYMBOL` 导出的符号（公共 API） |
| `:internal:`    | 只文档化未导出的内部符号                       |
| `:identifiers:` | 指定符号列表                             |
| `:doc:`         | 引用 `DOC:` 段                        |

``` mermaid
flowchart LR
    A["源码 中的 kernel-doc 注释"] --> B["scripts/kernel-doc 解析 输出 reST"]
    B --> C["Sphinx 汇总 Documentation 下的 .rst"]
    C --> D["HTML PDF docs.kernel.org"]
    A --> E["W=1 编译 与 checkpatch 提示 缺失 文档"]
```

图中：文档与代码**在同一文件**，减少脱节；提交补丁时 CI/维护者会检查警告。

## 写作建议

  - 面向**使用者**：说明**做什么、前置条件、返回值、能否睡眠、锁**，而不是复述代码。
  - 对公共 API（`EXPORT_SYMBOL`）与结构体字段必写；内部 static 函数可简略。
  - 用 `Context:` 帮助其他开发者避免在原子上下文调用，对应 [内核内存分配
    API](0803_Linux_Driver_KernelAlloc.md) 的 GFP 规则。
  - 在补丁中同步更新文档与 `Documentation/ABI/`（sysfs 属性）、设备树绑定 YAML，见 [内核 API
    稳定性与兼容](0802_Driver_Dev_APIStability.md)。
  - 提交前：`scripts/checkpatch.pl --strict`，见 [代码风格
    checkpatch](0466_Driver_Dev_CodeStyle.md)。

## 相关

内核文档目录 `Documentation/`、设备树绑定 `devicetree/bindings/*.yaml`（用 `make
dt_binding_check`）、man-pages；用户态项目对应 Doxygen（C）、rustdoc（Rust for Linux 的
`///` 文档，见 [Rust for Linux](0470_Driver_Dev_Rust.md)）。

## Reference

  - [内核文档 kernel-doc
    语法](https://docs.kernel.org/doc-guide/kernel-doc.html)
