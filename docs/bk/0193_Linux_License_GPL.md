-----

| Title     | Linux License GPL                                    |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-29T16:04:10Z`                               |
| Updated @ | `2026-11-29T16:04:10Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/193) |

-----

# GPL

GPL（GNU General Public License，GNU 通用公共许可证）是 Linux
内核及大量自由软件使用的开源许可证，核心思想是
**copyleft**：你可以自由使用、修改和分发，但分发修改后的版本时，必须同样以 GPL 开放源码。

## 四项自由

自由软件基金会（FSF）定义的软件自由：

| 编号 | 自由            |
| -- | ------------- |
| 0  | 为任何目的运行程序     |
| 1  | 研究并修改程序（需要源码） |
| 2  | 再分发副本         |
| 3  | 分发修改后的版本      |

## copyleft 的含义

  - **宽松许可（MIT、BSD、Apache）**：几乎只要求保留版权声明，衍生作品可以闭源。
  - **Copyleft（GPL）**：衍生作品在**分发**时必须继续使用 GPL，并提供源码。
  - **弱 Copyleft（LGPL、MPL）**：只要求对库本身的修改开源，用动态链接方式使用该库的程序可以不开源。

下图对比"我使用了某开源代码，并对外分发程序"时的义务。

``` mermaid
flowchart TD
    A[使用了他人开源代码并分发] --> B{许可证类型}
    B -->|MIT / BSD / Apache| C[保留版权与许可声明即可，可闭源]
    B -->|LGPL| D[库的修改需开源，动态链接的上层程序可闭源]
    B -->|GPL| E[整个衍生作品须以 GPL 开源并提供源码]
```

图中：

  - 判定的关键词是"分发"：仅在公司内部使用、不对外提供，一般不触发开源义务。
  - GPL 分支最严格，因此商业闭源软件通常不能静态链接 GPL 库。
  - 这是常见情形的简化，具体合规请咨询法务。

## 常见许可证对比

| 许可证        | 类型         | 衍生作品须开源   | 专利条款 | 典型项目          |
| ---------- | ---------- | --------- | ---- | ------------- |
| GPLv2      | 强 copyleft | 是         | 无明确  | Linux 内核、Git  |
| GPLv3      | 强 copyleft | 是         | 有    | GCC、Bash      |
| LGPL       | 弱 copyleft | 仅库本身      | v3 有 | glibc、Qt（部分）  |
| AGPL       | 强 copyleft | 是，含网络服务场景 | 有    | MongoDB（旧版）   |
| MIT        | 宽松         | 否         | 无    | Node.js 生态许多库 |
| BSD        | 宽松         | 否         | 无    | FreeBSD       |
| Apache 2.0 | 宽松         | 否         | 有    | Kubernetes    |

## 与 Linux 的关系

  - Linux 内核采用 **GPLv2 only**（`GPL-2.0-only`），不是 v3，也不是"v2 或更高"。
  - 内核模块是否必须 GPL：模块通过 `MODULE_LICENSE("GPL")` 声明许可证；非 GPL
    模块被标记为"污染（tainted）"内核，且不能使用仅限 GPL
    的导出符号（`EXPORT_SYMBOL_GPL`）。
  - 用户空间程序通过系统调用使用内核，内核附加了 syscall 例外条款，所以**运行在 Linux 上的闭源应用是允许的**。
  - 驱动与固件：二进制固件（firmware blob）通常单独分发，放在 `linux-firmware` 包中。

<!-- end list -->

``` bash
modinfo -F license e1000e       # 查看某内核模块的许可证
cat /proc/sys/kernel/tainted    # 非 0 表示内核被污染
```

## 其他常见概念

  - **SPDX 标识**：源码头部的 `SPDX-License-Identifier: GPL-2.0-only`
    是机器可读的许可证声明。
  - **双重许可（dual license）**：同一项目同时以 GPL 和商业许可发布。
  - **GPL 传染性**：口语说法，指衍生作品被要求同样开源。

## 相关文章

  - [Linux 概览](0001_Linux.md)
  - [Linux 历史](0113_Linux_History.md)
  - [Kernel 概览](0013_Linux_Kernel.md)
  - [发行版](0191_Linux_Distro.md)
