-----

| Title     | Linux Install Kickstart                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:47:23Z`                               |
| Updated @ | `2026-12-06T02:47:23Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/487) |

-----

# Kickstart 与 preseed 自动安装

批量装机时不可能逐台点安装向导。**Kickstart**（RedHat 系）和 **preseed**（Debian
系）用一个应答文件，让安装程序无人值守完成分区、软件和账号配置。Ubuntu 新版服务器使用
**autoinstall**（基于 cloud-init）。

## 对比

| 项目  | Kickstart         | preseed         | autoinstall          |
| --- | ----------------- | --------------- | -------------------- |
| 发行版 | RHEL/Fedora/Rocky | Debian/旧 Ubuntu | Ubuntu 20.04+ Server |
| 文件  | `ks.cfg`          | `preseed.cfg`   | `user-data`（YAML）    |
| 触发  | 内核参数 `inst.ks=`   | `auto url=`     | `autoinstall` 内核参数   |

## Kickstart 示例

``` text
lang en_US.UTF-8
keyboard us
timezone Asia/Shanghai
rootpw --lock
user --name=ops --groups=wheel --password=ChangeMe --plaintext
network --bootproto=dhcp --hostname=node01
clearpart --all --initlabel
autopart --type=lvm
bootloader --location=mbr
%packages
@core
vim
%end
reboot
```

## preseed 示例

``` text
d-i debian-installer/locale string en_US
d-i netcfg/choose_interface select auto
d-i passwd/username string ops
d-i partman-auto/method string lvm
d-i partman/confirm boolean true
d-i pkgsel/include string openssh-server
```

## 流程

``` mermaid
flowchart LR
    A["PXE 或启动盘"] --> B["内核参数指定应答文件 URL"]
    B --> C["安装程序下载并解析"]
    C --> D["自动分区 装包 建用户"]
    D --> E["重启进入新系统"]
```

图中：应答文件通常放在 HTTP 服务器上，多机共用；配合 PXE 可实现裸机批量部署，见
[启动盘制作](0197_Linux_Install_BootUSB.md)。

## 校验与注意事项

  - Kickstart 可用 `ksvalidator ks.cfg` 检查语法。
  - 明文密码不应入库，改用哈希（`--iscrypted`）。
  - `clearpart --all` 会清空磁盘，务必在测试机验证。

## Reference

  - [Kickstart 文档](https://pykickstart.readthedocs.io/)
  - [Debian preseed](https://wiki.debian.org/DebianInstaller/Preseed)
