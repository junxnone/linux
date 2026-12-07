-----

| Title     | Linux Embedded YoctoRecipe                           |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:39:58Z`                               |
| Updated @ | `2026-12-07T03:49:08Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/870) |

-----

# Yocto recipe 与 layer

Yocto
用**配方（recipe，`.bb`）**描述**如何获取、配置、编译、安装、打包**一个软件，用**层（layer）**组织配方，用
**BitBake** 执行任务，构建出**定制的嵌入式 Linux 发行版**。入门见
[Yocto](0084_Linux_Yocto.md)。

## 结构

``` mermaid
flowchart TD
    A["build/ 构建目录 conf/local.conf bblayers.conf"] --> B["layers meta-poky meta-openembedded meta-vendor meta-myapp"]
    B --> C["recipes-*/ 目录 下 .bb .bbappend 文件"]
    C --> D["BitBake 解析依赖图 执行 fetch unpack patch configure compile install package"]
    D --> E["tmp/deploy 镜像 rootfs SDK 包 feed"]
```

图中：**layer** 是配方、配置、类（`.bbclass`）、补丁的集合（目录以 `meta-` 开头）；`bblayers.conf`
列出启用的层；BitBake 解析所有配方并按依赖执行任务。

| 层类型       | 例子                                                   | 作用            |
| --------- | ---------------------------------------------------- | ------------- |
| 核心        | `meta`（OpenEmbedded-Core）、`meta-poky`                | 基础配方与发行版      |
| BSP（板级支持） | `meta-raspberrypi`、`meta-ti`、`meta-freescale`、厂商     | 内核/引导/固件/机器配置 |
| 软件        | `meta-openembedded`、`meta-qt5`、`meta-virtualization` | 额外软件          |
| 自己的层      | `meta-mycompany`                                     | 私有应用、定制配置     |

## 配方示例

``` bitbake
# meta-mycompany/recipes-apps/hello/hello_1.0.bb
SUMMARY = "Hello demo"
DESCRIPTION = "A simple C program"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "git://github.com/me/hello.git;protocol=https;branch=main \
           file://0001-fix-build.patch \
           file://hello.service"
SRCREV = "0123456789abcdef0123456789abcdef01234567"
S = "${WORKDIR}/git"

DEPENDS = "zlib"                      # 编译时依赖
RDEPENDS:${PN} = "bash"                # 运行时依赖
inherit cmake systemd                  # 继承类：cmake 自动提供 do_configure/do_compile/do_install

SYSTEMD_SERVICE:${PN} = "hello.service"
do_install:append() {
    install -d ${D}${systemd_system_unitdir}
    install -m 0644 ${WORKDIR}/hello.service ${D}${systemd_system_unitdir}/
}
FILES:${PN} += "${systemd_system_unitdir}/hello.service"
```

关键变量：

| 变量                                | 含义                                                                                               |
| --------------------------------- | ------------------------------------------------------------------------------------------------ |
| `SRC_URI` / `SRCREV`              | 源码来源与固定版本（`file://` 本地补丁，`git://`、`https://`）                                                    |
| `S`、`B`、`D`、`WORKDIR`             | 源码、构建、安装暂存（`${D}` 是**目标 rootfs 暂存目录**）、工作目录                                                      |
| `DEPENDS` / `RDEPENDS:${PN}`      | 构建期依赖 / 运行期依赖（**包名**）                                                                            |
| `PROVIDES`、`PREFERRED_PROVIDER_*` | 虚拟提供者（如 `virtual/kernel`）                                                                        |
| `inherit`                         | 类：`cmake`、`autotools`、`meson`、`systemd`、`useradd`、`update-rc.d`、`kernel`、`module`（内核模块）          |
| `FILES:${PN}`                     | 打入包的文件                                                                                           |
| `PACKAGECONFIG`                   | 可选特性开关                                                                                           |
| `PV`、`PR`、`PN`                    | 版本、修订、名称                                                                                         |
| 任务                                | `do_fetch/unpack/patch/configure/compile/install/package`；可 `do_xxx:append()`、`:prepend()`、自定义任务 |

## bbappend：不改原配方做定制

``` bitbake
# meta-mycompany/recipes-core/busybox/busybox_%.bbappend
FILESEXTRAPATHS:prepend := "${THISDIR}/files:"
SRC_URI += "file://extra.cfg"                       # 追加内核/BusyBox 配置片段
```

