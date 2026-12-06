-----

| Title     | Linux Embedded Toolchain                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:40:13Z`                               |
| Updated @ | `2026-12-06T04:40:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/872) |

-----

# 交叉编译工具链

嵌入式开发需要在 **x86 主机**上编译出能在 **ARM/RISC-V/MIPS
目标**上运行的程序，需要一套**交叉编译工具链**：**编译器（gcc/clang）+
binutils + C 库（glibc/musl/uClibc-ng）+ 内核头文件 + 调试器**。使用方法见
[交叉编译](0550_Tools_Dev_CrossCompile.md)，本文讲**如何获得与构建**工具链。

## 组成

``` mermaid
flowchart LR
    A["Linux 内核头文件 UAPI"] --> B["binutils as ld objdump"]
    B --> C["GCC 第一阶段 无 libc 的 bootstrap 编译器"]
    C --> D["C 库 glibc 或 musl 或 uClibc-ng 用 stage1 编译"]
    D --> E["GCC 最终 带 libc 支持 C C++"]
    E --> F["gdb gdbserver 可选"]
```

图中：因为**编译 libc 需要编译器，而编译器的 C++/运行库又需要 libc**，所以 GCC
要经过\*\*两阶段（甚至三阶段）\*\*构建；这是交叉工具链构建复杂的根本原因。

| 概念                | 说明                                                                          |
| ----------------- | --------------------------------------------------------------------------- |
| **三元组（triplet）**  | `aarch64-linux-gnu`、`arm-linux-gnueabihf`、`riscv64-linux-musl`：架构-厂商-系统-ABI |
| **sysroot**       | 目标系统的头文件与库（`--sysroot=`），链接用**目标架构**的库                                      |
| build/host/target | 构建机、运行编译器的机器、编译产物的目标；**Canadian cross**：三者不同                                |
| ABI               | `gnueabi`（软浮点）、`gnueabihf`（**硬浮点**）、`musl`；与目标 rootfs 的 libc 必须一致           |
| CPU 调优            | `-mcpu=cortex-a72 -mfpu=neon-fp-armv8 -march=armv8-a+crc`                   |

## 获取方式

| 方式                                 | 命令/说明                                                                                                                                                                          | 适合                                            |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| **发行版包**                           | `apt install gcc-aarch64-linux-gnu g++-arm-linux-gnueabihf`                                                                                                                    | 快速、通用目标（glibc）                                |
| **预编译**                            | ARM GNU Toolchain、Linaro、Bootlin toolchains（`toolchains.bootlin.com`，glibc/musl/uClibc 多版本）                                                                                    | 快速，版本固定                                       |
| **crosstool-NG**                   | `ct-ng aarch64-unknown-linux-gnu && ct-ng menuconfig && ct-ng build`                                                                                                           | 自定义版本/选项                                      |
| **Buildroot / Yocto / OpenWrt 自带** | 构建系统自动构建工具链，保证与 rootfs 一致，见 [Buildroot](0471_Linux_Embedded_Buildroot.md)、[Yocto recipe 与 layer](0870_Linux_Embedded_YoctoRecipe.md)、[OpenWrt](0871_Linux_Embedded_OpenWrt.md) | 项目内统一                                         |
| **LLVM/clang**                     | `clang --target=aarch64-linux-gnu --sysroot=...`；无需单独构建多套编译器                                                                                                                   | 见 [clang 与 LLVM](0548_Tools_Dev_clangLLVM.md) |
| **Zig cc**                         | `zig cc -target aarch64-linux-musl`：自带 libc 的便携交叉编译                                                                                                                            | 快速静态编译                                        |
| **Docker 多架构**                     | `buildx` + QEMU binfmt                                                                                                                                                         | CI                                            |

## crosstool-NG 示例

