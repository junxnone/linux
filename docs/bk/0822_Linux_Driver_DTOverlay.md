-----

| Title     | Linux Driver DTOverlay                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:21:52Z`                               |
| Updated @ | `2026-12-07T03:45:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/822) |

-----

# 设备树 overlay

**设备树 overlay（DTO）** 在**不修改基础设备树（base
DTB）**的前提下，**运行时或启动时叠加/修改节点与属性**：用于**插件板/扩展板（Raspberry
Pi HAT、BeagleBone cape、FPGA 重配置）**、启用/禁用外设、快速迭代硬件描述。设备树基础见
[设备树](0439_Driver_Model_DeviceTree.md)。

## 示例（启用 I2C 设备）

``` dts
/dts-v1/;
/plugin/;                                          /* 声明这是 overlay */

&{/soc/i2c@7e804000} {                              /* 引用基础树里的节点（路径或 label） */
    status = "okay";
    #address-cells = <1>; #size-cells = <0>;
    temp@48 {
        compatible = "ti,tmp102";
        reg = <0x48>;
    };
};
```

``` bash
dtc -@ -I dts -O dtb -o my-overlay.dtbo my-overlay.dts      # -@ 生成 __symbols__/__fixups__ 以便引用 label
sudo dtoverlay my-overlay                                   # Raspberry Pi：从 /boot/overlays 加载（config.txt: dtoverlay=my-overlay）
sudo dtoverlay -l                                           # 已加载列表
```

## 引用方式与片段

| 写法                                                        | 说明                                |
| --------------------------------------------------------- | --------------------------------- |
| `&label { ... }`                                          | 通过基础树的 label 引用（基础树需用 `-@` 编译带符号） |
| `&{/path/to/node} { ... }`                                | 通过路径引用                            |
| `fragment@0 { target = <&label>; __overlay__ { ... }; };` | 旧式片段语法（含多目标、内核应用）                 |
| `/delete-node/ &x;` / 将 `status = "disabled"`             | 删除/禁用节点                           |
| 新增节点、覆盖属性                                                 | overlay 中的值**覆盖**基础树同名属性          |

## 应用时机

``` mermaid
flowchart TD
    A["bootloader U-Boot 启动前 fdt apply overlay 合并成最终 DTB 传给内核"] --> D["内核解析最终设备树"]
    B["内核 configfs 运行时 加载 .dtbo"] --> D
    C["Raspberry Pi firmware config.txt dtoverlay=xxx"] --> A
    E["内核 of_overlay_fdt_apply 如 FPGA manager PCI 扩展板驱动"] --> D
```

图中：overlay 可在**引导阶段**（U-Boot / 固件）合并，也可在**运行时**通过内核的 overlay
机制应用；运行时应用会**动态创建节点并触发设备 probe**。

### U-Boot

``` text
=> fdt addr ${fdt_addr}
=> fdt resize 8192
=> load mmc 0:1 ${overlay_addr} /overlays/my-overlay.dtbo
=> fdt apply ${overlay_addr}
=> bootz ${kernel_addr} - ${fdt_addr}
```

### 内核运行时（configfs）

``` bash
sudo mount -t configfs none /sys/kernel/config 2>/dev/null
sudo mkdir /sys/kernel/config/device-tree/overlays/my
sudo sh -c 'cat my-overlay.dtbo > /sys/kernel/config/device-tree/overlays/my/dtbo'
cat /sys/kernel/config/device-tree/overlays/my/status        # applied
sudo rmdir /sys/kernel/config/device-tree/overlays/my        # 卸载（按栈顺序）
```

需要 `CONFIG_OF_OVERLAY`、`CONFIG_OF_CONFIGFS`。

## 检查与调试

``` bash
dtc -I dtb -O dts /sys/firmware/fdt | less                  # 运行中的完整设备树（含已应用 overlay）
ls /proc/device-tree/ ; hexdump -C /proc/device-tree/model
fdtdump my.dtbo | head ; fdtoverlay -i base.dtb -o merged.dtb my-overlay.dtbo       # 离线合并验证
dtc -I dtb -O dts -f merged.dtb | grep -A8 temp@48
dmesg | grep -iE 'OF:|overlay|dt'
echo 'file drivers/of/overlay.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
```

## 限制与注意

| 问题                       | 说明                                                                                                                     |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| 需要基础 DTB 带符号（`-@`）       | 否则 `&label` 无法解析：`dtc -@` 编译基础树，或用路径引用                                                                                 |
| 运行时卸载**必须按栈顺序**（后加载的先卸载） | 否则失败                                                                                                                   |
| 不是所有节点都能动态改              | `/memory`、CPU 节点、`chosen` 等启动早期使用的节点不可靠                                                                                |
| **驱动要支持热插拔**             | 节点出现/消失会触发 probe/remove，驱动需正确处理                                                                                        |
| 属性/资源冲突                  | 两个 overlay 修改同一节点，后者覆盖                                                                                                 |
| 安全                       | 运行时 overlay 可更改硬件描述（改中断、地址），应限制 root/受信任来源，[lockdown 模式](0776_Linux_Kernel_Lockdown.md) 不限制，但有 Secure Boot + FIT 签名的方案 |
| 版本/兼容                    | overlay 与基础树**绑定内核版本/板型**；使用 `compatible` 约束（`/ { compatible = "brcm,bcm2711"; };`）                                    |

## 开发实践

1.  把基础树固定，**差异写成 overlay**（便于不同载板/可选外设切换）。
2.  用 `fdtoverlay` 在构建期合并并测试。
3.  属性命名遵循 DT 绑定，先用 `dt_binding_check`/`make dtbs_check` 验证。
4.  Raspberry Pi：`dtparam=i2c_arm=on` 和 `dtoverlay=`
    组合；BeagleBone：`uboot_overlay_addr0`。
5.  FPGA：使用 `fpga-region` + overlay 在重配置比特流后加载对应 IP 节点。

驱动侧见 [platform 驱动](0437_Driver_Model_Platform.md)，延后探测问题见 [延迟探测
EPROBE\_DEFER](0823_Linux_Driver_EprobeDefer.md)。

## Reference

  - [内核文档
    overlay-notes](https://docs.kernel.org/devicetree/overlay-notes.html)
  - [Raspberry Pi
    设备树](https://www.raspberrypi.com/documentation/computers/configuration.html#device-trees-overlays-and-parameters)
