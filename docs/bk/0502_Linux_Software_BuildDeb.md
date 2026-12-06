-----

| Title     | Linux Software BuildDeb                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T02:51:22Z`                               |
| Updated @ | `2026-12-06T02:51:22Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/502) |

-----

# 构建 deb 包

把自己的程序或脚本打成 `.deb`，可以用 `apt`/`dpkg` 统一安装、升级、卸载。软件包管理基础见
[dpkg](0206_Tools_OS_dpkg.md) 与 [APT 包管理](0015_Ubuntu_APT.md)。

## 最小 deb（手工）

目录结构：

``` text
hello_1.0_amd64/
├── DEBIAN/
│   └── control
└── usr/local/bin/hello
```

``` text
# DEBIAN/control
Package: hello
Version: 1.0
Section: utils
Priority: optional
Architecture: amd64
Depends: bash
Maintainer: Your Name <you@example.com>
Description: Hello demo package
```

``` bash
chmod 755 hello_1.0_amd64/usr/local/bin/hello
dpkg-deb --build --root-owner-group hello_1.0_amd64
dpkg-deb -I hello_1.0_amd64.deb     # 查看控制信息
dpkg-deb -c hello_1.0_amd64.deb     # 查看文件列表
sudo apt install ./hello_1.0_amd64.deb
```

## 控制脚本

| 文件         | 触发时机           |
| ---------- | -------------- |
| `preinst`  | 解包前            |
| `postinst` | 解包后（创建用户、启动服务） |
| `prerm`    | 删除前（停止服务）      |
| `postrm`   | 删除后（清理）        |

## 正式打包（debhelper）

``` mermaid
flowchart LR
    A["上游源码"] --> B["debian/ 目录 control rules changelog"]
    B --> C["dpkg-buildpackage"]
    C --> D["debhelper 编译 安装 打包"]
    D --> E[".deb .changes 源码包"]
    E --> F["lintian 检查 签名上传"]
```

图中：`debian/rules` 是 Makefile，驱动 `dh` 序列完成各阶段，产物既有二进制包也有源码包。

``` bash
sudo apt install build-essential devscripts debhelper dh-make
dh_make --createorig -s -y        # 生成 debian/ 模板
dpkg-buildpackage -us -uc -b      # 不签名，仅二进制
lintian ../hello_1.0_amd64.deb    # 规范检查
```

## 工具

  - `fpm`：用一条命令把目录、gem、pip 包打成 deb/rpm。
  - `checkinstall`：监控 `make install` 自动生成包，见
    [源码编译](0208_Linux_Build_Source.md)。
  - 用 `sbuild`/`pbuilder` 在干净 chroot 中构建以验证依赖。

## Reference

  - [Debian 新维护者指南](https://www.debian.org/doc/manuals/maint-guide/)
  - [Debian Policy](https://www.debian.org/doc/debian-policy/)
