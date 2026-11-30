-----

| Title     | Driver Module Symbol                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:10:24Z`                               |
| Updated @ | `2026-11-30T03:10:24Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/427) |

-----

# 模块依赖与导出符号

模块不是孤立的：一个模块可以**使用**另一个模块（或内核核心）提供的函数和变量，也可以**导出**自己的符号供别人使用。这套"**符号导出 +
依赖解析**"机制，决定了模块能不能被加载、以什么顺序加载、能否卸载。模块基础见
[最小内核模块](0424_Driver_Module_Hello.md)，命令见 [insmod rmmod
modprobe](0425_Driver_Module_Tools.md)。

## 内核符号与导出

内核（`vmlinux`）和模块里有大量函数与变量，但**默认只有内部可见**。要让**其他模块**能用，必须**显式导出**：

``` c
// 在提供者（模块 A 或内核）中
int shared_add(int a, int b) { return a + b; }
EXPORT_SYMBOL(shared_add);                  // 任何模块都能使用
EXPORT_SYMBOL_GPL(shared_secret_fn);        // 仅 GPL 兼容许可证的模块能使用
EXPORT_SYMBOL_NS_GPL(fn, MY_NAMESPACE);     // 带命名空间的导出（需 MODULE_IMPORT_NS）
```

| 宏                                 | 含义                                                                                                         |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `EXPORT_SYMBOL(sym)`              | 导出给所有模块                                                                                                    |
| `EXPORT_SYMBOL_GPL(sym)`          | 只导出给\*\*声明 `MODULE_LICENSE("GPL")`（或兼容）\*\*的模块；表达"这是内部接口，不允许非 GPL 代码使用"，见 [GPL](0193_Linux_License_GPL.md) |
| `EXPORT_SYMBOL_NS[_GPL](sym, ns)` | 放入**符号命名空间**，使用者必须 `MODULE_IMPORT_NS(ns)` 才能用，限制接口暴露范围                                                     |

使用者（模块 B）只需正常声明并调用：

``` c
extern int shared_add(int a, int b);        // 通常通过提供者的头文件
static int __init b_init(void) { pr_info("sum=%d\n", shared_add(1, 2)); return 0; }
```

## 查看符号

``` bash
grep ' shared_add' /proc/kallsyms             # 内核与已加载模块的符号表：地址 类型 名字 [模块]
# ffffffffc0a01000 T shared_add [modA]       T 全局代码  t 局部  D/d 数据  R/r 只读  B/b bss
sudo cat /proc/kallsyms | wc -l
nm hello.ko | head                             # .ko 文件里的符号：U 表示未定义（需要别处提供）
nm hello.ko | grep ' U '                       # 本模块依赖哪些外部符号
modprobe --dump-modversions ./hello.ko 2>/dev/null | head   # 符号 CRC
```

