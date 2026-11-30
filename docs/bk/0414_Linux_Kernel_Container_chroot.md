-----

| Title     | Linux Kernel Container chroot                        |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T02:48:58Z`                               |
| Updated @ | `2026-11-30T02:48:58Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/414) |

-----

# chroot 与 pivot\_root

两个系统调用都能"改变根目录"：**`chroot`** 只改变**调用进程**看到的根 `/`，**`pivot_root`**
则切换**整个挂载命名空间**的根文件系统。`chroot` 常用于救援修复、构建环境；`pivot_root`（配合
mount 命名空间）是**容器**切换到镜像根的标准做法。命名空间见
[namespace](0411_Linux_Kernel_Container_Namespace.md)。

## chroot

``` bash
sudo chroot /mnt/newroot /bin/bash          # 以 /mnt/newroot 为根启动 bash
sudo chroot --userspec=alice:alice /srv/jail /usr/bin/app
```

``` c
chroot("/srv/jail");        // 把本进程（及之后的子进程）的根目录设为 /srv/jail
chdir("/");                 // 必须紧接着 chdir，否则工作目录仍在"牢笼"之外
execv("/bin/sh", argv);     // 此后路径解析都以新根为 /
```

原理：内核在进程的 `fs_struct`（见
[task\_struct](0367_Linux_Kernel_TaskStruct.md)）里把 `root` 指向新目录的
dentry；路径解析时，`/` 与 `..` 到达该根就**停住**（`..` 不能越过进程根），见
[VFS](0391_Linux_Kernel_VFS.md)。

要点：

  - **新根下必须有程序运行所需的一切**：可执行文件、动态库（`ldd` 查依赖，见
    [ldd](0124_Tools_ldd.md)）、`/dev`、`/proc` 等。
  - chroot **不创建新挂载点，也不影响其他进程**；仅改变路径解析的起点。
  - 需要 `CAP_SYS_CHROOT`，见
    [capabilities](0413_Linux_Kernel_Container_Capabilities.md)。

## 典型用途：救援与修复

Live U 盘启动后进入原系统修复引导、重置密码、修复包：

``` bash
sudo mount /dev/nvme0n1p2 /mnt
for d in dev dev/pts proc sys run; do sudo mount --bind /$d /mnt/$d; done      # 绑定虚拟文件系统
sudo cp /etc/resolv.conf /mnt/etc/resolv.conf                                   # 让 chroot 内能联网
sudo chroot /mnt /bin/bash
update-grub; grub-install /dev/nvme0n1; passwd alice                             # 见 GRUB、系统恢复与救援模式
exit
```

没有绑定
`/dev`、`/proc`、`/sys`，很多命令（`grub-install`、`update-initramfs`、`mount`）会失败，见
[系统恢复与救援模式](0294_Linux_Backup_Recovery.md)、[GRUB](0360_Linux_Boot_GRUB.md)、[initramfs](0361_Linux_Boot_initramfs.md)。其他用途：debootstrap
构建最小系统、交叉编译/打包的干净环境（`schroot`、`mock`、`pbuilder`）、旧程序的兼容环境。

## chroot 不是安全边界

``` mermaid
flowchart TD
    A["进程在 chroot 内 且有 root 权限 CAP_SYS_CHROOT"] --> B["再调用 chroot 到一个子目录 保留指向外部的 cwd"]
    B --> C["用 .. 逐级向上越过原根 → 逃出牢笼"]
```

图中：

  - 经典逃逸：root 进程在 chroot 内再次 `chroot("sub")`，此前打开的目录 fd 或 cwd 仍在新根之外，用
    `chdir("..")` 反复上行即可到达真正的根。
  - 即使不逃逸，chroot 内的 root 还能 `mount`、访问设备节点（`mknod /dev/sda`）、`ptrace`
    外部进程（共享 PID 命名空间）、使用 `/proc/1/root`。
  - 结论：**chroot 只改路径视图，不隔离进程、网络、IPC、用户、能力**；要隔离需要命名空间 + 能力裁剪 + seccomp，见
    [seccomp](0366_Linux_Kernel_seccomp.md)、[系统加固](0290_Security_Hardening.md)。非
    root 进程在严格的 chroot 内（且无设备/setuid 程序）较难逃逸，但这不是设计保证。

