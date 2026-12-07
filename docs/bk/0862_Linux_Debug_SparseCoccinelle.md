-----

| Title     | Linux Debug SparseCoccinelle                         |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T04:35:15Z`                               |
| Updated @ | `2026-12-07T03:43:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/862) |

-----

# sparse 与 Coccinelle

两种**内核静态分析与重构工具**：**sparse**（语义检查，找类型/注解错误：用户指针、字节序、锁），**Coccinelle**（`spatch`，用"语义补丁（SmPL）"做**模式匹配的批量代码查找与重写**）。内核开发者用它们发现
bug 和**大规模 API 迁移**。

## sparse

``` bash
sudo apt install sparse
make C=1                                       # 只检查被重新编译的文件
make C=2                                       # 检查所有文件
make C=2 CF="-D__CHECK_ENDIAN__" drivers/foo/  # 开启字节序检查
make M=drivers/misc C=2                        # 外部模块或子目录
sparse -Wsparse-all file.c                     # 独立运行
```

sparse 理解内核的**注解**：

| 注解                                                  | 用途         | 检查什么                                                                                                           |
| --------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------- |
| `__user`、`__kernel`                                 | 用户空间指针     | 不能直接解引用 `__user` 指针，必须用 `copy_from_user` 等，见 [copy\_to\_user 与 copy\_from\_user](0432_Driver_Char_CopyUser.md) |
| `__iomem`                                           | MMIO 指针    | 必须用 `readl/writel`，见 [ioremap 与 MMIO](0737_Linux_Kernel_ioremap.md)                                            |
| `__rcu`                                             | RCU 保护指针   | 必须用 `rcu_dereference`，见 [RCU](0408_Linux_Kernel_Sync_RCU.md)                                                   |
| `__bitwise`、`__le32/__be32`                         | 字节序类型      | 混用小端/大端类型报警（`cpu_to_le32`）                                                                                     |
| `__acquires(lock)`/`__releases(lock)`/`__must_hold` | 锁平衡注解      | 函数进出锁计数不平衡（`context imbalance`）                                                                                |
| `__percpu`                                          | per-CPU 指针 | 见 [per-CPU 变量](0763_Linux_Kernel_PerCPU.md)                                                                    |
| `__force`                                           | 显式强制转换     | 抑制警告                                                                                                           |

典型警告：

``` text
warning: incorrect type in argument 1 (different address spaces)    expected void [noderef] __user *  got void *
warning: restricted __le32 degrades to integer
warning: context imbalance in 'foo' - different lock contexts for basic block
warning: symbol 'my_func' was not declared. Should it be static?
```

## Coccinelle

Coccinelle 用 \*\*SmPL（语义补丁语言）\*\*写"补丁样式"：**描述代码模式（含元变量），并给出替换**，工具在 C
代码里匹配并生成补丁；不受格式/空白影响。内核自带 `scripts/coccinelle/`（几十个检查）：

``` bash
sudo apt install coccinelle
make coccicheck MODE=report                    # 报告模式，运行所有检查
make coccicheck MODE=patch COCCI=scripts/coccinelle/api/kfree.cocci M=drivers/net/
make coccicheck MODE=context COCCI=scripts/coccinelle/null/deref_null.cocci
spatch --sp-file my.cocci --dir drivers/ --in-place          # 直接修改文件
spatch --sp-file my.cocci file.c                              # 输出 diff
```

示例语义补丁（把 `kmalloc + memset` 换成 `kzalloc`）：

``` text
@@
expression x, size, flags;
@@
- x = kmalloc(size, flags);
+ x = kzalloc(size, flags);
  if (x == NULL) { ... }
- memset(x, 0, size);
```

另一个：批量修改 API 签名（添加参数）：

``` text
@@
identifier fn;
expression E;
@@
- old_register(E)
+ new_register(E, NULL)
```

``` mermaid
flowchart LR
    A["SmPL 语义补丁 规则 元变量 加减行"] --> B["spatch 解析 C 代码为 AST 与 控制流图"]
    B --> C["在 CFG 上 匹配 模式 与 路径"]
    C --> D["生成 diff 补丁 或 report"]
    D --> E["人工审查 提交 补丁 常用于 树内 大规模重构"]
```

图中：Coccinelle 基于**控制流图（CFG）匹配**，所以 `...` 能表示"任意中间路径"，比
`sed`/正则可靠得多（例如检查"分配后所有出错路径都要释放"）。

## 内核中的实际用途

| 场景                  | 说明                                                                                                    |
| ------------------- | ----------------------------------------------------------------------------------------------------- |
| **大规模 API 迁移**      | 如 `timer_setup`、`from_timer`、`kzalloc`、`devm_*`、`strscpy`、`class_create` 参数变化，**一次改数百个驱动**            |
| **bug 模式扫描**        | 空指针检查位置错误、`return` 前漏 `kfree`/`put_device`/`of_node_put`、`unlock` 缺失、`ERR_PTR` 与 NULL 混用、`PTR_ERR` 用错 |
| 新驱动检查               | 提交补丁前 `make coccicheck` 清零                                                                            |
| **`checkpatch.pl`** | 风格与简单规则（不是语义），见 [代码风格 checkpatch](0466_Driver_Dev_CodeStyle.md)                                       |

## 与其他静态分析比较

| 工具                                               | 方向                                                                     |
| ------------------------------------------------ | ---------------------------------------------------------------------- |
| **sparse**                                       | 内核注解语义（指针地址空间、字节序、锁）                                                   |
| **Coccinelle**                                   | 模式匹配与**自动重写**                                                          |
| smatch                                           | 数据流分析（Dan Carpenter 维护），发现空指针、整数溢出，`make CHECK="smatch -p=kernel" C=1` |
| clang-tidy / clang static analyzer（`scan-build`） | 通用 C 分析，见 [clang 与 LLVM](0548_Tools_Dev_clangLLVM.md)                  |
| GCC `-fanalyzer`、`-Wall -Wextra`                 | 编译期                                                                    |
| cppcheck                                         | 通用，噪声较多                                                                |
| KASAN/KCSAN/lockdep                              | **动态**分析，见 [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)               |

## 实践

1.  新驱动：`make C=2` 与 `make coccicheck`，**警告清零**再提交，见
    [第一个内核补丁](0869_Linux_Dev_FirstPatch.md)。
2.  批量重构：先写 `.cocci` 在小目录验证，再 `-j` 并行全树，**按子系统拆分补丁**。
3.  注意**误报**：用 `__force`/`__acquire/__release`（sparse）或在 cocci 中增加条件。
4.  用户空间项目也可用 Coccinelle（C 代码重构），OCaml 实现，规则语言通用。

## Reference

  - [内核文档 sparse](https://docs.kernel.org/dev-tools/sparse.html)
  - [内核文档 coccinelle](https://docs.kernel.org/dev-tools/coccinelle.html)
  - [Coccinelle](https://coccinelle.gitlabpages.inria.fr/website/)
