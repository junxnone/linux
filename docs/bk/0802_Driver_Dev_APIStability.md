-----

| Title     | Driver Dev APIStability                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:07:53Z`                               |
| Updated @ | `2026-12-07T03:37:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/802) |

-----

# 内核 API 稳定性与兼容

Linux 内核对用户空间有**极强的兼容承诺**（"不要破坏用户空间"），但**内核内部 API
不稳定**：函数、结构体随版本变化。写树外驱动要处理**跨版本兼容**，树内驱动则由内核开发者**随
API 变更统一修改**。

## 两类接口

| 接口                                                          | 稳定性                      | 说明                                                            |
| ----------------------------------------------------------- | ------------------------ | ------------------------------------------------------------- |
| **用户空间 ABI**（系统调用、`/proc`、`/sys`、ioctl、设备节点、netlink、uevent） | **稳定，不许破坏**              | 见 `Documentation/ABI/`（stable / testing / obsolete / removed） |
| **内核内部 API**（`EXPORT_SYMBOL`、头文件、结构体）                       | **不稳定**                  | 随时可改；"stable API nonsense" 文档                                 |
| **模块 ABI（kABI，发行版）**                                        | 部分发行版（RHEL）提供有限 kABI 白名单 | 同一大版本内尽量保持，便于第三方驱动                                            |

``` mermaid
flowchart LR
    A["应用 用户空间"] -->|稳定 ABI 系统调用 sysfs ioctl| B["内核"]
    B -->|不稳定 内部 API 版本间可变| C["内核模块 驱动"]
    D["树内驱动 随内核仓库一起维护"] -.API 变更者负责修改.-> C
```

图中：用户态与内核之间是**承诺稳定**的边界；内核与驱动之间**不稳定**，所以最佳实践是**把驱动合入主线**，由 API
修改者顺手改驱动。

## 为什么不稳定

内核社区有意不保证内部
API：保持**设计演进自由**、避免历史包袱、代码更小更安全。开发者改函数签名时，必须同时**修复树内所有调用者**（用
Coccinelle 批量重构，见 [sparse 与
Coccinelle](0862_Linux_Debug_SparseCoccinelle.md)）。

## 树外驱动怎么兼容多版本

``` c
#include <linux/version.h>
#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)
    ret = platform_driver_register(&drv);          // 新 API
#else
    ret = old_register(&drv);
#endif
/* RHEL 等发行版回移了新 API：使用 RHEL_RELEASE_CODE 判断 */
#if defined(RHEL_RELEASE_CODE) && RHEL_RELEASE_VERSION(9, 2) <= RHEL_RELEASE_CODE
#endif
```

| 技术                        | 说明                                                  |
| ------------------------- | --------------------------------------------------- |
| `LINUX_VERSION_CODE` 条件编译 | 最直接，但分支多难维护                                         |
| \*\*兼容层（compat）\*\*头文件    | 把新旧 API 差异隔离在一处（如 `backports` 项目）                   |
| **Autoconf 式特性探测**        | 在编译时检测头文件/函数是否存在（`kconfig` 风格，DKMS 项目常用）而不是比较版本号    |
| **DKMS**                  | 内核更新时自动重编译树外模块，见 [DKMS](0428_Driver_Module_DKMS.md) |
| `backports`               | 把新内核驱动移植到旧内核                                        |

常见变化示例：`class_create()` 参数变化（6.4）、`vm_flags` 访问接口、`struct
file_operations` 新成员、`platform_driver.remove` 返回类型改
`void`（6.11）、`timer_setup` 取代 `setup_timer`、`from_timer`
宏、`strlcpy` → `strscpy`。

## 稳定的用户接口：设计 ABI 的注意

  - sysfs **每个文件一个值**，文档化在 `Documentation/ABI/testing/`，见 [kobject 与
    sysfs](0435_Driver_Model_kobject.md)。
  - ioctl 的**结构体要固定宽度、带版本/大小字段、预留字段**，32/64 位兼容（`compat_ioctl`），见
    [ioctl](0431_Driver_Char_ioctl.md)。
  - 新增系统调用/UAPI 要谨慎，见 [新增一个系统调用](0711_Linux_Kernel_AddSyscall.md)。
  - tracepoint 不是稳定 ABI（但被广泛依赖，有"tracepoint ABI 默契"）。

## EXPORT\_SYMBOL 与许可证

``` c
EXPORT_SYMBOL(func);            // 任何模块可用
EXPORT_SYMBOL_GPL(func);        // 仅 GPL 兼容模块可用（多数内核内部符号）
EXPORT_SYMBOL_NS_GPL(func, MY_NS);   // 命名空间导出：使用者需 MODULE_IMPORT_NS(MY_NS)
```

专有（非 GPL）模块只能使用 `EXPORT_SYMBOL`（极少数）；这是 **NVIDIA
专有驱动**需要"胶水层"的原因，也是内核被标记为
**tainted（`P`）** 的来源，见 [内核 oops 速读](0690_Linux_Debug_OopsRead.md)。符号见
[模块依赖与导出符号](0427_Driver_Module_Symbol.md)。

## 发行版 kABI

RHEL 保证同一主版本（如 RHEL 9.x）内**白名单符号的 ABI
稳定**，`kernel-abi-stablelists`、`kABI` 检查，第三方驱动无需随小版本重编；Ubuntu 的
ABI 只在同一 `-generic` ABI 号内稳定（如 `5.15.0-91`，ABI 号变则需重编）。

``` bash
uname -r ; cat /lib/modules/$(uname -r)/modules.symbols | head
modprobe --dump-modversions mydrv.ko | head       # 模块导入符号的 CRC（modversions）
# CONFIG_MODVERSIONS：符号 CRC 不匹配 → 'disagrees about version of symbol'
```

## 最佳实践

1.  **尽量上游**（mainline）；长期树外成本极高。
2.  树外驱动用**特性探测**而非单纯版本号，并**定期**对 `-rc` 版本编译。
3.  对用户空间接口保持向后兼容；新增字段用**扩展**而非修改。
4.  读 `Documentation/process/stable-api-nonsense.rst`，见
    [内核文档阅读方法](0702_Linux_Kernel_ReadDocs.md)。
5.  关注内核发布周期，见 [内核发布节奏与稳定版回移](0701_Linux_Kernel_ReleaseCycle.md)。

## Reference

  - [stable-api-nonsense](https://docs.kernel.org/process/stable-api-nonsense.html)
  - [ABI 文档](https://docs.kernel.org/admin-guide/abi.html)
