-----

| Title     | Linux Kernel ReadDocs                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:37:06Z`                               |
| Updated @ | `2026-12-07T03:53:46Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/702) |

-----

# 内核文档阅读方法

内核自带大量文档，位于源码树 `Documentation/`，在线版为
docs.kernel.org。内核更新快，博客与书籍常过时，**读对应版本的官方文档
+ 源码**是最可靠的方式。

## 文档在哪

``` bash
git clone --depth=1 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
ls Documentation/
make htmldocs                           # 在本地生成 HTML（需要 sphinx）
sudo apt install linux-doc              # 发行版文档包 /usr/share/doc/linux-doc
```

| 目录                                                       | 内容                            |
| -------------------------------------------------------- | ----------------------------- |
| `admin-guide/`                                           | 管理员：启动参数、sysctl、cgroup、各子系统配置 |
| `core-api/`                                              | 核心 API：内存、锁、RCU、workqueue     |
| `driver-api/`                                            | 驱动开发 API：设备模型、I2C、SPI、DMA     |
| `process/`                                               | 开发流程：提交补丁、编码风格、稳定规则           |
| `filesystems/` `networking/` `scheduler/` `mm/` `block/` | 各子系统设计                        |
| `trace/` `bpf/` `dev-tools/`                             | 追踪、eBPF、KASAN、kselftest       |
| `devicetree/bindings/`                                   | 设备树绑定                         |
| `ABI/`                                                   | `/sys`、`/proc` 稳定与测试接口说明      |
| `translations/zh_CN/`                                    | 中文翻译                          |

## 阅读策略

``` mermaid
flowchart TD
    A["有问题 例如 某 sysctl 含义"] --> B["docs.kernel.org 搜索"]
    B --> C["Documentation admin-guide 或 子系统 文档"]
    C --> D{"说明够吗"}
    D -->|否| E["grep 源码 找符号 读 kernel-doc 注释"]
    E --> F["git log 与 blame 找引入提交 读 changelog"]
    F --> G["邮件列表 lore.kernel.org 看设计讨论"]
```

图中：从文档到源码再到提交说明和邮件讨论，信息越来越接近"为什么这么设计"，高质量补丁的 changelog 常是最佳解释。

## 有用的入口

| 需求                 | 方式                                                                                                   |
| ------------------ | ---------------------------------------------------------------------------------------------------- |
| 某启动参数              | `Documentation/admin-guide/kernel-parameters.txt`，见 [内核启动参数](0356_Linux_Kernel_Cmdline.md)           |
| 某 sysctl           | `Documentation/admin-guide/sysctl/{kernel,vm,net,fs}.rst`，见 [sysctl 参数](0357_Linux_Kernel_sysctl.md) |
| 某 `/proc` `/sys` 项 | `Documentation/filesystems/proc.rst`、`Documentation/ABI/`                                            |
| 函数/结构 API          | 源码中的 kernel-doc 注释，`scripts/kernel-doc file.c`，见 [kernel-doc 文档](0864_Linux_Dev_KernelDoc.md)        |
| 谁维护                | `scripts/get_maintainer.pl -f file.c`，见 [MAINTAINERS 与 b4](0865_Linux_Dev_MaintainersB4.md)          |
| 为什么这样              | `git log -S symbol`、`git blame -L`、lore 邮件搜索                                                         |
| 配置项含义              | `make menuconfig` 的 `?` 帮助，`Kconfig`                                                                 |
| 版本差异               | `Documentation/admin-guide/` 对比不同 tag                                                                |

## 读源码的辅助

``` bash
git grep -n 'EXPORT_SYMBOL.*vfs_read'
ctags -R . ; cscope -Rbq             # 见 [内核源码阅读工具 cscope 与 elixir](0703_Linux_Kernel_SourceTools.md)
make C=1 ; scripts/checkpatch.pl     # 风格检查
```

在线浏览：Elixir Bootlin（`elixir.bootlin.com`）可跨版本交叉引用，见
[内核源码树结构](0353_Linux_Kernel_Source.md)。

## 技巧

1.  **先看版本**：`uname -r` 与文档版本匹配（docs.kernel.org 提供不同版本）。
2.  看**头文件与结构体**理解数据模型，再看关键函数。
3.  用 tracing（[ftrace](0345_Tools_Trace_ftrace.md)、[uprobe 与
    kprobe](0346_Tools_Trace_Probe.md)）**运行时验证**读到的代码路径。
4.  从 `Documentation/` 的 *how it works* 开始，而非直接 `grep` 大型函数。

## Reference

  - [docs.kernel.org](https://docs.kernel.org/)
  - [lore.kernel.org](https://lore.kernel.org/)