`%` 匹配任意版本。也可以追加补丁、修改变量，**避免 fork 上游层**，便于升级。

## 使用

``` bash
git clone -b scarthgap git://git.yoctoproject.org/poky ; cd poky ; source oe-init-build-env build
bitbake-layers show-layers ; bitbake-layers create-layer ../meta-mycompany ; bitbake-layers add-layer ../meta-mycompany
bitbake -c listtasks hello ; bitbake hello ; bitbake core-image-minimal         # 构建配方 / 镜像
bitbake -c devshell hello                                                       # 进入构建环境手工调试
bitbake -e hello | grep ^S= ; bitbake -g hello && cat pn-buildlist             # 查看变量 / 依赖图
devtool add hello https://github.com/me/hello.git ; devtool modify hello ; devtool build hello ; devtool finish hello ../meta-mycompany    # 开发辅助
oe-pkgdata-util find-path /usr/bin/hello ; bitbake -c cleansstate hello         # 清缓存
```

**sstate-cache**（共享状态缓存）加速重编；`DL_DIR` 下载缓存；`local.conf` 里设置
`MACHINE`、`DISTRO`、`IMAGE_INSTALL:append = "
hello"`、`PACKAGE_CLASSES`。

## 层设计建议

| 建议                                                    | 说明                                                                                                     |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 层命名与优先级                                               | `BBFILE_PRIORITY`；`LAYERSERIES_COMPAT` 声明兼容的 Yocto 版本                                                  |
| **不要修改上游层**，用 `.bbappend` 与 `PREFERRED_VERSION`       | 便于更新                                                                                                   |
| 机器（`conf/machine/*.conf`）与发行版（`conf/distro/*.conf`）分离 |                                                                                                        |
| 镜像配方（`recipes-core/images/*.bb`）                      | 定义 rootfs 包含什么（`IMAGE_INSTALL`、`IMAGE_FEATURES`）                                                       |
| 版本固定                                                  | 使用 `kas`/`repo`/`bitbake-setup` 锁定各层 commit，保证可重复构建                                                    |
| 许可合规                                                  | `LICENSE`、`LIC_FILES_CHKSUM`，生成 SBOM（`create-spdx`），见 [SBOM](0918_Security_SBOM.md)                    |
| 内核/模块                                                 | `linux-yocto` 配方，`KERNEL_FEATURES`、配置片段；外部模块用 `inherit module`，见 [最小内核模块](0424_Driver_Module_Hello.md) |

## 常见问题

| 现象                                   | 原因                                                                                       |
| ------------------------------------ | ---------------------------------------------------------------------------------------- |
| `Nothing PROVIDES xxx`               | 缺少层/拼写，`bitbake-layers show-recipes xxx`                                                 |
| `do_fetch` 失败                        | 网络/镜像：设置 `SOURCE_MIRROR_URL`、`INHERIT += "own-mirrors"`、`BB_NO_NETWORK`                  |
| `QA Issue: ... installed-vs-shipped` | `do_install` 的文件没在 `FILES` 里，或反之                                                         |
| `LIC_FILES_CHKSUM` 不匹配               | 上游许可证变更，需确认后更新 md5/sha256                                                                |
| 目标上缺库                                | `RDEPENDS` 未声明                                                                           |
| 构建很慢                                 | 使用 sstate 镜像、`BB_NUMBER_THREADS`、`PARALLEL_MAKE`，见 [ccache](0547_Tools_Dev_ccache.md) 思路 |
| 交叉编译问题                               | 使用配方环境 `${CC}`、`${STAGING_DIR_TARGET}`，见 [交叉编译](0550_Tools_Dev_CrossCompile.md)          |

相关：[Yocto 静态
IP](0085_Linux_Yocto_SetStaticIP.md)、[Buildroot](0471_Linux_Embedded_Buildroot.md)、[BSP](0473_Linux_Embedded_BSP.md)、[OTA
升级 RAUC 与 SWUpdate](0874_Linux_Embedded_OTA.md)。

## Reference

  - [Yocto Project 文档](https://docs.yoctoproject.org/)
  - [BitBake 用户手册](https://docs.yoctoproject.org/bitbake/)
