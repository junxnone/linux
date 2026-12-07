-----

| Title     | Security Volatility                                  |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-07T03:28:13Z`                               |
| Updated @ | `2026-12-07T03:28:13Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/924) |

-----

# 取证 Volatility

**内存取证**从**内存转储**中还原系统运行状态：**进程、网络连接、加载的模块、命令历史、注入代码、密钥**，能发现磁盘上看不到的**无文件恶意软件、rootkit**。**Volatility**
是主流开源框架（Volatility 3 为现行版本）。流程见
[应急响应流程](0923_Security_IncidentResponse.md)。

## 采集内存

``` bash
# LiME（内核模块，匹配当前内核）
git clone https://github.com/504ensicsLabs/LiME ; cd LiME/src ; make ; sudo insmod lime-$(uname -r).ko "path=/mnt/ev/mem.lime format=lime"
# AVML（微软，无需编译，静态二进制，适合云主机）
sudo ./avml /mnt/ev/mem.lime
sha256sum /mnt/ev/mem.lime > mem.lime.sha256                 # 证据哈希
# 虚拟机：虚拟化管理程序快照 / virsh dump / vmss（KVM：virsh dump vm --memory-only --format elf）
```

采集时尽量**少改动**系统；写到**外部介质/网络**，不要写本机磁盘。

## 符号（Linux 必需）

Linux 内存分析需要与**目标内核精确匹配**的**符号（ISF，Intermediate Symbol
Format）**，由目标内核的**带调试信息的
vmlinux**（`linux-image-*-dbgsym`、`kernel-debuginfo`）生成：

``` bash
pip install volatility3
# 用 dwarf2json 从 vmlinux 生成 ISF
./dwarf2json linux --elf /usr/lib/debug/boot/vmlinux-$(uname -r) > linux-$(uname -r).json
mkdir -p volatility3/symbols/linux && cp linux-*.json volatility3/symbols/linux/
vol -f mem.lime banners.Banners                              # 识别内核版本，对照符号
```

## 常用插件（Volatility 3）

``` bash
vol -f mem.lime linux.pslist.PsList                          # 进程列表（遍历 task_struct 链表）
vol -f mem.lime linux.pstree.PsTree                          # 进程树
vol -f mem.lime linux.psscan.PsScan                          # 扫描内存找进程（可发现被摘链隐藏的进程，对比 pslist）
vol -f mem.lime linux.bash.Bash                              # 各 shell 进程内存里的命令历史
vol -f mem.lime linux.sockstat.Sockstat                      # 网络连接（含监听、对端）
vol -f mem.lime linux.lsof.Lsof ; vol -f mem.lime linux.lsmod.Lsmod ; vol -f mem.lime linux.check_modules.Check_modules
vol -f mem.lime linux.check_syscall.Check_syscall            # 系统调用表是否被 hook（rootkit）
vol -f mem.lime linux.malfind.Malfind                        # 可疑可执行匿名内存区域（注入代码）
vol -f mem.lime linux.proc.Maps --pid 1234 ; vol -f mem.lime linux.elfs.Elfs --pid 1234
vol -f mem.lime linux.envars.Envars --pid 1234               # 进程环境变量（可能含密钥）
vol -f mem.lime -o out/ linux.proc.Maps --pid 1234 --dump    # 导出进程内存/映射
vol -f mem.lime linux.mountinfo.MountInfo ; vol -f mem.lime linux.kmsg.Kmsg    # 内核日志缓冲
```

## 分析思路

``` mermaid
flowchart TD
    A["内存镜像 + 内核符号"] --> B["pslist 对比 psscan 找 隐藏进程"]
    B --> C["pstree 异常 父子 如 nginx 派生 sh"]
    C --> D["sockstat 找 外联 C2 监听 后门端口"]
    D --> E["bash 与 envars 找 攻击者 命令 凭据"]
    E --> F["malfind check_syscall check_modules 找 注入 与 rootkit"]
    F --> G["导出 可疑 进程 二进制 做 YARA 或 沙箱 分析"]
```

图中：从**进程 → 网络 → 命令/环境 → 代码注入/内核篡改**逐层缩小范围，最后导出样本。

| 发现                                            | 指示                                                  |
| --------------------------------------------- | --------------------------------------------------- |
| pslist 无而 psscan 有                            | 进程被摘链（rootkit 隐藏）                                   |
| 进程路径在 `/tmp` `/dev/shm`、被删除的 exe（`(deleted)`） | 无文件/删除后运行的恶意程序                                      |
| 父进程异常                                         | web 服务派生 shell（RCE/webshell）                        |
| 外联到陌生 IP 端口                                   | C2、矿池                                               |
| `malfind` 命中匿名 RWX 区域                         | 反射加载/注入                                             |
| 系统调用表地址不在内核文本段                                | 内核 rootkit，见 [内核模块签名](0700_Linux_Kernel_ModSign.md) |
| `LD_PRELOAD`/`ld.so.preload`                  | 用户态 rootkit                                         |

## 其他取证工具

| 工具                                           | 用途                                                                             |
| -------------------------------------------- | ------------------------------------------------------------------------------ |
| `strings`、`yara`、`bulk_extractor`            | 对镜像做字符串/规则/特征提取                                                                |
| Autopsy / Sleuth Kit（`fls`、`icat`、`mactime`） | **磁盘取证**与时间线                                                                   |
| `foremost`/`photorec`、`extundelete`          | 文件恢复                                                                           |
| Rekall（已停更）、`LiME`                           | 历史工具                                                                           |
| 云/容器                                         | Kubernetes：`kubectl debug`、Falco 事件，见 [Tracee 与 Falco](0684_Security_Falco.md) |
| 在线取证                                         | GRR、Velociraptor（端点采集）                                                         |

## 注意

  - **证据链**：采集时间、人员、哈希、保管；原件只读，在**副本**上分析。
  - 符号不匹配是 Linux 内存分析最常见的失败原因；保留目标机的内核包与 `/boot` 文件。
  - 内存采集可能触发**反取证**（攻击者监控 `insmod`），需评估；虚拟机快照更隐蔽。
  - 加密/锁屏：内存中可能含**磁盘加密密钥**（LUKS，见
    [LUKS](0264_FileSystem_LUKS.md)），采集有价值。
  - 隐私与合规：涉及用户数据，遵守授权与法律。

## Reference

  - [Volatility 3](https://volatility3.readthedocs.io/)
  - [LiME](https://github.com/504ensicsLabs/LiME)
