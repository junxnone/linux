-----

| Title     | Linux Kernel Netlink                                 |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:54:50Z`                               |
| Updated @ | `2026-12-06T03:54:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/755) |

-----

# netlink

**netlink** 是内核与用户态之间的**异步消息通信机制**（基于
socket，`AF_NETLINK`），用于**网络配置、事件通知、内核子系统管理**。`ip`、`ss`、`iw`、`ethtool`（新）、`NetworkManager`、`udev`、`auditd`、`conntrack`
都使用它。取代了老的 `ioctl`、`/proc` 写入。

## 特点

| 特点        | 说明                                            |
| --------- | --------------------------------------------- |
| socket 接口 | `socket(AF_NETLINK, SOCK_RAW, NETLINK_ROUTE)` |
| 双向、异步     | 用户→内核请求，内核→用户响应与**多播事件**                      |
| 多播组       | 订阅链路/地址/路由变化（`RTMGRP_LINK` 等）                 |
| 可扩展       | 属性使用 **TLV（NLA）** 编码，新增字段向后兼容                 |
| 支持 dump   | 一次请求返回很多条目（多个消息）                              |
| 序号与确认     | `nlmsg_seq`、`NLM_F_ACK`                       |

## 协议族

| 协议                       | 用途                                                                   |
| ------------------------ | -------------------------------------------------------------------- |
| `NETLINK_ROUTE`          | 链路、地址、路由、邻居、qdisc（`ip`/`tc`）                                         |
| `NETLINK_GENERIC`（genl）  | 通用，动态注册家族：`nl80211`（Wi-Fi）、`devlink`、`ethtool`、`taskstats`、`nl80211` |
| `NETLINK_NETFILTER`      | nftables、conntrack、nflog、nfqueue                                     |
| `NETLINK_SOCK_DIAG`      | `ss` 查询 socket                                                       |
| `NETLINK_KOBJECT_UEVENT` | **udev 事件**（设备热插拔）                                                   |
| `NETLINK_AUDIT`          | 审计                                                                   |
| `NETLINK_XFRM`           | IPsec                                                                |
| `NETLINK_CONNECTOR`      | 进程事件等                                                                |

## 消息格式

``` mermaid
flowchart LR
    A["struct nlmsghdr 长度 类型 标志 序号 pid"] --> B["载荷 如 struct ifinfomsg"]
    B --> C["属性 NLA 1 type len value"]
    C --> D["属性 NLA 2 可嵌套"]
```

图中：每条消息 = **头 + 固定载荷 + 若干 TLV 属性**；属性可嵌套，解析端忽略不认识的属性，实现前后兼容。

## 观察与命令行

``` bash
ip monitor                                 # 订阅 netlink 多播，实时显示链路/地址/路由/邻居变化
ip -d link show ; ip -s -d addr
strace -e trace=socket,sendto,recvmsg ip link 2>&1 | head       # 看 ip 如何用 netlink
ss -f netlink                              # netlink socket 列表
cat /proc/net/netlink
sudo udevadm monitor --kernel              # uevent 多播
sudo conntrack -E ; sudo nft monitor
```

## 编程示例：监听链路变化

``` c
int fd = socket(AF_NETLINK, SOCK_RAW | SOCK_CLOEXEC, NETLINK_ROUTE);
struct sockaddr_nl sa = { .nl_family = AF_NETLINK, .nl_groups = RTMGRP_LINK | RTMGRP_IPV4_IFADDR };
bind(fd, (struct sockaddr *)&sa, sizeof sa);
char buf[8192];
for (;;) {
    int len = recv(fd, buf, sizeof buf, 0);
    for (struct nlmsghdr *h = (void *)buf; NLMSG_OK(h, len); h = NLMSG_NEXT(h, len)) {
        if (h->nlmsg_type == RTM_NEWLINK) puts("link added/changed");
        else if (h->nlmsg_type == RTM_DELLINK) puts("link removed");
    }
}
```

更方便的库：`libmnl`、`libnl`；Python `pyroute2`；Go `vishvananda/netlink`。

## 与其他通信方式对比

| 方式             | 特点                                                     |
| -------------- | ------------------------------------------------------ |
| `ioctl`        | 同步、数据结构固定、难扩展                                          |
| `/proc` `/sys` | 文本接口，适合简单读写，**无事件通知**                                  |
| **netlink**    | 结构化、可扩展、**支持事件订阅**                                     |
| 系统调用           | 稳定但新增代价大，见 [新增一个系统调用](0711_Linux_Kernel_AddSyscall.md) |
| eBPF map       | 高性能共享数据                                                |

## 内核侧

``` c
// 家族注册（Generic Netlink）
static const struct genl_ops ops[] = { { .cmd = MY_CMD_GET, .doit = my_get, .flags = GENL_ADMIN_PERM } };
static struct genl_family fam = { .name = "my_fam", .version = 1, .maxattr = MY_ATTR_MAX, .ops = ops, .n_ops = ARRAY_SIZE(ops), .module = THIS_MODULE };
genl_register_family(&fam);
// 发送多播通知：genlmsg_multicast(...)
```

源码：`net/netlink/`、`net/core/rtnetlink.c`（rtnetlink 各 `RTM_*`
处理）。用户态设备事件见 [udev
规则](0438_Driver_Model_udev.md)；`ethtool` 的新接口也基于 genl，见
[ethtool](0575_Tools_Networks_ethtool.md)。

## 排错

  - `Operation not permitted`：需要 `CAP_NET_ADMIN`。
  - 接收缓冲溢出 `ENOBUFS`：突发事件太多，增大 `SO_RCVBUF`，用
    `NETLINK_NO_ENOBUFS`/重新同步（dump）。
  - 命名空间：netlink 事件按**网络命名空间**隔离，见
    [网络命名空间实验](0586_Tools_Networks_Netns.md)。

## Reference

  - `man 7 netlink`、`man 7 rtnetlink`
  - [libmnl](https://netfilter.org/projects/libmnl/)
