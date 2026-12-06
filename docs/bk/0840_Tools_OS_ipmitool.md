-----

| Title     | Tools OS ipmitool                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:29:37Z`                               |
| Updated @ | `2026-12-06T04:29:37Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/840) |

-----

# ipmitool 与 BMC

服务器主板上有独立的**BMC（Baseboard Management Controller）**：自带
CPU、网口、电源，**即使主机关机也能工作**，提供**带外管理（out-of-band）**：远程开关机、传感器监控、事件日志、串口重定向（SOL）、KVM、固件升级。协议是
**IPMI**（及现代的 **Redfish**）；**ipmitool** 是命令行客户端。

## 概念

``` mermaid
flowchart LR
    A["管理员 ipmitool 或 Redfish 或 Web"] -->|网络 专用管理口 IPMI over LAN 623/udp| B["BMC iDRAC iLO IPMI 固件"]
    B --> C["传感器 温度 电压 风扇 电源"]
    B --> D["电源控制 复位 开关机"]
    B --> E["SOL 串口重定向 KVM over IP 虚拟介质"]
    B --> F["系统事件日志 SEL"]
    G["主机 OS ipmitool 通过 KCS 内核接口 /dev/ipmi0 访问本机 BMC"] --> B
```

图中：BMC 既可通过\*\*带内（in-band，操作系统内 `/dev/ipmi0` KCS
接口）**也可通过**带外（网络）\*\*访问；与主机 CPU
独立，所以主机死机时仍可重启它。

## 带内（本机）使用

``` bash
sudo apt install ipmitool
sudo modprobe ipmi_devintf ipmi_si ipmi_msghandler ; ls /dev/ipmi*
sudo ipmitool mc info                                  # BMC 版本、制造商
sudo ipmitool sensor ; sudo ipmitool sdr elist          # 传感器：温度/风扇/电压（SDR）
sudo ipmitool sel list ; sudo ipmitool sel elist        # 系统事件日志（硬件故障、过温、掉电）
sudo ipmitool sel clear
sudo ipmitool chassis status ; sudo ipmitool power status
sudo ipmitool lan print 1                               # BMC 网络配置
sudo ipmitool user list 1
```

## 带外（远程）使用

``` bash
export IPMI_PASSWORD='***'                              # 避免命令行出现密码（-E 读取环境变量）
ipmitool -I lanplus -H 10.0.0.50 -U admin -E chassis power status
ipmitool -I lanplus -H 10.0.0.50 -U admin -E chassis power cycle        # 断电重启；也有 on/off/reset/soft
ipmitool -I lanplus -H 10.0.0.50 -U admin -E chassis bootdev pxe       # 下次从 PXE 启动，见 [PXE 网络启动](0708_Linux_Boot_PXE.md)
ipmitool -I lanplus -H 10.0.0.50 -U admin -E sol activate               # 串口重定向（看启动日志、内核 oops），退出 ~.
ipmitool -I lanplus -H 10.0.0.50 -U admin -E sdr type Temperature
ipmitool -I lanplus -H 10.0.0.50 -U admin -E fru print                  # 资产信息：序列号、型号
```

| 命令                                             | 说明                                                                                |
| ---------------------------------------------- | --------------------------------------------------------------------------------- |
| `chassis power on/off/cycle/reset/soft/status` | 电源控制（`soft` 发 ACPI 关机信号）                                                          |
| `chassis bootdev pxe/disk/cdrom/bios`          | 指定下次启动设备（`options=persistent` 持久）                                                 |
| `sol activate/deactivate`                      | 串口重定向，内核需 `console=ttyS1,115200`，见 [UART 与 tty 子系统](0824_Linux_Driver_UARTtty.md) |
| `sdr list/elist`、`sensor`                      | 传感器读数与阈值                                                                          |
| `sel list/clear`                               | 事件日志                                                                              |
| `fru print`、`mc info`、`mc reset cold`          | 资产、BMC 信息、重启 BMC                                                                  |
| ` raw 0x...  `                                 | 原始 IPMI 命令（风扇控制、OEM 命令，**谨慎**）                                                    |
| `user set password`                            | 账号管理                                                                              |

## 监控集成

``` bash
# Prometheus：ipmi_exporter；Zabbix/Nagios 插件；也可周期解析 ipmitool sdr
ipmitool sdr type Temperature | awk -F'|' '{print $1, $5}'
```

与 OS 内传感器互补，参见
[hwmon](0831_Linux_Driver_hwmon.md)、[node\_exporter](0631_Linux_Ops_NodeExporter.md)、[Zabbix](0632_Linux_Ops_Zabbix.md)；服务器自动运维见
[告警与通知](0633_Linux_Ops_Alerting.md)。

## 安全（重要）

| 风险                                                   | 对策                                                                                                                 |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| IPMI 1.5/`lan` 明文、**IPMI 2.0 RAKP 哈希泄露**（历史缺陷，可离线爆破） | 用 `-I lanplus`，设置**强密码**，禁用匿名/默认账号（`ADMIN/ADMIN`）                                                                  |
| BMC 暴露公网                                             | **绝不能**；放**独立管理网络/VLAN**，防火墙仅允许跳板机，见 [防火墙](0271_Tools_Networks_Firewall.md)、[VLAN 配置](0577_Tools_Networks_VLAN.md) |
| 固件漏洞（BMC 常长期不更新）                                     | 定期升级 BMC 固件，关闭不需要的服务（Web、SSH、SNMP）                                                                                 |
| 账号共用                                                 | 为每人建账号，开启日志与 Redfish 授权                                                                                            |
| 现代替代                                                 | **Redfish**（HTTPS+JSON REST）：`curl -k -u admin https://bmc/redfish/v1/Systems/1`，工具 `redfishtool`、`sushy`          |

## 常见问题

| 现象                                                   | 处理                                                                                                              |
| ---------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `/dev/ipmi0` 不存在                                     | 加载模块，`dmidecode -t 38` 看 IPMI 接口，部分板子无 BMC，见 [dmidecode](https://junxnone.github.io/xwiki/#/0400_Hardware_Info) |
| `Error: Unable to establish IPMI v2 / RMCP+ session` | 地址/账号/密码、`-I lanplus`、BMC 网络、加密套件 `-C 3`/`-C 17`                                                                |
| 传感器 `na` / 读数跳动                                      | 未装备/未接传感器或 BMC 固件 bug                                                                                           |
| SEL 满                                                | 定期导出并 `clear`                                                                                                   |
| SOL 无输出                                              | 内核/GRUB 未配置串口控制台；BIOS 串口重定向                                                                                     |

## Reference

  - [ipmitool](https://github.com/ipmitool/ipmitool)
  - [DMTF Redfish](https://www.dmtf.org/standards/redfish)