`nm` 输出中
**`U`（Undefined）**的符号就是本模块**依赖**的外部符号；加载时内核在内核本体与已加载模块的导出表中查找，找不到则
**`Unknown symbol in module`**，见
[最小内核模块](0424_Driver_Module_Hello.md)。`/proc/kallsyms`
的地址对非 root 隐藏（`kptr_restrict`），见
[内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## 依赖如何形成

``` mermaid
flowchart TD
    A["编译模块 B 时 引用了 shared_add"] --> B["Module.symvers 记录所有已知导出符号与 CRC 提供者"]
    B --> C["modpost 工具：为 B 生成 .mod.c 记录 依赖模块名 与 引用的符号 CRC"]
    C --> D["depmod 扫描所有 .ko 的导出与依赖 生成 modules.dep"]
    D --> E["modprobe B：先加载提供者 A 再加载 B"]
    E --> F["加载 B 时内核按名称解析符号 并校验 CRC 版本"]
```

图中：

  - **构建时**：`modpost` 根据 **`Module.symvers`**（构建内核时生成的"符号 → CRC →
    提供者模块"表）确定新模块依赖哪些符号，把依赖的**模块名**写进 `.ko` 的
    `.modinfo`（`depends=`）。
  - **安装后**：`depmod` 汇总所有模块的导出与依赖到 `modules.dep`，`modprobe`
    据此**按拓扑序**加载。
  - **加载时**：内核在符号表中解析，并比较**符号
    CRC**（`CONFIG_MODVERSIONS`）：若提供者的符号原型/结构体布局变了，CRC
    变，**拒绝加载**（`disagrees about version of symbol`），防止 ABI 不兼容导致崩溃。

<!-- end list -->

``` bash
modinfo -F depends mydrv                       # 依赖的模块列表
modinfo -F vermagic mydrv                      # 编译所用内核版本与选项
grep -E ' shared_add' Module.symvers           # 模块构建目录下的 CRC 记录
cat /sys/module/mydrv/holders/ ; ls /sys/module/modA/holders/      # modA 的"持有者"=依赖它的模块
```

## 外部模块的 Module.symvers

如果自己的模块 B 依赖**另一个外部模块 A**（不在内核源码树里），构建 B 时要告诉 Kbuild A 的符号信息：

``` make
# B 的 Makefile
KBUILD_EXTRA_SYMBOLS := /path/to/A/Module.symvers      # 引入 A 的符号表
obj-m += b.o
```

或把 A 和 B 放在同一个 Kbuild 目录里一起构建（`Module.symvers` 自动合并）。否则编译时 `modpost` 报
`WARNING: "shared_add" undefined!`，加载时 `Unknown symbol`。

## 引用计数与卸载顺序

使用者对提供者的引用通过**符号使用**自动产生"依赖关系"，并增加引用计数：

``` bash
lsmod | grep -E 'modA|modB'
# modB     16384  0
# modA     16384  1 modB            ← modA 被 modB 使用，计数 1
sudo rmmod modA
# rmmod: ERROR: Module modA is in use by: modB       必须先卸载 modB
sudo rmmod modB && sudo rmmod modA    # 正确顺序：使用者先，提供者后
sudo modprobe -r modB                 # 自动处理依赖卸载
```

在代码里管理对其他对象的引用：`try_module_get(THIS_MODULE)`/`module_put(THIS_MODULE)`（防止模块在被使用时卸载，如回调正在运行）；`symbol_get()`/`symbol_put()`
在运行时**可选**地使用某符号（不产生静态依赖，符号不存在时返回 NULL）：

``` c
int (*fn)(int,int) = symbol_get(shared_add);
if (fn) { fn(1,2); symbol_put(shared_add); }
```

## 软依赖与别名

静态符号依赖之外，还有"**希望一起加载**"的软关系：

``` text
# /etc/modprobe.d/ 或模块内 MODULE_SOFTDEP("pre: crc32 post: foo")
softdep mydrv pre: crc32c post: mydrv_extra
```

`MODULE_ALIAS("pci:v..d..")`、`MODULE_DEVICE_TABLE()` 为 udev 自动加载提供匹配条件（见
[insmod rmmod modprobe](0425_Driver_Module_Tools.md)、[总线 设备
驱动](0436_Driver_Model_Bus.md)）。

## 实际例子

| 现象                                                        | 依赖关系                                                                      |
| --------------------------------------------------------- | ------------------------------------------------------------------------- |
| `nvme` 依赖 `nvme_core`                                     | `nvme` 使用 `nvme_core` 导出的 `nvme_*` 函数，见 [NVMe](0396_Linux_Kernel_NVMe.md) |
| `snd_hda_intel` 依赖 `snd_hda_codec`、`snd_pcm`、`snd_timer`… | 声卡驱动栈，见 [ALSA 音频](0454_Driver_Media_ALSA.md)                              |
| `drm` 栈：`i915` → `drm_kms_helper` → `drm`                 | 见 [DRM 与 KMS](0453_Driver_Media_DRM.md)                                   |
| `nvidia_drm` → `nvidia_modeset` → `nvidia`                | 闭源驱动栈，见 [NVIDIA 驱动](0110_Ubuntu_Issues_NVIDIAGPUDriver.md)                |
| 文件系统模块 `ext4` → `jbd2`、`mbcache`                          | 日志层                                                                       |

## 常见错误

| 报错                                                               | 原因                                 | 处理                                               |
| ---------------------------------------------------------------- | ---------------------------------- | ------------------------------------------------ |
| `Unknown symbol in module (err -2)` / `Unknown symbol xxx`       | 依赖符号没导出，或提供者模块没加载                  | 先加载提供者（`modprobe` 自动）；确认符号用 `EXPORT_SYMBOL`；检查拼写 |
| `disagrees about version of symbol module_layout`                | **vermagic/内核版本不一致**               | 用匹配的 headers 重新编译                                |
| `disagrees about version of symbol xxx`                          | 符号 CRC 不同（提供者与使用者构建时的结构体/原型不同）     | 同一源码版本一起重编                                       |
| `Unknown symbol ... (GPL-only)`（dmesg 提示 "uses GPL-only symbol"） | 非 GPL 模块使用了 `EXPORT_SYMBOL_GPL` 符号 | 许可证问题，不能用；改用公开接口                                 |
| `Module xxx depends on yyy, which is not loaded`                 | 手动 `insmod` 时依赖未先加载                | 用 `modprobe`                                     |
| 循环依赖                                                             | A 用 B 的符号，B 用 A 的符号                | 拆分公共部分，不能互相依赖                                    |
| `rmmod: Module is in use by`                                     | 有使用者                               | 先卸载使用者                                           |

## 设计建议

1.  **最小导出**：只导出确实需要被其他模块使用的函数；优先
    `EXPORT_SYMBOL_GPL`，需要限制范围用符号命名空间（`_NS`）。
2.  **稳定的内部接口不存在**：内核内部 API/符号随版本变化，**没有 ABI 兼容保证**（只有用户态 ABI
    稳定），外部模块要随内核版本维护，见
    [DKMS](0428_Driver_Module_DKMS.md)。
3.  **避免互相调用**：通过函数指针/回调注册（`register_xxx`）让提供者调用使用者，而不是双向链接符号。
4.  **与 `static` 的关系**：不需要导出的函数声明为 `static`，既减小符号表，也避免命名冲突。
5.  **查导出符号来源**：内核本体导出的符号在 `include/linux/*.h` 与 `EXPORT_SYMBOL` 处，见
    [内核源码树与版本](0353_Linux_Kernel_Source.md)（`grep -rn
    'EXPORT_SYMBOL(xxx)' linux/`）。

## 常见问题

1.  **如何知道某个符号由哪个模块提供**：`grep xxx /proc/kallsyms`（方括号内是模块名），或
    `Module.symvers`。
2.  **符号冲突**：两个模块导出同名符号，后加载者失败（`Invalid argument`）；用前缀命名（`mydrv_`）。
3.  **模块用了未导出的内核函数**：不能直接用；需要内核导出（向上游提补丁）或避免依赖。
4.  **`depmod` 后依赖还是不对**：`depmod -a` 之后检查 `modules.dep`；`modinfo -F
    depends`。
5.  **`CONFIG_MODVERSIONS` 关闭**：不做 CRC 校验，更宽松也更危险，仅靠 vermagic。

## 相关文章

  - [最小内核模块](0424_Driver_Module_Hello.md)
  - [insmod rmmod modprobe](0425_Driver_Module_Tools.md)
  - [DKMS](0428_Driver_Module_DKMS.md)
  - [GPL](0193_Linux_License_GPL.md)
