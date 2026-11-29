-----

| Title     | Tools cmake                                          |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:33Z`                               |
| Updated @ | `2026-11-29T16:28:33Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/245) |

-----

# cmake

CMake 是跨平台的**构建系统生成器**：你用 `CMakeLists.txt` 描述项目（源文件、依赖、编译选项），CMake 生成
Makefile 或 Ninja 文件，再由 make/ninja 去编译。它是 C/C++ 项目的事实标准，大量开源项目需要用它构建。

## 构建流程

``` mermaid
flowchart LR
    A["CMakeLists.txt"] -->|"cmake -S . -B build 配置/生成"| B["build/ 下的 Makefile 或 build.ninja"]
    B -->|"cmake --build build"| C["make / ninja 调用编译器"]
    C --> D["可执行文件与库"]
    D -->|"cmake --install build"| E["安装到前缀目录"]
```

图中：

  - 配置阶段：CMake 检查编译器、依赖库，生成构建文件，产物都放在独立的 `build/` 目录。
  - 构建阶段：交给底层构建工具（make、Ninja），见 [gcc 与 make](0242_Tools_gcc.md)。
  - 关键结论：**源码外构建（out-of-source）**，清理时直接删除 `build/` 即可，不污染源码目录。

## 常用命令

``` bash
cmake -S . -B build                                  # 配置：源码目录 . ，构建目录 build
cmake -S . -B build -G Ninja                         # 使用 Ninja
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release       # 构建类型
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=$HOME/.local
cmake --build build -j"$(nproc)"                     # 构建
cmake --build build --target clean
cmake --install build                                # 安装
ctest --test-dir build --output-on-failure           # 运行测试
cmake -LH build | less                               # 列出可配置选项及说明
```

构建类型：

| 类型               | 默认编译选项            | 用途                            |
| ---------------- | ----------------- | ----------------------------- |
| `Debug`          | `-g -O0`          | 调试，见 [gdb](0243_Tools_gdb.md) |
| `Release`        | `-O3 -DNDEBUG`    | 发布                            |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | 优化并保留调试信息，便于性能分析              |
| `MinSizeRel`     | `-Os`             | 体积最小                          |

## 最小的 CMakeLists.txt

``` cmake
cmake_minimum_required(VERSION 3.16)
project(demo VERSION 1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)      # 生成 compile_commands.json 供编辑器使用

add_library(util src/util.cpp)
target_include_directories(util PUBLIC include)

add_executable(app src/main.cpp)
target_link_libraries(app PRIVATE util)
target_compile_options(app PRIVATE -Wall -Wextra)

install(TARGETS app RUNTIME DESTINATION bin)
```

核心概念：

| 命令                                                          | 作用                |
| ----------------------------------------------------------- | ----------------- |
| `project()`                                                 | 声明项目与语言           |
| `add_executable()` / `add_library()`                        | 定义目标（可执行文件 / 库）   |
| `target_link_libraries()`                                   | 声明目标之间的依赖         |
| `target_include_directories()`                              | 头文件目录             |
| `target_compile_options()` / `target_compile_definitions()` | 编译选项 / 宏          |
| `find_package()`                                            | 查找系统中安装的第三方库      |
| `option()`                                                  | 提供用户可配置的开关        |
| `install()`                                                 | 定义安装规则            |
| `add_subdirectory()`                                        | 引入子目录的 CMakeLists |

`PUBLIC` / `PRIVATE` / `INTERFACE` 决定属性是否**传递给依赖本目标的使用者**：PRIVATE
仅自己用，PUBLIC 自己和使用者都用，INTERFACE 仅使用者用。

## 使用第三方库

``` cmake
find_package(OpenSSL REQUIRED)
target_link_libraries(app PRIVATE OpenSSL::SSL OpenSSL::Crypto)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GLIB REQUIRED glib-2.0)
target_link_libraries(app PRIVATE ${GLIB_LIBRARIES})
target_include_directories(app PRIVATE ${GLIB_INCLUDE_DIRS})

include(FetchContent)                       # 构建时自动下载依赖
FetchContent_Declare(fmt GIT_REPOSITORY https://github.com/fmtlib/fmt GIT_TAG 10.2.1)
FetchContent_MakeAvailable(fmt)
target_link_libraries(app PRIVATE fmt::fmt)
```

找不到包时，设置 `-DCMAKE_PREFIX_PATH=/opt/xxx`
指定搜索路径；需要先安装开发包（`-dev`/`-devel`），见
[dpkg](0206_Tools_OS_dpkg.md)。

## 从源码安装别人的 CMake 项目

``` bash
git clone https://github.com/example/project && cd project
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/.local
cmake --build build -j"$(nproc)"
sudo cmake --install build        # 或装到 $HOME/.local 不需要 sudo
```

与 Autotools 流程的对照见 [源码编译](0208_Linux_Build_Source.md)。

## 常见问题

1.  **`CMake Error: ... could not find package configuration
    file`**：缺少开发包，或需 `CMAKE_PREFIX_PATH`。
2.  **修改了 CMake 选项不生效**：缓存在 `build/CMakeCache.txt`，删除 `build/` 重新配置，或
    `cmake -U` 清除变量。
3.  **`cmake_minimum_required` 版本太低**：升级 CMake（`pip install cmake`
    或官方安装包）。
4.  **想看真实编译命令**：`cmake --build build -v` 或 `make VERBOSE=1`。
5.  **编辑器无法跳转/补全**：启用 `CMAKE_EXPORT_COMPILE_COMMANDS`，并配合
    [ctags](0003_Tools_ctags.md) 或 clangd。
6.  **混用不同编译器**：首次配置时指定 `-DCMAKE_C_COMPILER=clang`，之后更换需要清空构建目录。

## 相关文章

  - [gcc 与 make](0242_Tools_gcc.md)
  - [源码编译](0208_Linux_Build_Source.md)
  - [git](0244_Tools_git.md)
