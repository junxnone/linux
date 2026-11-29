-----

| Title     | Tools gcc                                            |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:28:18Z`                               |
| Updated @ | `2026-11-29T16:28:18Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/242) |

-----

# gcc 与 make

gcc（GNU Compiler Collection）把 C/C++ 源码编译成可执行程序；make 根据 Makefile
描述的依赖关系，只重新编译改动过的部分，是最经典的构建工具。二者是 Linux 下开发和编译开源软件的基础。

## 编译流程

``` mermaid
flowchart LR
    A["hello.c"] -->|"预处理 cpp -E"| B["hello.i"]
    B -->|"编译 gcc -S"| C["hello.s 汇编"]
    C -->|"汇编 as -c"| D["hello.o 目标文件"]
    D -->|"链接 ld"| E["hello 可执行文件"]
    L["libc.so 等库"] --> E
```

图中：

  - 预处理：展开 `#include`、宏和条件编译，输出纯 C 代码。
  - 编译：把 C 翻译成汇编；汇编：生成机器码的目标文件（`.o`）。
  - 链接：把多个目标文件和库合并为最终可执行文件。
  - 关键结论：`gcc a.c -o a` 这一条命令自动完成了全部四个阶段，也可用选项在任意阶段停下来观察。

## gcc 基本用法

``` bash
gcc hello.c -o hello                  # 编译并链接
gcc -c hello.c                        # 只编译到 hello.o，不链接
gcc a.o b.o -o app                    # 链接多个目标文件
gcc -E hello.c                        # 只预处理
gcc -S hello.c                        # 生成汇编 hello.s
g++ main.cpp -o main                  # C++ 用 g++
```

## 常用选项

| 选项                             | 含义                                 |
| ------------------------------ | ---------------------------------- |
| `-o file`                      | 指定输出文件名                            |
| `-Wall -Wextra`                | 打开常用警告（强烈推荐）                       |
| `-Werror`                      | 把警告当作错误                            |
| `-O0` / `-O2` / `-O3` / `-Os`  | 优化级别：无 / 常用 / 激进 / 优化体积            |
| `-g`                           | 生成调试信息，配合 [gdb](0243_Tools_gdb.md) |
| `-I dir`                       | 增加头文件搜索目录                          |
| `-L dir`                       | 增加库文件搜索目录                          |
| `-l name`                      | 链接库 `libname.so` / `libname.a`     |
| `-D NAME=value`                | 定义宏                                |
| `-std=c17` / `-std=c++20`      | 指定语言标准                             |
| `-fPIC` / `-shared`            | 生成位置无关代码 / 动态库                     |
| `-static`                      | 静态链接                               |
| `-march=native`                | 针对本机 CPU 优化（可执行文件可能无法在其他机器运行）      |
| `-fsanitize=address,undefined` | 运行时检查内存错误与未定义行为                    |

``` bash
gcc -Wall -Wextra -O2 -g -std=c17 main.c util.c -o app -lm
```

## 库的使用

``` bash
# 静态库
gcc -c util.c && ar rcs libutil.a util.o
gcc main.c -L. -lutil -o app

# 动态库
gcc -fPIC -shared util.c -o libutil.so
gcc main.c -L. -lutil -o app
LD_LIBRARY_PATH=. ./app               # 运行时让系统找到 libutil.so
ldd app                               # 查看依赖，见 ldd 文章
pkg-config --cflags --libs openssl    # 获取第三方库的编译与链接参数
gcc main.c $(pkg-config --cflags --libs openssl) -o app
```

动态库依赖检查见 [ldd](0124_Tools_ldd.md)，库路径细节见
[源码编译](0208_Linux_Build_Source.md)。

## make 与 Makefile

最小示例：

``` make
CC      := gcc
CFLAGS  := -Wall -Wextra -O2 -g
LDLIBS  := -lm

app: main.o util.o
    $(CC) $^ -o $@ $(LDLIBS)

%.o: %.c util.h
    $(CC) $(CFLAGS) -c $< -o $@

.PHONY: clean
clean:
    rm -f app *.o
```

规则格式：

``` make
目标: 依赖1 依赖2
<Tab>命令
```

其中：

  - **目标（target）**：要生成的文件，或伪目标（如 `clean`）。
  - **依赖（prerequisites）**：目标所需的文件；任意依赖比目标新，就重新执行命令。
  - **命令**：前面必须是 **Tab**，不能用空格。
  - 自动变量：`$@` 目标名，`$<` 第一个依赖，`$^` 所有依赖。
  - `%.o: %.c`：模式规则，"任何 .o 由同名 .c 生成"。
  - `.PHONY`：声明目标不是文件，避免与同名文件冲突。

<!-- end list -->

``` bash
make                  # 构建第一个目标
make clean            # 构建指定目标
make -j"$(nproc)"     # 并行构建
make -n               # 干跑，只打印命令
make VERBOSE=1        # 视项目而定，显示完整命令
make CC=clang         # 覆盖变量
make -C subdir        # 进入子目录执行
```

## make 的依赖判断

``` mermaid
flowchart TD
    A[make app] --> B{app 是否存在}
    B -->|否| C[构建全部依赖]
    B -->|是| D{任一依赖比 app 新}
    D -->|是| E[重新构建过期依赖，再链接]
    D -->|否| F["app is up to date"]
```

图中：

  - make 通过比较文件**修改时间**判断是否需要重建，只编译改动的文件，大型项目增量构建很快。
  - 头文件变化也要触发重编译，因此依赖里要列出头文件，或让 gcc 用 `-MMD -MP` 自动生成依赖文件。
  - 时间戳问题可用 [file stat touch](0224_Tools_File_Stat.md) 查看或调整。

## 现代构建系统

| 工具                           | 说明                          |
| ---------------------------- | --------------------------- |
| make                         | 经典，简单项目足够                   |
| [cmake](0245_Tools_cmake.md) | 跨平台，生成 Makefile 或 Ninja 文件  |
| Ninja                        | 速度更快的构建后端，常由 CMake/Meson 生成 |
| Meson                        | 语法简洁，新项目常见                  |
| Bazel                        | 大型单仓库                       |

## 常见问题

1.  **`Makefile:3: *** missing separator`**：命令行前用了空格，必须是 Tab。
2.  **`undefined reference to ...`**：链接阶段缺少库或顺序错误；库 `-l` 要写在使用它的目标文件之后。
3.  **`fatal error: xxx.h: No such file`**：缺少头文件包，安装 `-dev`/`-devel`
    包，或用 `-I` 指定。
4.  **修改头文件后没重新编译**：依赖未列出头文件，使用自动依赖生成。
5.  **并行构建出错**：Makefile 依赖写得不完整，`-j1` 可复现。
6.  **编译器与库版本不匹配**：用
    [update-alternatives](0016_Tools_OS_updatealternatives.md) 管理多个 gcc
    版本。

## 相关文章

  - [ctags](0003_Tools_ctags.md)
  - [ldd](0124_Tools_ldd.md)
  - [源码编译](0208_Linux_Build_Source.md)
