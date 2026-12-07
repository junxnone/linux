-----

| Title     | Tools Dev pkgconfig                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:05Z`                               |
| Updated @ | `2026-12-07T04:03:50Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/546) |

-----

# pkg-config

编译用到第三方库时，需要正确的头文件路径（`-I`）、库路径（`-L`）和链接库（`-l`）。`pkg-config` 根据库自带的 `.pc`
描述文件，输出这些编译参数，避免手写和硬编码路径。

## 使用

``` bash
pkg-config --cflags --libs openssl
# -I/usr/include/x86_64-linux-gnu -lssl -lcrypto
gcc main.c $(pkg-config --cflags --libs glib-2.0) -o main
pkg-config --modversion zlib          # 版本
pkg-config --exists 'libpng >= 1.6' && echo ok
pkg-config --list-all | grep -i gtk
pkg-config --variable=prefix openssl
pkg-config --static --libs libcurl    # 静态链接所需的全部依赖
```

| 选项                               | 含义              |
| -------------------------------- | --------------- |
| `--cflags`                       | 编译参数（`-I`、`-D`） |
| `--libs`                         | 链接参数（`-L`、`-l`） |
| `--modversion`                   | 版本              |
| `--exists` / `--atleast-version` | 检查存在与版本         |
| `--static`                       | 包含私有依赖，用于静态链接   |
| `--variable=`                    | 读取 `.pc` 中的变量   |

## .pc 文件

``` text
# /usr/lib/pkgconfig/mylib.pc
prefix=/usr/local
libdir=${prefix}/lib
includedir=${prefix}/include

Name: mylib
Description: My library
Version: 1.2.0
Requires: zlib >= 1.2
Libs: -L${libdir} -lmylib
Libs.private: -lm
Cflags: -I${includedir}/mylib
```

## 搜索路径

``` bash
pkg-config --variable pc_path pkg-config
echo $PKG_CONFIG_PATH
export PKG_CONFIG_PATH=/opt/foo/lib/pkgconfig:$PKG_CONFIG_PATH    # 添加自定义安装路径
```

`.pc` 文件通常在
`/usr/lib/pkgconfig`、`/usr/lib/x86_64-linux-gnu/pkgconfig`、`/usr/share/pkgconfig`。开发包（`*-dev`、`*-devel`）才带
`.pc`。

## 在构建系统中

``` make
CFLAGS  += $(shell pkg-config --cflags gtk4)
LDLIBS  += $(shell pkg-config --libs gtk4)
```

``` cmake
find_package(PkgConfig REQUIRED)
pkg_check_modules(GLIB REQUIRED glib-2.0)
target_link_libraries(app PRIVATE ${GLIB_LIBRARIES})
target_include_directories(app PRIVATE ${GLIB_INCLUDE_DIRS})
```

对应 [Makefile
编写](0545_Tools_Dev_Makefile.md)、[cmake](0245_Tools_cmake.md)。

## 交叉编译

``` bash
export PKG_CONFIG_LIBDIR=$SYSROOT/usr/lib/pkgconfig:$SYSROOT/usr/share/pkgconfig
export PKG_CONFIG_SYSROOT_DIR=$SYSROOT
```

## 解析流程

``` mermaid
flowchart LR
    A["pkg-config --cflags --libs foo"] --> B["在 PKG_CONFIG_PATH 与默认目录找 foo.pc"]
    B --> C["递归解析 Requires 依赖"]
    C --> D["合并并去重 Cflags 与 Libs"]
    D --> E["输出到命令行"]
```

图中：它会沿着 `Requires` 递归收集依赖，所以只需要指定顶层库名。

## 常见错误

  - `Package xxx was not found`：未安装 `-dev` 包或 `PKG_CONFIG_PATH` 不含 `.pc`
    所在目录。
  - 编译通过但运行找不到 `.so`：见 [动态库与
    LD\_LIBRARY\_PATH](0551_Tools_Dev_SharedLib.md)。

## Reference

  - [pkg-config
    指南](https://people.freedesktop.org/~dbn/pkg-config-guide.html)
