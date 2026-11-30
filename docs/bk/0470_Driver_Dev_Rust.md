-----

| Title     | Driver Dev Rust                                      |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-11-30T03:38:59Z`                               |
| Updated @ | `2026-11-30T03:38:59Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/470) |

-----

# Rust for Linux

自 **Linux 6.1（2022 年底）**起，内核正式支持用 **Rust** 编写部分代码（驱动、抽象层）。动机是：内核约
**60–70% 的严重安全漏洞来自内存安全问题**（越界、释放后使用、数据竞争，见 [KASAN 与
lockdep](0465_Driver_Debug_KASAN.md)），而 Rust
的**所有权与借用检查**能在编译期消除这一大类错误。Rust
不是用来重写内核，而是**为新驱动提供内存安全的选择**，与现有 C 代码**共存**。

## 总体架构

``` mermaid
flowchart TD
    A["Rust 驱动 rust 目录 或 drivers 下 safe 代码"] --> B["Rust 抽象层 rust kernel crate 安全封装"]
    B --> C["bindgen 自动生成的 C 绑定 bindings"]
    C --> D["内核 C API kmalloc mutex 总线 设备 等"]
    D --> E["内核 C 代码 与 硬件"]
    B -.->|"unsafe 边界 集中于抽象层"| F["驱动作者只写 safe Rust"]
```

图中：

  - 内核的 C API 通过 **bindgen** 自动生成 Rust 绑定（`unsafe` 的 FFI
    函数）；**抽象层（`rust/kernel/`）**把这些不安全接口封装成**安全的 Rust
    类型**（如 `Mutex<T>`、`Arc<T>`、`platform::Driver`）。
  - **驱动作者只写 safe Rust**，`unsafe` 被集中在抽象层的少数位置审查，这是 Rust for Linux
    的核心设计：**把不安全性限定在小范围，使大部分代码被编译器证明内存安全**。
  - 整个构建仍由 Kbuild 驱动，Rust 代码与 C 代码链接到同一内核/模块。

## 环境搭建

``` bash
# 需要特定版本的 rustc、bindgen、rust-src，内核对版本有最低要求（见 Documentation/process/changes.rst）
rustup override set $(scripts/min-tool-version.sh rustc)       # 使用内核要求的最低版本 rustc
rustup component add rust-src clippy rustfmt
cargo install --locked --version $(scripts/min-tool-version.sh bindgen) bindgen-cli
sudo apt install clang llvm lld libclang-dev                  # LLVM 工具链（bindgen 需要 libclang）
make LLVM=1 rustavailable                                      # 检查 Rust 工具链是否满足要求
# Rust available
make LLVM=1 menuconfig                                         # General setup → Rust support (CONFIG_RUST)
make LLVM=1 -j$(nproc)                                         # 使用 clang/LLVM 构建（推荐）
make LLVM=1 rustdoc                                            # 生成 Rust API 文档 Documentation/output/rust/rustdoc/
make LLVM=1 rust-analyzer                                      # 生成 rust-project.json 供 IDE 使用
```

配置见 [内核配置](0354_Linux_Kernel_Config.md)；`CONFIG_RUST` 要求
`CONFIG_MODULES`、较新的编译器；交叉编译与架构支持（x86\_64、arm64、riscv、loongarch…）逐步扩大。

## 最小 Rust 内核模块

``` rust
// SPDX-License-Identifier: GPL-2.0

//! 最小 Rust 内核模块。

use kernel::prelude::*;

module! {
    type: HelloModule,
    name: "rust_hello",
    author: "You",
    description: "A minimal Rust kernel module",
    license: "GPL",
}

struct HelloModule {
    numbers: KVec<i32>,                    // 内核内存分配的向量，自动管理内存
}

impl kernel::Module for HelloModule {
    fn init(_module: &'static ThisModule) -> Result<Self> {
        pr_info!("rust_hello: loading\n");           // 对应 C 的 pr_info
        let mut numbers = KVec::new();
        numbers.push(72, GFP_KERNEL)?;                // 分配失败返回错误而非 panic，使用 ? 传播
        numbers.push(108, GFP_KERNEL)?;
        Ok(HelloModule { numbers })
    }
}

impl Drop for HelloModule {
    fn drop(&mut self) {                             // 模块卸载：Drop 自动运行，等价于 module_exit
        pr_info!("rust_hello: unloading, numbers={:?}\n", self.numbers);
    }
}
```

