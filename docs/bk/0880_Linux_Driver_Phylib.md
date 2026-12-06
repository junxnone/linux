-----

| Title     | Linux Driver Phylib                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:43:57Z`                               |
| Updated @ | `2026-12-06T04:43:57Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/880) |

-----

# PHY 与 phylib

以太网由 **MAC（媒体访问控制，在 SoC/网卡内）** 与 **PHY（物理层芯片，负责与网线/光模块的模拟信号，如 Realtek
RTL8211、Marvell 88E1512、TI DP83867）** 组成，二者通过 **MII/RMII/RGMII/SGMII**
数字接口相连，PHY 的管理通过 **MDIO** 总线。内核 **phylib / phylink** 框架管理
PHY：**自协商、速率/双工、链路状态、省电、WoL、时间戳**。

## 结构

``` mermaid
flowchart LR
    A["网络驱动 MAC 控制器 stmmac fec macb"] -->|MII RMII RGMII SGMII 数据与时钟| B["PHY 芯片 以太网物理层"]
    A -->|MDIO MDC 管理总线 读写 PHY 寄存器| B
    B --> C["RJ45 变压器 网线 或 SFP 光模块"]
    D["phylib 框架 状态机 自协商 链路检测 通知 MAC"] --> A
    D --> B
```

图中：**数据通路走 MII 家族**，**管理通路走 MDIO**；phylib 轮询（或使用中断）PHY 的状态寄存器，**链路变化时回调
MAC 驱动的 `adjust_link`/phylink `mac_link_up`** 去配置速率/双工。

## 接口类型

| 接口                               | 线数  | 速率        | 说明                               |
| -------------------------------- | --- | --------- | -------------------------------- |
| MII                              | 16  | 10/100M   | 老                                |
| RMII                             | 7–8 | 10/100M   | 简化，共用 50MHz 参考时钟                 |
| **GMII/RGMII**                   | 12  | 1G        | RGMII：DDR，\*\*时钟延迟（delay）\*\*需配置 |
| **SGMII**                        | 4   | 1G（2.5G）  | 串行 SerDes                        |
| 2500BASE-X、10GBASE-R、USXGMII、XFI | 串行  | 2.5G–10G+ | 高速，常通过 SFP+                      |

## 设备树

``` dts
&eth0 {
    phy-mode = "rgmii-id";                    /* rgmii（不加延迟）、rgmii-id（TX/RX 都由 PHY 加延迟）、rgmii-txid/rxid */
    phy-handle = <&phy0>;
    status = "okay";
    mdio {
        #address-cells = <1>; #size-cells = <0>;
        phy0: ethernet-phy@1 {
            reg = <1>;                         /* MDIO 地址 */
            compatible = "ethernet-phy-ieee802.3-c22";
            reset-gpios = <&gpio 5 GPIO_ACTIVE_LOW>; reset-assert-us = <10000>; reset-deassert-us = <30000>;
            interrupts-extended = <&gpio 6 IRQ_TYPE_LEVEL_LOW>;
            ti,rx-internal-delay = <DP83867_RGMIIDCTL_2_00_NS>;
        };
    };
};
```

**`phy-mode` 的 RGMII 延迟错配**是最常见的"链路 UP 但不通/丢包多"的原因：RGMII 需要时钟与数据之间约 2ns
延迟，要明确**由 PCB、MAC 还是 PHY** 提供，只能一处提供。

## 驱动 API

MAC 侧（旧 phylib）：

``` c
phydev = of_phy_connect(ndev, np_phy, my_adjust_link, 0, phy_interface);     // 连接 PHY
phy_start(phydev);                                  // ndo_open
phy_stop(phydev); phy_disconnect(phydev);           // ndo_stop
static void my_adjust_link(struct net_device *ndev) {   // 链路变化回调：phydev->speed/duplex/link
    struct phy_device *phy = ndev->phydev;
    if (phy->link) { /* 配置 MAC 速率/双工寄存器 */ netif_carrier_on(ndev); } else netif_carrier_off(ndev);
}
// MDIO 总线驱动：struct mii_bus { read, write }；mdiobus_register
```

新框架 **phylink**（支持 SFP、固定链路、PCS、速率切换的现代抽象）：

``` c
static const struct phylink_mac_ops my_mac_ops = { .mac_config = ..., .mac_link_up = ..., .mac_link_down = ... };
p->phylink = phylink_create(&p->phylink_config, dev_fwnode(dev), phy_mode, &my_mac_ops);
phylink_start(p->phylink);
```

PHY 驱动（`drivers/net/phy/`）：`struct
phy_driver`（`config_init`、`read_status`、`config_aneg`、`suspend/resume`、`get_stats`、时钟偏移配置）；通用
`genphy_*` 函数处理标准寄存器。

## 工具与调试

``` bash
ethtool eth0                                           # Speed Duplex Auto-negotiation Link detected，见 [ethtool](0575_Tools_Networks_ethtool.md)
sudo mii-tool -v eth0 ; sudo phytool read eth0/1/0 ; sudo phytool print eth0/1       # MII 寄存器（旧/用户态）
sudo ethtool --cable-test eth0                         # 线缆诊断（TDR）
sudo ethtool --set-eee eth0 eee off                    # 关闭节能以太网 EEE（排查丢包/抖动）
ls /sys/class/mdio_bus/ ; cat /sys/class/net/eth0/phydev/phy_id ; dmesg | grep -iE 'phy|mdio|link is'
sudo trace-cmd record -e mdio sleep 3                  # MDIO 读写 tracepoint
```

常见日志：`eth0: Link is Up - 1Gbps/Full - flow control rx/tx`、`PHY [...:01]
driver [Generic PHY]`（用了通用驱动，可能缺厂商特性）。

## 常见问题

| 现象                                                       | 原因                                                                                                                                                   |
| -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| 找不到 PHY（`Could not attach to PHY` / `phy_id 0xffffffff`） | MDIO 地址、PHY 复位时序/电源/时钟，见 [reset 控制器](0820_Linux_Driver_Reset.md)、[regulator 子系统](0819_Linux_Driver_Regulator.md)、[clk 子系统](0818_Linux_Driver_Clk.md) |
| 链路 UP 但不通                                                | **RGMII 延迟**错误、MAC 端 `phy-mode` 与 PHY 配置不一致、时钟速率                                                                                                     |
| 速率只有 100M                                                | 线缆（4 对线 vs 2 对）、对端、自协商失败、`advertised` 模式                                                                                                             |
| 链路抖动                                                     | EEE、电源噪声、线缆长度/质量、变压器/共模电感                                                                                                                            |
| 唤醒后 PHY 不工作                                              | `suspend`/`resume` 与复位配置，见 [系统睡眠流程](0799_Linux_Kernel_Suspend.md)                                                                                    |
| 中断不触发                                                    | `interrupts-extended` 极性；退化为轮询（`phy_polling`）                                                                                                        |
| 光模块                                                      | SFP 用 `phylink` + `sfp-bus` 读模块 EEPROM（I2C）选择模式，见 [ethtool 接口](0879_Linux_Driver_EthtoolOps.md) 的 `-m`                                               |

时间同步硬件时间戳见 [PTP 精确时间](0591_Tools_OS_PTP.md)，网卡驱动整体见 [net\_device 与 NAPI
驱动](0878_Linux_Driver_NetDevNAPI.md)。

## Reference

  - [内核文档 phy](https://docs.kernel.org/networking/phy.html)
  - [phylink](https://docs.kernel.org/networking/sfp-phylink.html)
