-----

| Title     | Linux Driver ModuleLoad                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:08:42Z`                               |
| Updated @ | `2026-12-06T04:08:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/809) |

-----

# 模块加载流程

`insmod`/`modprobe` 加载 `.ko` 时，用户态把文件交给内核 `init_module`/`finit_module`
系统调用，内核完成**校验、分配、重定位、符号解析、初始化**。理解流程有助于排查 `Unknown symbol`、`Exec
format error`、`Required key not available`。用法见 [insmod rmmod
modprobe](0425_Driver_Module_Tools.md)。

## 流程

``` mermaid
flowchart TD
    A["modprobe 解析依赖 modules.dep 先加载依赖模块"] --> B["finit_module fd 读入 .ko 到内核内存 vmalloc"]
    B --> C["检查 ELF 与 vermagic 内核版本 签名验证 见模块签名"]
    C --> D["布局各节 .text .data .rodata 分配核心内存 设置页权限 RX RW"]
    D --> E["符号解析 与 重定位 解析未定义符号 在 kallsyms 或 导出符号中查找 检查 modversions CRC"]
    E --> F["处理 参数 sysfs 条目 注册 通知"]
    F --> G["执行 module_init 函数 return 0 成功"]
    G --> H["状态 LIVE 模块可用 出现在 lsmod /sys/module"]
```

图中：内核把 `.ko` 当 ELF
重定位文件，在内核里**自己做链接**（解析符号、应用重定位）；初始化函数成功才算加载完成，失败则回滚并释放。

## 用户态：modprobe 与依赖

``` bash
modprobe -v mydrv                              # 自动加载依赖：depmod 生成的 modules.dep
modprobe -n -v mydrv                           # 试运行，显示将执行什么
cat /lib/modules/$(uname -r)/modules.dep | grep mydrv
sudo depmod -a                                 # 更新依赖映射（安装新 .ko 后）
cat /lib/modules/$(uname -r)/modules.alias | grep -i 'pci:v00008086'    # 按硬件 ID 自动加载（uevent → udev → modprobe）
modinfo mydrv.ko                               # vermagic、depends、parm、signer
ls /etc/modprobe.d/ ; cat /etc/modules-load.d/*.conf     # 黑名单、选项、开机加载
```

自动加载：设备出现 → 内核发 **uevent**（含 `MODALIAS=pci:v...`）→ udev 调用 `modprobe
$MODALIAS` → 按 `modules.alias` 匹配到模块，见 [udev
规则](0438_Driver_Model_udev.md)。

## 内核中的检查

| 检查                                                  | 失败表现                                                                                                  |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| **vermagic**（内核版本 + SMP/PREEMPT/mod\_unload 等配置字符串） | `Invalid module format` / `version magic ... should be ...`                                           |
| **modversions CRC**（`CONFIG_MODVERSIONS`，符号接口哈希）    | `disagrees about version of symbol xxx`                                                               |
| **签名**                                              | `Key was rejected by service`，见 [内核模块签名](0700_Linux_Kernel_ModSign.md)                                |
| 未解析符号                                               | `Unknown symbol xxx (err -2)`：缺依赖或未导出，`dmesg` 查看，见 [模块依赖与导出符号](0427_Driver_Module_Symbol.md)          |
| lockdown                                            | `Lockdown: ...: unsigned module loading is restricted`，见 [lockdown 模式](0776_Linux_Kernel_Lockdown.md) |
| 重复加载                                                | `File exists`                                                                                         |
| 参数错误                                                | `Unknown parameter`                                                                                   |

``` bash
sudo insmod mydrv.ko foo=3 ; sudo dmesg | tail
echo 'module mydrv +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

## 内核数据结构与布局

`struct
module`：名称、状态（`MODULE_STATE_COMING/LIVE/GOING`）、引用计数、符号表、`init/exit`、参数、依赖链表。内存分为：

| 区域                                       | 说明                                                                        |
| ---------------------------------------- | ------------------------------------------------------------------------- |
| core 段（`.text`、`.rodata`、`.data`、`.bss`） | 常驻，运行时使用；设置 `NX/RO` 权限（`ro_after_init`、`STRICT_MODULE_RWX`）               |
| init 段（`.init.text`、`.init.data`）        | **`module_init` 完成后释放**（`__init` 标注的函数/数据的内存被回收）                          |
| 参数、sysfs                                 | `/sys/module/<name>/parameters`、`holders`、`sections`、`refcnt`、`initstate` |

``` bash
ls /sys/module/mydrv/ ; cat /sys/module/mydrv/{refcnt,initstate,srcversion}
sudo cat /sys/module/mydrv/sections/.text      # 模块代码基址（调试用）
lsmod | head                                    # Used by 列：引用计数与依赖
```

## 初始化失败的回滚

``` c
static int __init my_init(void) {
    int ret = register_chrdev_region(...);
    if (ret) return ret;                          // 失败：什么都未做
    ret = device_create(...);
    if (ret) goto err_unreg;
    return 0;
err_unreg:
    unregister_chrdev_region(...);                // 反向释放已获取的资源
    return ret;                                   // 非 0：加载失败，内核回收模块内存
}
```

`goto` 逆序清理是内核标准写法；`module_exit` 要对称释放，见
[最小内核模块](0424_Driver_Module_Hello.md)。

## 卸载

`rmmod` → `delete_module`：检查**引用计数为 0**（无人使用、无依赖者）→ 调用 `module_exit` →
释放内存；`rmmod -f` 强制（危险，需 `CONFIG_MODULE_FORCE_UNLOAD`）。引用问题：`lsmod` 的
Used by，`lsof`/`fuser /dev/xxx` 找占用。

## 调试与追踪

``` bash
sudo trace-cmd record -e module sleep 5          # module_load / module_free 事件
sudo bpftrace -e 'tracepoint:module:module_load { printf("load %s\n", str(args->name)); }'
cat /proc/modules ; cat /proc/sys/kernel/modules_disabled      # 置 1 禁止再加载任何模块
journalctl -k | grep -iE 'module|verification'
```

可用 `kernel.modules_disabled=1` 在启动完成后锁死模块加载以加固，见
[内核加固](0417_Linux_Kernel_Security_Hardening.md)；内核符号见 [内核符号
kallsyms](0808_Linux_Driver_Kallsyms.md)。

## Reference

  - [内核文档 module
    loading](https://docs.kernel.org/core-api/kernel-api.html)
  - `man 8 modprobe`、`man 2 finit_module`