## pivot\_root

``` c
pivot_root("/newroot", "/newroot/oldroot");    // 把当前挂载命名空间的根换成 /newroot，旧根挂到 /newroot/oldroot
umount2("/oldroot", MNT_DETACH);               // 然后卸载并移除旧根
```

``` bash
# 概念演示（在新 mount 命名空间里，见 namespace 文章）
sudo unshare --mount --pid --fork bash
mount --bind /srv/rootfs /srv/rootfs            # new_root 必须是一个挂载点
mkdir -p /srv/rootfs/oldroot
cd /srv/rootfs && pivot_root . oldroot
umount -l /oldroot && rmdir /oldroot
exec chroot / /bin/sh                            # 让进程根与命名空间根一致
```

| 对比   | `chroot`                           | `pivot_root`                                                   |
| ---- | ---------------------------------- | -------------------------------------------------------------- |
| 作用对象 | **调用进程**的 `fs->root`               | 当前**挂载命名空间**的根挂载点（所有该命名空间内进程）                                  |
| 旧根   | 仍存在且可达（`/proc/<pid>/root`、已打开的 fd） | 可以**卸载掉**，彻底脱离旧根                                               |
| 条件   | `CAP_SYS_CHROOT`                   | `CAP_SYS_ADMIN`，`new_root` 必须是挂载点，`put_old` 在其下，且不能是 shared 传播 |
| 用途   | 救援、构建环境、简易隔离                       | **容器、initramfs 切换根**（`switch_root` 基于类似机制）、系统启动                |
| 安全性  | 弱，易逃逸                              | 配合 mount ns 卸载旧根后，**旧根已不可达**，更可靠                               |

流程：`unshare(CLONE_NEWNS)` → 把镜像根（overlayfs 联合挂载，见
[镜像与容器](0296_Linux_Container_Docker_Image.md)）bind 成挂载点 →
`pivot_root` → 卸载旧根 → 挂载 `/proc`、`/sys`、`/dev` → 丢能力/过滤 seccomp → `exec`
容器入口。runc 正是这样做的（早期曾因 chroot 方式出现逃逸问题）。

## initramfs 与 switch\_root

启动时内核先用 initramfs 作临时根，挂好真实根后用 **`switch_root`**（先挪挂载点、`chroot` 到新根、删除旧
initramfs 内容以释放内存）切换，因为 initramfs 是 rootfs（不能被 `pivot_root`/卸载），见
[initramfs](0361_Linux_Boot_initramfs.md)、[init 与
systemd](0362_Linux_Boot_Init.md)。

## 排错与观察

``` bash
ls -l /proc/<pid>/root                         # 进程的根目录（chroot/容器的根），可用来在宿主机上访问容器文件
sudo ls /proc/<pid>/root/etc/
readlink /proc/self/root
findmnt -o TARGET,PROPAGATION                  # 传播属性（pivot_root 需要 private）
cat /proc/self/mountinfo | head                # 根挂载信息，见 proc 与 sys 文件系统
sudo ldd /srv/jail/bin/app 2>&1 | head         # 检查是否缺库
```

## 常见问题

1.  **chroot 后 `bash: command not found`/`No such
    file`**：新根里没有该程序或其动态链接器/库。
2.  **`chroot: failed to run command '/bin/bash': No such file or
    directory`**：同上，常是缺 `/lib64/ld-linux-x86-64.so.2`。
3.  **chroot 内没有网络/DNS**：复制 `/etc/resolv.conf`；网络命名空间与宿主共享。
4.  **`pivot_root: Invalid argument`**：new\_root 不是挂载点，或父挂载为 shared，或
    put\_old 不在 new\_root 下；先 `mount --make-rprivate /`。
5.  **能当沙箱用吗**：不能单独使用，见上；用容器/命名空间/seccomp 组合。
6.  **`systemd-nspawn`/`bwrap`/`firejail`**：提供更完整的轻量隔离，替代手工 chroot。

## 相关文章

  - [namespace](0411_Linux_Kernel_Container_Namespace.md)
  - [系统恢复与救援模式](0294_Linux_Backup_Recovery.md)
  - [镜像与容器](0296_Linux_Container_Docker_Image.md)
  - [initramfs](0361_Linux_Boot_initramfs.md)
