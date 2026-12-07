-----

| Title     | Linux IPC DBus                                       |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:55:19Z`                               |
| Updated @ | `2026-12-07T03:49:15Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/759) |

-----

# D-Bus

**D-Bus** 是 Linux 桌面与系统服务广泛使用的**消息总线
IPC**：进程通过总线调用**方法**、发送/订阅**信号**、读写**属性**。systemd、NetworkManager、BlueZ、logind、GNOME/KDE、PipeWire
都以 D-Bus 暴露接口。IPC 总览见 [IPC 总览](0086_Linux_IPC.md)。

## 两条总线

| 总线              | 说明                       | 地址                                               |
| --------------- | ------------------------ | ------------------------------------------------ |
| **system bus**  | 系统级服务（root/系统守护进程），有策略限制 | `/run/dbus/system_bus_socket`                    |
| **session bus** | 每个登录用户一个，桌面应用之间          | `$DBUS_SESSION_BUS_ADDRESS`（`/run/user/UID/bus`） |

``` mermaid
flowchart LR
    A["客户端 进程"] -->|Unix socket| B["dbus-daemon 或 dbus-broker 总线 路由 策略"]
    C["服务端 进程 注册 公共名 org.freedesktop.NetworkManager"] -->|Unix socket| B
    B -->|转发 方法调用 与 信号| C
    B -->|广播 信号 订阅匹配规则| A
```

图中：所有消息经**总线守护进程**路由；服务注册一个**公共名字**，客户端按名字与对象路径调用，总线负责策略（谁能调用什么）和信号广播。

## 概念

| 概念                | 例子                                                 |
| ----------------- | -------------------------------------------------- |
| 总线名（bus name）     | `org.freedesktop.systemd1`；唯一名 `:1.42`             |
| 对象路径（object path） | `/org/freedesktop/systemd1/unit/nginx_2eservice`   |
| 接口（interface）     | `org.freedesktop.systemd1.Manager`                 |
| 方法 / 信号 / 属性      | `StartUnit(name, mode)`、`JobRemoved`、`ActiveState` |
| 类型签名              | `s` 字符串、`i` int32、`a{sv}` 字典、`(ss)` 结构体            |

## 命令行

``` bash
busctl list                                          # 系统总线上的服务
busctl --user list
busctl tree org.freedesktop.systemd1
busctl introspect org.freedesktop.systemd1 /org/freedesktop/systemd1
busctl call org.freedesktop.systemd1 /org/freedesktop/systemd1 org.freedesktop.systemd1.Manager ListUnits
busctl get-property org.freedesktop.systemd1 /org/freedesktop/systemd1/unit/sshd_2eservice org.freedesktop.systemd1.Unit ActiveState
busctl monitor org.freedesktop.NetworkManager        # 监听该服务消息
dbus-monitor --system "type='signal'"                # 旧工具
gdbus call --system --dest org.freedesktop.login1 --object-path /org/freedesktop/login1 --method org.freedesktop.login1.Manager.ListSessions
# 桌面通知
notify-send "Hello" "from D-Bus"
```

`systemctl`、`nmcli`、`bluetoothctl`、`loginctl` 本质上都是 D-Bus 客户端，见
[systemctl](0186_Tools_OS_systemctl.md)、[nmcli](0579_Tools_Networks_nmcli.md)。

## 编程（Python 示例）

``` python
import dbus  # 或 pydbus / dasbus / Gio
bus = dbus.SystemBus()
obj = bus.get_object('org.freedesktop.login1', '/org/freedesktop/login1')
mgr = dbus.Interface(obj, 'org.freedesktop.login1.Manager')
print(mgr.ListSessions())
# 订阅信号
bus.add_signal_receiver(lambda *a: print(a), signal_name='PrepareForSleep', dbus_interface='org.freedesktop.login1.Manager')
```

C 库：`sd-bus`（systemd）、GDBus（GLib）、`libdbus`（低层，已不推荐直接用）、Qt `QtDBus`。

## 安全与策略

  - 系统总线通过 `/etc/dbus-1/system.d/*.conf`、`/usr/share/dbus-1/system.d/`
    配置**谁可以拥有名字、发送/接收消息**；结合 **polkit** 做细粒度授权（如
    `org.freedesktop.NetworkManager.settings.modify.system`）。
  - 凭据传递：Unix socket 的 `SO_PEERCRED`，总线可知道调用者 UID/PID，见 [socketpair 与
    SCM\_RIGHTS](0760_Linux_IPC_SCMRights.md)。
  - 可用 `AppArmor/SELinux` 做 D-Bus 中介，见 [SELinux 与
    AppArmor](0288_Security_SELinux.md)。

## 激活

服务文件 `/usr/share/dbus-1/system-services/*.service`
描述**按需启动**：首次有人调用某名字时由总线启动对应服务（或交给
systemd 激活，`SystemdService=`），与 [systemd socket
激活](0562_Linux_systemd_Socket.md) 类似。

## 性能与替代

| 项目               | 说明                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------ |
| 延迟               | 每条消息经过总线守护进程，约几十微秒；不适合大吞吐/低延迟                                                              |
| `dbus-broker`    | 高性能新实现（Fedora/Arch 默认），兼容协议                                                                |
| **kdbus / bus1** | 内核实现，未被合并                                                                                  |
| 大数据传输            | 用 fd 传递（Unix fd 类型 `h`）或共享内存，见 [共享内存](0087_Linux_IPC_SharedMemory.md)                      |
| 点对点              | 无总线的 D-Bus 直连；**Varlink**（systemd 新接口）基于 Unix socket JSON                                  |
| 其他 IPC           | [管道与 FIFO](0404_Linux_IPC_Pipe.md)、[Unix domain socket](0406_Linux_IPC_UnixSocket.md)、gRPC |

## 排错

``` bash
journalctl -u dbus -u dbus-broker -b
busctl status ; busctl --user status
ls -l /run/dbus/system_bus_socket /run/user/$(id -u)/bus
echo $DBUS_SESSION_BUS_ADDRESS               # ssh/cron/sudo 中常缺失，导致 'Failed to connect to bus'
dbus-run-session -- bash                     # 启动临时 session bus
```

## Reference

  - [D-Bus 规范](https://dbus.freedesktop.org/doc/dbus-specification.html)
  - `man busctl`
