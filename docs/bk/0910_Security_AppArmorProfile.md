-----

| Title     | Security AppArmorProfile                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:26:34Z`                               |
| Updated @ | `2026-12-07T04:02:02Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/910) |

-----

# AppArmor profile

**AppArmor** 是基于**路径**的强制访问控制（MAC，Ubuntu/SUSE/Debian 默认）：为每个程序写一份
**profile**，限制其可访问的**文件、网络、capabilities、信号**。比 SELinux 简单易读。原理见 [SELinux
与 AppArmor 原理](0416_Linux_Kernel_Security_MAC.md)、[SELinux 与
AppArmor](0288_Security_SELinux.md)。

## 模式与命令

``` bash
sudo aa-status ; sudo apt install apparmor-utils apparmor-profiles
sudo aa-genprof /usr/sbin/myd                 # 交互式：运行程序，按日志生成 profile
sudo aa-logprof                               # 根据 DENIED 日志补充规则
sudo aa-enforce /etc/apparmor.d/usr.sbin.myd ; sudo aa-complain /etc/apparmor.d/usr.sbin.myd    # 强制 / 仅记录（学习模式）
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.myd      # 加载/重载
sudo aa-disable ... ; journalctl -k | grep -i 'apparmor="DENIED"'
```

## profile 语法

``` text
#include <tunables/global>
/usr/sbin/myd {
  #include <abstractions/base>
  capability net_bind_service,
  network inet stream,
  /etc/myd/** r,                  # 读
  /var/lib/myd/** rwk,            # 读写+加锁
  /var/log/myd.log a,             # 只追加
  /usr/sbin/myd mr,               # 映射可执行
  /bin/sh Cx -> sh,               # 子 profile
  deny /etc/shadow r,
  owner /home/*/.config/myd/** rw,
}
```

| 权限                                               | 含义                            |
| ------------------------------------------------ | ----------------------------- |
| `r w a x k l m`                                  | 读、写、追加、执行、锁、链接、mmap 可执行       |
| `ix`/`px`/`Px`/`ux`/`Cx`                         | 执行继承/切换 profile/不受限/子 profile |
| `capability`、`network`、`signal`、`ptrace`、`mount` | 其他资源                          |
| glob                                             | `*`（不跨 `/`）、`**`（跨目录）         |

## 要点

  - **默认拒绝**未列出的访问；日志里 `apparmor="DENIED" operation="open" name="/x"
    requested_mask="r"` 指明缺什么。
  - **先 complain 模式跑全业务，再 enforce**；对容器：Docker 默认 `docker-default`
    profile，自定义 `--security-opt apparmor=profile`，见 [Docker
    基础](0295_Linux_Container_Docker.md)。
  - systemd：`AppArmorProfile=`；Snap 严格依赖。
  - 与 SELinux 对比：路径 vs 标签；配置简单 vs 表达力强；内核 LSM 栈见
    [LSM](0415_Linux_Kernel_Security_LSM.md)。
  - 与 [seccomp
    profile](0922_Security_seccompProfile.md)、[Landlock](0774_Linux_Kernel_Landlock.md)
    叠加使用。

## Reference

  - [AppArmor
    文档](https://gitlab.com/apparmor/apparmor/-/wikis/Documentation)
