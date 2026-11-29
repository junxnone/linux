-----

| Title     | Linux Build Source                                   |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:09:10Z`                               |
| Updated @ | `2026-11-29T16:09:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/208) |

-----

# 源码编译

当软件仓库里没有所需软件或版本过旧时，可以从源码编译安装。经典流程是 `./configure && make && make
install`（Autotools）；现代项目也常用 CMake 或 Meson。

## 典型流程

``` mermaid
flowchart LR
    A[下载并解压源码] --> B["./configure --prefix=..."]
    B --> C[make]
    C --> D[make check 可选]
    D --> E[sudo make install]
    E --> F[配置 PATH / ldconfig]
```

图中：

  - `configure` 检查系统环境（编译器、依赖库、头文件），生成 `Makefile`。
  - `make` 按 Makefile 编译出可执行文件和库；`make -j$(nproc)` 可并行加速。
  - `make install` 把产物复制到 `--prefix` 指定的目录。
  - 最后需要保证系统能找到新安装的程序和库。

## 准备编译环境

``` bash
# Debian / Ubuntu
sudo apt install build-essential pkg-config
# RedHat 系
sudo dnf group install "Development Tools"
```

依赖库需要同时安装**运行库和开发包**（Debian 系的 `libxxx-dev`，RedHat 系的 `xxx-devel`），否则
configure 会报 `header not found`。

## 以 Autotools 为例

``` bash
tar -xf foo-1.2.3.tar.gz && cd foo-1.2.3
./configure --help | less                      # 查看可选项
./configure --prefix=/usr/local --enable-ssl   # 指定安装位置和特性
make -j"$(nproc)"
sudo make install
```

常用 configure 选项：

| 选项                           | 含义                   |
| ---------------------------- | -------------------- |
| `--prefix=DIR`               | 安装前缀，默认 `/usr/local` |
| `--enable-X` / `--disable-X` | 开关某特性                |
| `--with-X=DIR`               | 指定依赖库位置              |
| `CC=clang CFLAGS="-O2"`      | 指定编译器和编译选项           |

## CMake 项目

``` bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$HOME/.local
cmake --build build -j"$(nproc)"
cmake --install build
```

详见 [cmake](0245_Tools_cmake.md)。

## 安装位置的选择

| 位置             | 说明                                       |
| -------------- | ---------------------------------------- |
| `/usr/local`   | 默认，与发行版包分离，见 [FHS](0199_Linux_FHS.md)    |
| `$HOME/.local` | 不需要 root，需把 `$HOME/.local/bin` 加入 `PATH` |
| `/opt/<name>`  | 整体打包式安装，便于整体删除                           |

## 让系统找到新安装的内容

``` bash
export PATH="$HOME/.local/bin:$PATH"                 # 可执行文件，见环境变量文章
echo '/usr/local/lib' | sudo tee /etc/ld.so.conf.d/local.conf
sudo ldconfig                                         # 刷新动态库缓存
export PKG_CONFIG_PATH=$HOME/.local/lib/pkgconfig:$PKG_CONFIG_PATH
ldd /usr/local/bin/foo                                # 检查动态库依赖，见 ldd 文章
```

参见 [环境变量与 PATH](0202_Tools_Shell_Env.md)、[ldd](0124_Tools_ldd.md)。

## 卸载与管理

  - `sudo make uninstall`：多数项目支持，但并非全部。
  - 更干净的做法：用 **checkinstall** 把安装结果打成 `.deb`/`.rpm`，或 `make install
    DESTDIR=/tmp/pkg` 先安装到临时目录检查文件列表。
  - 记录好源码目录和 configure 参数，方便日后重装。

## 常见问题

1.  **`configure: error: ... not found`**：缺少开发包，按提示安装对应的
    `-dev`/`-devel`；用 `pkg-config --list-all` 检查。
2.  **`make: *** No targets specified`**：没有运行 configure 或不在源码根目录。
3.  **运行时 `error while loading shared libraries`**：库不在搜索路径，执行 `ldconfig`
    或设置 `LD_LIBRARY_PATH`。
4.  **覆盖系统自带软件导致冲突**：不要把 `--prefix` 设为 `/usr`；放 `/usr/local` 或 `/opt`。
5.  **编译很慢**：加 `-j`；内存不足时降低并行度。

## 相关文章

  - [gcc 与 make](0242_Tools_gcc.md)
  - [dpkg](0206_Tools_OS_dpkg.md)、[yum 与 dnf](0207_Tools_OS_yum_dnf.md)
  - [update-alternatives](0016_Tools_OS_updatealternatives.md)
