-----

| Title     | Linux Debug pstore                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:32:38Z`                               |
| Updated @ | `2026-12-07T03:43:49Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/687) |

-----

# pstore 与 ramoops

内核 panic 或 oops 后系统重启，`dmesg` 里的崩溃现场就丢了。**pstore（persistent storage）**
在崩溃时把**内核日志、控制台输出、ftrace 记录**保存到**重启后仍存在的介质**（保留的 RAM、UEFI 变量、ACPI
ERST），启动后挂载 `/sys/fs/pstore` 读取。适合没有 kdump 的嵌入式与云主机。

## 后端

| 后端                | 存储位置         | 说明                 |
| ----------------- | ------------ | ------------------ |
| **ramoops**       | 预留的 RAM 区域   | 热重启内容保留；断电丢失；嵌入式常用 |
| **efi-pstore**    | UEFI 变量      | 服务器/PC，空间有限        |
| **ACPI ERST**     | 硬件持久存储       | 服务器                |
| **blk** / **mtd** | 块设备/Flash 分区 | 嵌入式                |

## 查看

``` bash
mount | grep pstore                       # pstore on /sys/fs/pstore
ls /sys/fs/pstore
# dmesg-ramoops-0   dmesg-efi-xxxx   console-ramoops-0  ftrace-ramoops
cat /sys/fs/pstore/dmesg-ramoops-0        # 上次 panic 的内核日志
sudo rm /sys/fs/pstore/*                  # 读完后删除，释放空间
cat /sys/module/pstore/parameters/backend
```

systemd 的 `systemd-pstore.service` 会在启动时把这些文件**归档到
`/var/lib/systemd/pstore/`**。

## 配置 ramoops

内核参数（保留一块不被使用的物理内存）：

``` text
memmap=2M$0x3fe00000 ramoops.mem_address=0x3fe00000 ramoops.mem_size=0x200000 ramoops.record_size=0x20000 ramoops.console_size=0x20000 ramoops.ftrace_size=0x20000 ramoops.dump_oops=1
```

设备树（ARM）：

``` dts
reserved-memory {
    ramoops@8f000000 {
        compatible = "ramoops";
        reg = <0x8f000000 0x100000>;
        record-size = <0x20000>;
        console-size = <0x20000>;
        ftrace-size = <0x20000>;
    };
};
```

内核配置：`CONFIG_PSTORE=y`、`CONFIG_PSTORE_RAM=y`、`CONFIG_PSTORE_CONSOLE=y`、`CONFIG_PSTORE_FTRACE=y`。设备树见
[设备树](0439_Driver_Model_DeviceTree.md)。

## 流程

``` mermaid
flowchart LR
    A["内核 panic oops"] --> B["panic 路径调用 pstore 写入保留区"]
    B --> C["热重启 保留 RAM 内容"]
    C --> D["下次启动 pstore 解析 挂载 /sys/fs/pstore"]
    D --> E["读取 dmesg console ftrace 分析原因"]
```

图中：关键在**重启后存储介质内容仍在**；ramoops 要求"热复位"（不断电、BIOS/固件不清零这块内存）才有效。

## 测试

``` bash
echo 1 | sudo tee /proc/sys/kernel/panic      # panic 后 1 秒自动重启
echo c | sudo tee /proc/sysrq-trigger          # 触发崩溃，见 [Magic SysRq](0686_Linux_Debug_SysRq.md)
# 重启后：
ls -l /sys/fs/pstore
```

## 对比 kdump

| 项目   | pstore                 | kdump                                                                                                   |
| ---- | ---------------------- | ------------------------------------------------------------------------------------------------------- |
| 保存内容 | 日志片段、控制台、ftrace（几十 KB） | **完整内存镜像 vmcore**                                                                                       |
| 开销   | 极小，无需预留大内存             | 预留 `crashkernel` 内存与第二内核                                                                                |
| 分析能力 | 看 oops 调用栈             | 用 crash 工具深入分析，见 [kdump 与 crash](0351_Linux_Debug_kdump.md)、[crash 工具实战](0856_Linux_Debug_CrashTool.md) |
| 适用   | 嵌入式、快速定位               | 服务器深度分析                                                                                                 |

二者可同时使用。oops 阅读见 [内核 oops 速读](0690_Linux_Debug_OopsRead.md)。

## Reference

  - [内核文档 pstore](https://docs.kernel.org/admin-guide/ramoops.html)
