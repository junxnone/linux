-----

| Title     | Tools Dev ccache                                     |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:13Z`                               |
| Updated @ | `2026-12-06T03:04:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/547) |

-----

# ccache

ccache 是**编译器缓存**：对相同的源码 + 编译选项，直接返回上次编译的 `.o`，跳过真正的编译。重复构建、切换分支、`make
clean` 后重编译、CI 里的增量构建速度可提升数倍。

## 安装与使用

``` bash
sudo apt install ccache
# 方式 1：前缀
ccache gcc -c foo.c
# 方式 2：符号链接（透明）
ls /usr/lib/ccache/            # 已有 gcc g++ cc c++ clang 的链接
export PATH=/usr/lib/ccache:$PATH
# 方式 3：构建系统
cmake -DCMAKE_C_COMPILER_LAUNCHER=ccache -DCMAKE_CXX_COMPILER_LAUNCHER=ccache ..
make CC="ccache gcc" CXX="ccache g++"
```

## 配置

``` bash
ccache -M 20G                   # 缓存最大 20GB
ccache -s                       # 统计：命中率 hit rate
ccache -z                       # 统计清零
ccache -C                       # 清空缓存
ccache -p                       # 显示当前配置
```

配置文件 `~/.config/ccache/ccache.conf`：

``` text
max_size = 20.0G
compression = true
compression_level = 3
sloppiness = time_macros,include_file_mtime
```

## 工作原理

``` mermaid
flowchart LR
    A["ccache gcc -c foo.c"] --> B["预处理源码 并结合 编译器版本 参数 计算哈希"]
    B --> C{"缓存中有此哈希"}
    C -->|命中| D["直接复制缓存的 .o 毫秒级"]
    C -->|未命中| E["调用真正的编译器"]
    E --> F["保存结果到缓存"]
    F --> G["输出 .o"]
    D --> G
```

图中：缓存键由预处理后的源码、编译选项、编译器身份决定；只要这些都不变，就一定得到相同结果，所以安全。

## 提高命中率

| 做法                       | 说明                                                      |
| ------------------------ | ------------------------------------------------------- |
| 使用相同的路径构建                | 路径写入调试信息会影响哈希；或 `hash_dir = false`、`-fdebug-prefix-map` |
| 避免 `__TIME__` `__DATE__` | 否则每次都变；或 `sloppiness = time_macros`                     |
| 固定编译选项                   | `-march=native` 等不同机器会不同                                |
| CI 共享缓存                  | `CCACHE_DIR` 持久化，或使用远程存储（`secondary_storage`）           |
| 预编译头                     | 配合 `sloppiness = pch_defines`                           |

## 局限

  - 只缓存**编译**，不缓存链接。
  - 首次构建略慢（多了哈希与存储）。
  - 链接时间长的项目可结合 mold/lld 等更快的链接器。
  - 其他构建加速：[Makefile 编写](0545_Tools_Dev_Makefile.md) 的 `-j` 并行、分布式编译
    `distcc`/`icecc`、`sccache`（支持 Rust 与云存储）。

## Reference

  - [ccache 手册](https://ccache.dev/manual/latest.html)
