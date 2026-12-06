-----

| Title     | Linux Kernel KASLRCFI                                |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:59:12Z`                               |
| Updated @ | `2026-12-06T03:59:12Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/772) |

-----

# KASLR 与 CFI

两类**内核漏洞利用缓解**：**KASLR** 随机化内核**地址空间布局**，让攻击者难以猜到代码/数据地址；**CFI（控制流完整性）**
限制**间接调用/返回**只能到合法目标，阻止 ROP/JOP 劫持。整体加固见
[内核加固](0417_Linux_Kernel_Security_Hardening.md)。

## KASLR

内核启动时把内核镜像加载到**随机偏移**（x86-64 约 2MB
对齐，几百个槽位；还随机化物理地址、vmalloc/vmemmap/页表基址、模块区域）。

``` bash
grep -E 'CONFIG_RANDOMIZE_BASE|CONFIG_RANDOMIZE_MEMORY' /boot/config-$(uname -r)
cat /proc/cmdline | grep -o nokaslr            # 启动参数 nokaslr 关闭（调试时用）
sudo cat /proc/kallsyms | head -3               # 非 root 或 kptr_restrict 时显示 0000000000000000
cat /proc/sys/kernel/kptr_restrict /proc/sys/kernel/dmesg_restrict /proc/sys/kernel/perf_event_paranoid
sudo grep ' _text$' /proc/kallsyms              # 内核基址
```

| 机制                    | 作用                                                                                   |
| --------------------- | ------------------------------------------------------------------------------------ |
| `kptr_restrict=1/2`   | 对非特权用户隐藏内核指针（`/proc/kallsyms`、`%pK`）                                                 |
| `dmesg_restrict=1`    | 禁止非特权读 `dmesg`（可能泄露地址）                                                               |
| `perf_event_paranoid` | 限制 perf 获取内核信息                                                                       |
| `printk` 使用 `%p` 哈希   | 默认不打印真实地址                                                                            |
| **KPTI**（页表隔离）        | 用户态页表不映射内核，缓解 Meltdown 与侧信道泄露 KASLR，见 [微码与漏洞缓解的性能影响](0647_Linux_Perf_Mitigations.md) |

局限：**信息泄露**（如侧信道、未初始化内存输出）可破解 KASLR；熵有限（x86-64 约 9–10
位随机度于内核镜像），所以要与其他缓解配合。

## CFI

``` mermaid
flowchart TD
    A["间接调用 call *ptr 函数指针 vtable"] --> B["编译器插入检查 目标类型签名是否匹配 callsite"]
    B -->|匹配| C["继续调用"]
    B -->|不匹配 被攻击者篡改指针| D["触发 CFI 失败 oops 或 panic"]
    E["返回地址 ret"] --> F["Shadow Stack 影子栈 或 返回地址签名 PAC 检查"]
```

图中：**前向边**（间接调用/跳转）由编译期类型检查保护；**后向边**（`ret`）由影子栈或指针认证保护。

| 技术                                                                              | 说明                              | 平台                  |
| ------------------------------------------------------------------------------- | ------------------------------- | ------------------- |
| **kCFI**（`CONFIG_CFI_CLANG`，Clang）                                              | 前向边：每个间接调用前比较目标函数头部的**类型哈希**    | x86-64、ARM64、RISC-V |
| **FineIBT**（Intel IBT + kCFI）                                                   | 硬件 `ENDBR` + 软件哈希，更快            | x86                 |
| **Intel CET IBT/Shadow Stack**                                                  | 硬件：间接分支必须落在 `endbr64`；影子栈保护返回地址 | 新 CPU               |
| **ARM BTI / PAC**                                                               | 分支目标指示 / 指针认证（返回地址签名）           | ARMv8.3+            |
| **SCS（ShadowCallStack）**                                                        | ARM64 软件影子调用栈                   | ARM64 + Clang       |
| 栈保护 `STACKPROTECTOR_STRONG`、`FORTIFY_SOURCE`、`INIT_STACK_ALL_ZERO`、`RANDSTRUCT` | 其他缓解                            |                     |

``` bash
grep -E 'CONFIG_CFI|CONFIG_CFI_CLANG|CONFIG_X86_KERNEL_IBT|CONFIG_SHADOW_CALL_STACK|CONFIG_ARM64_BTI|CONFIG_ARM64_PTR_AUTH' /boot/config-$(uname -r)
dmesg | grep -iE 'cfi|ibt|shadow stack|bti|pac'
```

Android GKI 内核启用 Clang CFI + SCS；Chrome OS 与云厂商内核逐步启用 FineIBT。

## 代价与限制

  - CFI 增加少量间接调用开销（约 1–3%），`ret` 保护依赖硬件时近乎零开销。
  - 需要 **Clang/LTO**（kCFI）；汇编、跨模块函数指针需标注（`__nocfi`、`DEFINE_CFI_TYPE`）。
  - 内核模块与 BPF JIT 要遵守同样的类型哈希规则。
  - 不阻止数据攻击（只修改普通数据）；也要配合 `W^X`、`STRICT_KERNEL_RWX`、`HARDENED_USERCOPY`。

## 用户态对应

PIE+ASLR、RELRO、Stack Canary、`-fcf-protection`（IBT/Shadow
Stack）、`-fsanitize=cfi`，见 [ELF
加载与动态链接](0717_Linux_Kernel_ELFLoad.md)。

## Reference

  - [Kernel Self Protection
    Project](https://kernsec.org/wiki/index.php/Kernel_Self_Protection_Project)
  - [内核文档 CFI](https://docs.kernel.org/security/self-protection.html)