Kbuild（`Makefile`）：`obj-m += rust_hello.o`；加载方式同 C 模块：`insmod
rust_hello.ko`，见 [最小内核模块](0424_Driver_Module_Hello.md)、[insmod rmmod
modprobe](0425_Driver_Module_Tools.md)。

### 与 C 模块的对应

| C                                       | Rust                                                      |
| --------------------------------------- | --------------------------------------------------------- |
| `module_init(f)` / `module_exit(f)`     | `impl kernel::Module { fn init }` + `impl Drop`           |
| `MODULE_LICENSE("GPL")`                 | `module!{ license: "GPL" }`                               |
| `pr_info("...")`                        | `pr_info!("...")`                                         |
| `kmalloc` / `kfree`                     | `KBox::new(x, GFP_KERNEL)`、`KVec`（离开作用域自动释放）              |
| `mutex_lock(&m); ... mutex_unlock(&m);` | `let guard = m.lock();`（RAII：`guard` 销毁时自动解锁，**不可能忘记解锁**） |
| `return -ENOMEM;`                       | `return Err(ENOMEM);`                                     |
| `goto err_free` 链式清理                    | `?` + `Drop`，资源在出错时**自动反序释放**                             |
| `container_of`                          | 抽象层封装                                                     |

表中最大变化是**资源管理**：C 驱动的 `goto err:` 清理链和忘记 `unlock` 的 bug，在 Rust 里被 `Drop`
与 RAII 守卫自动解决。

## Rust 如何避免典型内核 bug

| C 中的问题                | Rust 的机制                                                                                           |
| --------------------- | -------------------------------------------------------------------------------------------------- |
| 释放后使用（use-after-free） | **所有权**：值被移动/释放后借用检查器禁止再使用                                                                         |
| 数据竞争                  | `Send`/`Sync` trait + `Mutex<T>` 把**数据与锁绑定**，不拿锁无法访问数据，见 [自旋锁与互斥锁](0407_Linux_Kernel_Sync_Lock.md) |
| 越界访问                  | 切片带边界检查（也可用 `get()` 返回 `Option`）                                                                   |
| 空指针解引用                | 无空指针；用 `Option<&T>`，必须显式处理 `None`，对应 [oops 与 panic 分析](0462_Driver_Debug_Oops.md) 中最常见的 NULL oops  |
| 未初始化内存                | 变量必须先初始化；内核 `pin-init` 保证**固定地址对象**的安全就地初始化                                                        |
| 忘记错误检查                | `Result` 是 `#[must_use]`，忽略会有警告                                                                    |
| 引用计数泄漏/过度释放           | `Arc<T>`、`ARef<T>`（对内核对象的引用计数封装）                                                                   |
| 持锁睡眠/上下文错误            | 通过类型系统逐步表达（`Atomic context` 标记，仍在演进）                                                               |

**但 Rust 不是万能**：`unsafe` 块、硬件行为错误、逻辑错误、死锁、整数溢出（内核中溢出检查按配置）仍然存在，`panic!`
在内核中会触发 oops（尽量不 panic，使用 `Result`）。

## 写驱动：以 platform 驱动为例（概念）

``` rust
use kernel::{module_platform_driver, of, platform, prelude::*};

struct MyDriver;

kernel::of_device_table!(OF_TABLE, MODULE_OF_TABLE, <MyDriver as platform::Driver>::IdInfo,
    [(of::DeviceId::new(c_str!("vendor,my-device")), ())]);

impl platform::Driver for MyDriver {
    type IdInfo = ();
    const OF_ID_TABLE: Option<of::IdTable<Self::IdInfo>> = Some(&OF_TABLE);

    fn probe(pdev: &mut platform::Device, _info: Option<&Self::IdInfo>) -> Result<Pin<KBox<Self>>> {
        dev_info!(pdev.as_ref(), "probed\n");
        Ok(KBox::new(MyDriver, GFP_KERNEL)?.into())
    }
}

module_platform_driver! {
    type: MyDriver,
    name: "my_rust_driver",
    license: "GPL",
}
```

