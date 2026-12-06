-----

| Title     | Tools Dev SharedLib                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:04:42Z`                               |
| Updated @ | `2026-12-06T03:04:42Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/551) |

-----

# 动态库与 LD\_LIBRARY\_PATH

Linux 程序多数使用**共享库**（`.so`），运行时由动态链接器（`ld.so`）加载。"`error while loading
shared libraries: libfoo.so.1: cannot open shared object
file`"是最常见的运行错误之一。需要理解库的**命名、搜索顺序与配置**。依赖查看见
[ldd](0124_Tools_ldd.md)。

## 命名

| 名称                | 含义                                           |
| ----------------- | -------------------------------------------- |
| `libfoo.so`       | **linker name**，编译时 `-lfoo` 使用，通常是软链接（开发包提供） |
| `libfoo.so.1`     | **soname**，运行时依赖的名字，ABI 版本号                  |
| `libfoo.so.1.2.3` | **real name**，实际文件                           |

``` text
libfoo.so      -> libfoo.so.1        # 开发用
libfoo.so.1    -> libfoo.so.1.2.3    # 运行用（soname）
libfoo.so.1.2.3                      # 真实文件
```

## 搜索顺序

``` mermaid
flowchart TD
    A["程序启动 ld.so 解析 DT_NEEDED"] --> B["1 DT_RPATH 无 RUNPATH 时"]
    B --> C["2 LD_LIBRARY_PATH 环境变量"]
    C --> D["3 DT_RUNPATH"]
    D --> E["4 /etc/ld.so.cache 由 ldconfig 生成"]
    E --> F["5 默认目录 /lib /usr/lib"]
    F --> G{"找到"}
    G -->|否| H["报错 cannot open shared object file"]
```

图中：顺序大致如此；`RPATH`/`RUNPATH` 写在可执行文件里，`LD_LIBRARY_PATH` 临时覆盖，系统级靠
`ld.so.cache`。

## 常用命令

``` bash
ldd ./app                          # 依赖列表，not found 表示缺失
ldconfig -p | grep libfoo          # 缓存中的库
readelf -d ./app | grep -E 'NEEDED|RPATH|RUNPATH'
LD_LIBRARY_PATH=/opt/foo/lib ./app   # 临时指定
LD_DEBUG=libs ./app                  # 查看搜索过程
LD_PRELOAD=./hook.so ./app           # 优先加载（可替换函数，调试用）
```

## 永久配置

``` bash
echo '/opt/foo/lib' | sudo tee /etc/ld.so.conf.d/foo.conf
sudo ldconfig                          # 更新缓存
```

编译时嵌入路径（推荐用于自己发布的程序）：

``` bash
gcc main.c -L/opt/foo/lib -lfoo -Wl,-rpath,/opt/foo/lib -o app
gcc main.c -lfoo -Wl,-rpath,'$ORIGIN/../lib' -o app    # 相对可执行文件位置
patchelf --set-rpath '$ORIGIN/lib' app                # 事后修改
```

## 为什么不推荐全局 LD\_LIBRARY\_PATH

  - 会影响所有程序，可能让系统命令加载到错误版本的库。
  - 对 setuid 程序无效（安全限制）。
  - 优先用 `rpath/runpath` 或 `ldconfig`。

## 创建共享库

``` bash
gcc -fPIC -shared -Wl,-soname,libfoo.so.1 -o libfoo.so.1.0.0 foo.c
ln -s libfoo.so.1.0.0 libfoo.so.1
ln -s libfoo.so.1 libfoo.so
```

符号与依赖分析见 [readelf objdump nm](0549_Tools_Dev_Binutils.md)，编译参数见
[pkg-config](0546_Tools_Dev_pkgconfig.md)。

## Reference

  - `man ld.so`、`man ldconfig`
