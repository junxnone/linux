-----

| Title     | Linux Driver devres                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:20:55Z`                               |
| Updated @ | `2026-12-07T03:48:26Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/814) |

-----

# devres 托管资源

**devres（device resource management）** 让驱动申请的资源**绑定到 `struct device`
的生命周期**：设备解绑（probe 失败或 remove）时，内核**按申请的逆序自动释放**，驱动不用写一长串 `goto
err` 清理，显著**减少泄漏与错误路径 bug**。API 都以 **`devm_`** 开头。设备模型见 [总线 设备
驱动](0436_Driver_Model_Bus.md)。

## 对比

``` c
// 传统：每个资源都要手工释放
d->base = ioremap(res->start, size);        if (!d->base) return -ENOMEM;
ret = request_irq(irq, isr, 0, "x", d);      if (ret) { iounmap(d->base); return ret; }
d->clk = clk_get(dev, NULL);                 if (IS_ERR(d->clk)) { free_irq(irq, d); iounmap(d->base); return PTR_ERR(d->clk); }
// remove() 里再反向释放一遍

// devres：probe 失败或 remove 时自动逆序释放
d->base = devm_platform_ioremap_resource(pdev, 0);   if (IS_ERR(d->base)) return PTR_ERR(d->base);
ret = devm_request_irq(dev, irq, isr, 0, "x", d);    if (ret) return ret;
d->clk = devm_clk_get(dev, NULL);                     if (IS_ERR(d->clk)) return PTR_ERR(d->clk);
// remove() 可以为空
```

## 常用 devm API

| 类别          | API                                                                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 内存          | `devm_kzalloc`、`devm_kmalloc_array`、`devm_kasprintf`、`dmam_alloc_coherent`，见 [内核内存分配 API](0803_Linux_Driver_KernelAlloc.md)                           |
| MMIO        | `devm_ioremap_resource`、`devm_platform_ioremap_resource`、`devm_of_iomap`，见 [ioremap 与 MMIO](0737_Linux_Kernel_ioremap.md)                             |
| 中断          | `devm_request_irq`、`devm_request_threaded_irq`                                                                                                        |
| 时钟/电源       | `devm_clk_get`（`_enabled` 变体自动使能）、`devm_regulator_get`，见 [clk 子系统](0818_Linux_Driver_Clk.md)、[regulator 子系统](0819_Linux_Driver_Regulator.md)          |
| GPIO/复位/PWM | `devm_gpiod_get`、`devm_reset_control_get`、`devm_pwm_get`                                                                                              |
| 子系统注册       | `devm_input_allocate_device`、`devm_iio_device_register`、`devm_led_classdev_register`、`devm_hwmon_device_register_with_info`、`devm_request_mem_region` |
| regmap      | `devm_regmap_init_mmio/i2c/spi`，见 [regmap](0816_Linux_Driver_Regmap.md)                                                                               |
| 任意清理        | **`devm_add_action_or_reset(dev, fn, data)`**                                                                                                         |
| 分组          | `devres_open_group/close_group/release_group`                                                                                                         |

## 原理

``` mermaid
flowchart TD
    A["probe 中 devm_xxx"] --> B["资源与 释放函数 记录到 dev->devres_head 链表"]
    B --> C{"probe 返回错误 或 设备 remove 解绑"}
    C --> D["driver core 调用 devres_release_all 逆序遍历 调用各释放函数"]
```

图中：每个 `devm_` 调用把"资源 + 释放回调"挂到设备的 devres 链表；**设备与驱动解绑时**由 driver core
统一逆序释放，保证后申请的先释放（依赖顺序正确）。

## 自定义托管

``` c
static void my_cleanup(void *data) { struct my_dev *d = data; destroy_workqueue(d->wq); }
d->wq = alloc_workqueue("my", 0, 0);
ret = devm_add_action_or_reset(dev, my_cleanup, d);      // 失败时立即执行 my_cleanup，不用手动处理
if (ret) return ret;
```

## 注意

| 问题                                 | 说明                                                                                                                         |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **`devm` 内存绑定设备而非文件**              | 若用户态仍持有设备 fd（`cdev`）而设备已 remove，`devm_kzalloc` 内存被释放 → **UAF**；字符设备要用引用计数（`kobject`/`cdev` 的 `kref`、`device` 的 release 回调） |
| 释放顺序                               | 逆序；有"先释放 A 才能释放 B"的需求要注意申请顺序                                                                                               |
| **不要在 remove 里手动 `kfree` devm 内存** | 双重释放                                                                                                                       |
| 生命周期长于设备的数据                        | 不要用 devm                                                                                                                   |
| 与 IRQ/工作队列竞争                       | remove 时 devm 释放资源可能晚于 `remove()` 返回，工作队列/中断要先停止（`devm_add_action` 先取消）                                                    |
| 循环中申请                              | 每次循环 `devm_kzalloc` 到解绑才释放，大量重复分配会浪费内存                                                                                     |
| 非 `device` 上下文                     | 没有 `dev` 的场景无法使用                                                                                                           |

## 调试

``` bash
echo 'file drivers/base/devres.c +p' | sudo tee /sys/kernel/debug/dynamic_debug/control    # CONFIG_DEBUG_DEVRES
cat /sys/kernel/debug/devices_deferred      # 延后探测的设备，见 [延迟探测 EPROBE_DEFER](0823_Linux_Driver_EprobeDefer.md)
```

kmemleak 对 devm 内存不会误报；KASAN 能抓 UAF，见 [KASAN 与
lockdep](0465_Driver_Debug_KASAN.md)。

## Reference

  - [内核文档
    devres](https://docs.kernel.org/driver-api/driver-model/devres.html)
