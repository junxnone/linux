-----

| Title     | Tools Dev CrossCompile                               |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:35Z`                               |
| Updated @ | `2026-12-06T03:04:35Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/550) |

-----

# 交叉编译

**交叉编译**指在一种架构的机器（host）上构建在另一种架构（target）上运行的程序，例如在 x86 PC 上为 ARM
开发板编译。嵌入式、容器多架构镜像、内核开发都需要。

## 三元组

工具链名称遵循 `arch-vendor-os-abi`：

| 例                     | 含义                     |
| --------------------- | ---------------------- |
| `aarch64-linux-gnu`   | 64 位 ARM，Linux，glibc   |
| `arm-linux-gnueabihf` | 32 位 ARM，硬浮点           |
| `riscv64-linux-gnu`   | RISC-V 64              |
| `x86_64-w64-mingw32`  | 在 Linux 上编译 Windows 程序 |
| `aarch64-linux-musl`  | 使用 musl libc           |

术语：**build** 构建机器，**host** 运行产物的机器，**target** 产物生成代码的目标（编译器本身交叉时才用）。

## 获取工具链

``` bash
sudo apt install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu
aarch64-linux-gnu-gcc --version
# 其他来源：Linaro、Buildroot / Yocto 生成、crosstool-ng、clang --target
```

## 编译与验证

``` bash
aarch64-linux-gnu-gcc hello.c -o hello
file hello                       # ELF 64-bit LSB executable, ARM aarch64
qemu-aarch64 -L /usr/aarch64-linux-gnu ./hello    # 用 QEMU 用户态模拟运行
```

安装 `qemu-user-static` 与 `binfmt-support` 后，可以直接 `./hello` 运行异构二进制。

## sysroot 与依赖库

目标程序要链接**目标架构**的库，不能用宿主的。

``` mermaid
flowchart LR
    A["源码"] --> B["交叉编译器 aarch64-linux-gnu-gcc"]
    B --> C["链接 sysroot 中的目标架构 libc 与库"]
    C --> D["arm64 可执行文件"]
    D --> E["拷贝到开发板 运行"]
    F["x86 宿主库"] -.不能混用.-> C
```

图中：sysroot 是一棵"目标系统的根目录副本"，包含目标的头文件与库；常用 `--sysroot=/path/sysroot` 指定。

``` bash
aarch64-linux-gnu-gcc --sysroot=$SYSROOT -I$SYSROOT/usr/include app.c -L$SYSROOT/usr/lib -lfoo
# 多架构 Debian：直接安装目标架构的 -dev 包
sudo dpkg --add-architecture arm64
sudo apt install libssl-dev:arm64
```

## 构建系统

``` bash
# Autotools
./configure --host=aarch64-linux-gnu --prefix=/usr
# CMake 工具链文件
cmake -DCMAKE_TOOLCHAIN_FILE=aarch64.cmake ..
```

``` cmake
# aarch64.cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR aarch64)
set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)
set(CMAKE_FIND_ROOT_PATH /opt/sysroot-arm64)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
```

Go 与 Rust 更简单：`GOOS=linux GOARCH=arm64 go build`；`rustup target add
aarch64-unknown-linux-gnu`。

## 内核交叉编译

``` bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image dtbs modules
```

参见
[编译与安装内核](0355_Linux_Kernel_Build.md)、[pkg-config](0546_Tools_Dev_pkgconfig.md)
的 `PKG_CONFIG_SYSROOT_DIR`。

## 常见错误

  - 运行时 `cannot execute binary file: Exec format error`：架构不匹配。
  - `GLIBC_2.xx not found`：目标系统 glibc 比构建环境旧，需用旧 sysroot 或静态链接。

## Reference

  - [Debian Multiarch](https://wiki.debian.org/Multiarch/HOWTO)
  - [crosstool-ng](https://crosstool-ng.github.io/)