对应 C 版本见 [platform 驱动](0437_Driver_Model_Platform.md)：同样的 `compatible`
匹配、`probe` 入口，由**抽象层保证 `pdev` 的生命周期与借用正确**。抽象层的 API
在快速变化，具体写法应对照所用内核版本的 `rust/kernel/` 与
`samples/rust/`。

## 目前进展与示例

| 项目                                                                      | 状态                                                                        |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `samples/rust/`                                                         | `rust_minimal`、`rust_print`、`rust_driver_platform`、`rust_misc_device` 等示例 |
| **Rust DRM 驱动**：`nova`（NVIDIA GSP 新驱动）、`tyr`（Arm Mali）、Apple AGX（Asahi） | 图形驱动是主要的 Rust 试验田，见 [DRM 与 KMS](0453_Driver_Media_DRM.md)                 |
| **Android Binder（Rust 版）**                                              | 已合入主线，Android 的核心 IPC                                                     |
| **网络 PHY 驱动、块设备（`rnull`）、`QR code panic`、NVMe（实验）**                     | 逐步增加抽象                                                                    |
| Debian、Fedora、Ubuntu、Android                                            | 逐步打开 `CONFIG_RUST`                                                        |

最新状态参见内核文档 `Documentation/rust/`、`rust-for-linux.com` 及邮件列表
`rust-for-linux@vger.kernel.org`，贡献流程见 [git
与补丁](0467_Driver_Dev_Patch.md)、[邮件列表与
send-email](0468_Driver_Dev_Mailing.md)。

## 调试与工具

``` bash
make LLVM=1 CLIPPY=1 -j$(nproc)                 # clippy 静态检查
make LLVM=1 rustfmt                             # 格式化 (rustfmt) ；rustfmtcheck 仅检查
make LLVM=1 rusttest                            # 运行 Rust 单元测试（host 上）
# KUnit 对 Rust 的支持：#[kunit_tests(mymodule)] 可在内核内运行
dmesg -T | tail                                 # pr_info! 输出，见 dmesg 文章
```

Rust 的 `panic` 在内核里被映射为 `BUG()`，**需要避免**：使用 `Result` 传播错误；代码风格由
`rustfmt` 与 `clippy` 统一，对应 C 的 [代码风格
checkpatch](0466_Driver_Dev_CodeStyle.md)。

## 常见问题

1.  **要不要用 Rust 写新驱动**：若子系统已有 Rust 抽象且维护者接受，可以；否则 C 仍是默认。是否合入取决于子系统维护者。
2.  **Rust 编译的内核很慢吗**：增加编译时间（首次需编译 `core`/`alloc` 与 `kernel`
    crate），后续增量构建可接受。
3.  **性能如何**：与 C 相当（零成本抽象，LLVM 后端），边界检查可能有少量开销。
4.  **能在内核里使用任意 crate 吗**：不能，内核使用自己的 `kernel`、`alloc`（裁剪版）与少量内置
    crate；无标准库 `std`。
5.  **`unsafe` 还剩多少**：抽象层中仍有，但被集中审查；驱动中尽量零 `unsafe`。
6.  **学习资料**：Rust for Linux 官网（`rust-for-linux.com`）、内核
    `Documentation/rust/quick-start.rst`、`samples/rust/`。

## 相关文章

  - [最小内核模块](0424_Driver_Module_Hello.md)
  - [platform 驱动](0437_Driver_Model_Platform.md)
  - [KASAN 与 lockdep](0465_Driver_Debug_KASAN.md)
  - [git 与补丁](0467_Driver_Dev_Patch.md)