``` bash
sudo apt install build-essential gperf bison flex texinfo help2man gawk libtool-bin unzip
git clone https://github.com/crosstool-ng/crosstool-ng ; cd crosstool-ng ; ./bootstrap && ./configure --enable-local && make
./ct-ng list-samples | grep aarch64 ; ./ct-ng aarch64-unknown-linux-gnu
./ct-ng menuconfig                                   # 选 C 库版本（glibc 2.31 需匹配目标）、内核头版本、GCC 版本、GDB
./ct-ng build                                        # 数十分钟；输出 ~/x-tools/aarch64-unknown-linux-gnu/
export PATH=$HOME/x-tools/aarch64-unknown-linux-gnu/bin:$PATH
aarch64-unknown-linux-gnu-gcc --version ; aarch64-unknown-linux-gnu-gcc -print-sysroot
```

## 选择 C 库

| C 库           | 大小 | 特点           | 适用                                                                     |
| ------------- | -- | ------------ | ---------------------------------------------------------------------- |
| **glibc**     | 大  | 最兼容、功能全、性能好  | 通用嵌入式 Linux、含复杂软件                                                      |
| **musl**      | 小  | 简洁、静态链接友好、严格 | 容器（Alpine）、OpenWrt、静态可执行，见 [Alpine Linux](0480_Linux_Distro_Alpine.md) |
| **uClibc-ng** | 小  | 面向无 MMU 或小设备 | 老嵌入式                                                                   |
| **bionic**    | —  | Android      | Android                                                                |

**目标上的 libc 版本必须不低于工具链构建时用的版本**（符号版本向前兼容，向后不兼容：`GLIBC_2.34 not
found`）。构建用较**老**的 glibc（如 2.17/2.28）可获得最大的目标兼容性。

## 使用与验证

``` bash
aarch64-linux-gnu-gcc -O2 hello.c -o hello && file hello                # ELF 64-bit LSB, ARM aarch64
aarch64-linux-gnu-readelf -d hello | grep -E 'NEEDED|interpreter' ; aarch64-linux-gnu-readelf -A hello       # 依赖库、ABI 属性
qemu-aarch64 -L /usr/aarch64-linux-gnu ./hello                          # QEMU 用户态模拟运行
aarch64-linux-gnu-gcc -static hello.c -o hello-static                   # 静态链接减少对目标 libc 的依赖
```

构建系统接入：CMake toolchain 文件、Autotools `--host=aarch64-linux-gnu`、Meson
cross file、Rust `--target aarch64-unknown-linux-gnu`+linker，细节见
[交叉编译](0550_Tools_Dev_CrossCompile.md)、[cmake](0245_Tools_cmake.md)。内核交叉编译
`make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-`，见
[编译与安装内核](0355_Linux_Kernel_Build.md)。

## 常见问题

| 现象                                              | 处理                                                                                                     |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| 目标上运行 `GLIBC_x.y not found`                     | 目标 glibc 太旧：用旧工具链/静态/musl，或升级目标                                                                        |
| `cannot execute binary file: Exec format error` | 架构不匹配或解释器路径不存在（`readelf -l` 看 `/lib/ld-linux-aarch64.so.1`）                                            |
| `No such file or directory` 但文件存在               | 动态链接器（ld.so）缺失                                                                                         |
| 硬浮点/软浮点混用                                       | `arm-linux-gnueabi` vs `gnueabihf` 不兼容                                                                 |
| 链接了宿主库                                          | 缺 `--sysroot`/`PKG_CONFIG_SYSROOT_DIR`，见 [pkg-config](0546_Tools_Dev_pkgconfig.md)                     |
| 调试                                              | `gdbserver :1234 ./app` 在目标，`aarch64-linux-gnu-gdb` 或 `gdb-multiarch` 在主机连接，见 [gdb](0243_Tools_gdb.md) |

## Reference

  - [crosstool-NG](https://crosstool-ng.github.io/)
  - [Bootlin Toolchains](https://toolchains.bootlin.com/)
