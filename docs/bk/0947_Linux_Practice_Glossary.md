-----

| Title     | Linux Practice Glossary                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:35:23Z`                               |
| Updated @ | `2026-12-07T03:35:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/947) |

-----

# 术语表

Linux 常见术语与缩写，按字母排序（节选）。

| 术语             | 全称 / 含义                      |
| -------------- | ---------------------------- |
| ABI / API      | 应用二进制接口 / 应用编程接口             |
| ACL            | 访问控制列表，扩展 rwx 权限             |
| cgroup         | 控制组，资源限制与统计                  |
| COW            | Copy On Write 写时复制           |
| DKMS           | 动态内核模块支持，内核升级时自动重编译外部模块      |
| DMA            | 直接内存访问，设备不经 CPU 搬数据          |
| DTB / DTS      | 设备树二进制 / 源码                  |
| eBPF           | 内核内的安全可编程虚拟机                 |
| fd             | 文件描述符                        |
| FHS            | 文件系统层次标准（`/etc`、`/var` 等）    |
| GRUB           | 引导加载程序                       |
| initramfs      | 初始内存文件系统，挂载根目录前的早期用户空间       |
| inode          | 索引节点，保存文件元数据                 |
| IOMMU          | IO 内存管理单元，设备地址隔离与重映射         |
| IRQ / softirq  | 硬中断 / 软中断                    |
| KASLR          | 内核地址空间布局随机化                  |
| LVM            | 逻辑卷管理                        |
| MAC / DAC      | 强制 / 自主访问控制                  |
| MMU / TLB      | 内存管理单元 / 页表缓存                |
| namespace      | 命名空间，隔离视图                    |
| NUMA           | 非统一内存访问                      |
| OOM            | Out Of Memory，内存耗尽           |
| PAM            | 可插拔认证模块                      |
| PID 1          | 第一个用户态进程（systemd）            |
| RCU            | Read-Copy-Update 读多写少同步机制    |
| RT             | 实时（PREEMPT\_RT）              |
| slab           | 内核小对象分配器                     |
| SR-IOV         | 单根 IO 虚拟化                    |
| sysfs / procfs | 内核对象 / 进程信息的伪文件系统            |
| TTY / PTY      | 终端 / 伪终端                     |
| udev           | 用户态设备管理                      |
| VFS            | 虚拟文件系统层                      |
| VFIO           | 用户态设备直通框架                    |
| XDP            | eXpress Data Path，网卡驱动层高速包处理 |

对应的概念可在 [Linux
面试题](0943_Linux_Practice_InterviewQA.md)、[命令速查表](0945_Linux_Practice_CheatSheet.md)
中查看实际使用。

## Reference

  - Linux 内核文档 Documentation/
