-----

| Title     | Linux systemd Hardening                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:07:39Z`                               |
| Updated @ | `2026-12-06T03:07:39Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/563) |

-----

# systemd 服务沙箱加固

systemd 在 unit 文件里提供了丰富的**沙箱指令**（基于
namespace、capabilities、seccomp、cgroup），无需改程序即可把服务关进"笼子"。即使服务被攻破，攻击者的可操作范围也会大幅缩小。系统整体加固见
[系统加固](0290_Security_Hardening.md)。

## 评分工具

``` bash
systemd-analyze security                   # 所有服务的暴露度评分
systemd-analyze security nginx.service     # 详细每一项
```

分数越低越安全（0 最好，10 完全暴露）。

## 常用指令

| 指令                                                   | 作用                                            |
| ---------------------------------------------------- | --------------------------------------------- |
| `NoNewPrivileges=yes`                                | 禁止通过 setuid 等获得更多权限                           |
| `User=` / `DynamicUser=yes`                          | 非 root，或动态临时用户                                |
| `ProtectSystem=strict`                               | `/usr`、`/boot`、`/etc` 只读；`strict` 使几乎整个文件系统只读 |
| `ProtectHome=yes`                                    | 隐藏 `/home`                                    |
| `PrivateTmp=yes`                                     | 独立 `/tmp`                                     |
| `PrivateDevices=yes`                                 | 只有最小的 `/dev`                                  |
| `PrivateNetwork=yes`                                 | 无网络（仅回环）                                      |
| `ReadWritePaths=`                                    | 在只读基础上开放可写目录                                  |
| `StateDirectory=` `CacheDirectory=` `LogsDirectory=` | 自动创建并授权的可写目录                                  |
| `ProtectKernelTunables=yes`                          | 禁止改 `/proc/sys`、`/sys`                        |
| `ProtectKernelModules=yes`                           | 禁止加载内核模块                                      |
| `ProtectControlGroups=yes`                           | cgroup 只读                                     |
| `RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX`   | 限制 socket 类型                                  |
| `RestrictNamespaces=yes`                             | 禁止创建 namespace                                |
| `CapabilityBoundingSet=CAP_NET_BIND_SERVICE`         | 只保留必要的 capability                             |
| `AmbientCapabilities=CAP_NET_BIND_SERVICE`           | 非 root 绑定低端口                                  |
| `SystemCallFilter=@system-service`                   | seccomp 系统调用白名单                               |
| `SystemCallArchitectures=native`                     | 只允许本机架构                                       |
| `MemoryDenyWriteExecute=yes`                         | 禁止同时可写可执行内存                                   |
| `LockPersonality=yes`                                | 锁定执行域                                         |

## 示例

``` ini
# /etc/systemd/system/myapp.service.d/hardening.conf
[Service]
DynamicUser=yes
StateDirectory=myapp
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_INET AF_INET6
RestrictNamespaces=yes
CapabilityBoundingSet=
SystemCallFilter=@system-service
SystemCallErrorNumber=EPERM
MemoryDenyWriteExecute=yes
```

用 drop-in（`systemctl edit myapp`）而不是改原 unit，见 [unit
文件编写](0254_Linux_systemd_Unit.md)。

## 实施方法

``` mermaid
flowchart TD
    A["systemd-analyze security 查看当前评分"] --> B["逐项启用沙箱指令"]
    B --> C["重启服务并观察 journalctl 是否报错"]
    C --> D{"服务异常"}
    D -->|是| E["放宽最近一项 如加 ReadWritePaths"]
    D -->|否| F["继续加固"]
    E --> B
    F --> G["评分降到可接受 记录配置"]
```

图中：采用"逐项加、逐项验证"的迭代方式；失败时读日志找出被拒绝的资源，用
`ReadWritePaths`、`SystemCallFilter=~...` 精确放开。

## 排错

``` bash
journalctl -u myapp -e
sudo strace -f -p $(systemctl show -p MainPID --value myapp)   # 查看被拒绝的系统调用
systemd-analyze syscall-filter @system-service      # 查看过滤集合
```

与 [SELinux 与
AppArmor](0288_Security_SELinux.md)、[seccomp](0366_Linux_Kernel_seccomp.md)、[capabilities](0413_Linux_Kernel_Container_Capabilities.md)
互补；容器场景的类似机制见 [Docker 基础](0295_Linux_Container_Docker.md)。

## Reference

  - `man systemd.exec`
  - [systemd
    沙箱选项](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html#Sandboxing)
