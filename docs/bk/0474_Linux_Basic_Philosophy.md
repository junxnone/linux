-----

| Title     | Linux Basic Philosophy                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:43:07Z`                               |
| Updated @ | `2026-12-06T02:43:07Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/474) |

-----

# Unix 哲学与一切皆文件

Unix 哲学是一组指导 Unix/Linux
工具设计的经验准则，核心是**小而专一、可组合**；"一切皆文件"是它在内核接口上的体现：用统一的文件抽象（`open/read/write/close`）去访问普通文件、设备、管道、套接字甚至内核状态。理解这两点，就能理解为什么
Linux 命令行工具能用管道随意拼装。相关内容见 [管道](0185_Tools_Shell_Pipe.md) 与
[标准输入输出与重定向](0183_Tools_Shell_Redirect.md)。

## Unix 哲学要点

| 准则           | 含义             | 体现                 |
| ------------ | -------------- | ------------------ |
| 一个程序只做一件事并做好 | 功能单一，易测试易替换    | `sort`、`uniq`、`wc` |
| 程序之间能协同工作    | 输出可作为另一个程序的输入  | 管道 `\|`            |
| 处理文本流        | 文本是通用接口        | `grep`、`awk`、`sed` |
| 尽早做原型，及早重构   | 小步快跑           | Shell 脚本胶水         |
| 机制与策略分离      | 内核提供机制，策略交给用户态 | systemd、udev 规则    |

表中"体现"列是对应哲学在日常工具中的典型例子。

## 一切皆文件

``` mermaid
flowchart LR
    P["进程 read write"] --> VFS["VFS 统一文件接口"]
    VFS --> F["普通文件 ext4 xfs"]
    VFS --> D["设备文件 /dev/sda /dev/null"]
    VFS --> S["套接字 socket"]
    VFS --> PI["管道 FIFO"]
    VFS --> PR["伪文件系统 /proc /sys"]
```

图中：

  - 进程只面对**文件描述符**（fd），不关心背后是磁盘、设备还是网络。
  - **VFS（虚拟文件系统）** 把不同对象翻译为统一的 `read/write` 调用。
  - `/proc`、`/sys` 是把内核数据结构"伪装"成文件，读文件即读内核状态。

## 实际例子

``` bash
echo hello > /dev/null            # 写入"黑洞"设备
cat /proc/cpuinfo | head -5       # 读 CPU 信息，其实是内核生成的文本
ls -l /proc/self/fd               # 当前进程打开的所有 fd
echo 1 | sudo tee /proc/sys/vm/drop_caches   # 写文件即调内核参数
```

文件描述符 0/1/2 固定为标准输入、标准输出、标准错误。

## 例外

并非真的"一切"：网络设备（`eth0`）没有 `/dev` 节点，而是通过 socket 与 netlink
访问。该说法更准确的含义是"**一切都可以通过文件描述符类接口访问**"。

## Reference

  - [The Art of Unix
    Programming](http://www.catb.org/~esr/writings/taoup/html/)
  - `man 7 inode`、`man 2 open`
