-----

| Title     | Linux Kernel SourceTools                             |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:13Z`                               |
| Updated @ | `2026-12-07T03:54:29Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/703) |

-----

# 内核源码阅读工具 cscope 与 elixir

内核数千万行代码，需要**符号索引和交叉引用**才能高效阅读。常用：**Elixir
Bootlin**（在线、跨版本）、**cscope/ctags**（离线）、**clangd**（IDE
语义）、`git grep`。源码结构见 [内核源码树结构](0353_Linux_Kernel_Source.md)。

## Elixir Bootlin（在线）

`https://elixir.bootlin.com/linux/latest/source`：

  - 搜索标识符，显示**定义**与**所有引用**（按类型：函数、宏、结构体）。
  - **切换内核版本**，对比同一函数的演变。
  - 支持 U-Boot、Zephyr、Busybox 等项目。
  - 可自建：`github.com/bootlin/elixir`。

## cscope 与 ctags

``` bash
sudo apt install cscope universal-ctags
make cscope tags                                 # 内核提供的目标，生成 cscope.out 与 tags
# 针对架构裁剪，加快索引
make ARCH=arm64 cscope tags
cscope -d                                        # 打开界面（-d 不更新数据库）
```

cscope 查询项：

| 功能                                     | 含义       |
| -------------------------------------- | -------- |
| Find this C symbol                     | 符号的所有出现  |
| Find this global definition            | 定义       |
| Find functions called by this function | 被调函数（向下） |
| Find functions calling this function   | 调用者（向上）  |
| Find this text string / egrep pattern  | 文本搜索     |
| Find files \#including this file       | 包含关系     |

Vim 中：`:cs add cscope.out`，`Ctrl-]` 跳转到 tags 定义，`:cs find c func_name`
查调用者。详见 [Vi](0039_Tools_Text_Vi.md)、[ctags](0003_Tools_ctags.md)。

## 现代方案：clangd

``` bash
# 用 clang 生成编译数据库
make LLVM=1 defconfig && make LLVM=1 -j$(nproc)
python3 scripts/clang-tools/gen_compile_commands.py
# 编辑器（VS Code/Neovim）安装 clangd 即获得跳转、补全、引用、重命名
```

`clangd` 理解宏展开与条件编译（只分析当前配置启用的代码），比 ctags 更准，但索引耗时与内存较大。

## 其他工具

| 工具                                        | 用途                                                                 |
| ----------------------------------------- | ------------------------------------------------------------------ |
| `git grep -n SYMBOL`                      | 最快的文本搜索                                                            |
| `git log -S'symbol'` / `git blame`        | 追溯某行/符号的引入提交                                                       |
| `scripts/get_maintainer.pl`               | 查维护者                                                               |
| `ripgrep`                                 | 全文，见 [fd 与 ripgrep](0519_Tools_File_fdrg.md)                       |
| Coccinelle                                | 语义补丁，见 [sparse 与 Coccinelle](0862_Linux_Debug_SparseCoccinelle.md) |
| `make cscope` + `Source Insight`（Windows） |                                                                    |

## 阅读流程

``` mermaid
flowchart LR
    A["从系统调用 或 sysfs 入口"] --> B["Elixir 搜索入口函数 sys_xxx 或 file_operations"]
    B --> C["沿 调用者 被调用者 展开 关键路径"]
    C --> D["看结构体 数据模型"]
    D --> E["用 ftrace 或 bpftrace 运行时验证路径"]
```

图中：先找**入口**（系统调用、`file_operations`、`module_init`），顺调用链阅读，用追踪工具核对实际执行路径，见
[ftrace 与 trace-cmd](0345_Tools_Trace_ftrace.md)。

## 技巧

1.  内核大量使用**函数指针与 ops 表**（如 `.read = xxx_read`），通过搜索结构体字段名定位实现。
2.  宏展开用 `make path/file.i`（预处理输出）。
3.  配置不同导致代码不同：注意 `#ifdef CONFIG_XXX`，用 `.config` 对照。
4.  文档配合阅读，见 [内核文档阅读方法](0702_Linux_Kernel_ReadDocs.md)。

## Reference

  - [Elixir Bootlin](https://elixir.bootlin.com/)
  - [cscope](http://cscope.sourceforge.net/)
