-----

| Title     | Linux Kernel PageTable5                              |
| --------- | ---------------------------------------------------- |
| Created @ | `2026-12-06T03:49:03Z`                               |
| Updated @ | `2026-12-07T03:53:32Z`                               |
| Labels    | \`\`                                                 |
| Edit @    | [here](https://github.com/junxnone/linux/issues/730) |

-----

# 五级页表与地址转换

x86-64 通过**多级页表**把虚拟地址翻译为物理地址。传统 **4 级**（48 位虚拟地址，256TB）；Intel Ice Lake
起支持 **5 级**（57 位，128PB），用于超大内存服务器。基础见
[虚拟内存与页表](https://junxnone.github.io/xwiki/#/0374_Hardware_Memory_VirtualMemory)。

## 地址拆分（4KB 页）

| 级别（Linux 名称）               | 位段（4 级） | 说明           |
| -------------------------- | ------- | ------------ |
| PGD（Page Global Directory） | 47:39   | 顶级，CR3 指向    |
| P4D（5 级新增）                 | 56:48   | 4 级模式下折叠     |
| PUD                        | 38:30   |              |
| PMD                        | 29:21   | 大页（2MB）可在此终止 |
| PTE                        | 20:12   | 指向 4KB 页     |
| 页内偏移                       | 11:0    |              |

每级表 512 项（9 位索引）× 8 字节 = 4KB。

``` mermaid
flowchart LR
    V["虚拟地址 57 位"] --> A["PGD 索引"] --> B["P4D 索引"] --> C["PUD 索引"] --> D["PMD 索引"] --> E["PTE 索引"] --> F["物理页帧 + 页内偏移"]
```

图中：CR3 → PGD → P4D → PUD → PMD → PTE → 物理页；`PMD` 项设置 PS 位则直接映射 2MB
大页，`PUD` 可映射 1GB。

## 查看与启用

``` bash
grep -o 'la57' /proc/cpuinfo | sort -u         # CPU 支持 57 位
dmesg | grep -i 'paging'                       # Memory encryption/5-level paging
# 内核配置 CONFIG_X86_5LEVEL=y；启动参数 no5lvl 禁用
cat /proc/<PID>/maps | head                    # 用户地址默认仍限制在 47 位，需 mmap hint 高地址才使用 57 位
sudo cat /sys/kernel/debug/page_tables/kernel  # 内核页表转储（CONFIG_PTDUMP_DEBUGFS）
```

为兼容性，Linux 默认让用户态仍使用 47 位空间，只有当 `mmap()` 指定了 **\> 47 位的 hint
地址**时才分配高地址。

## 代价

  - 一次 TLB miss 的页表遍历需要 **多一次内存访问**（最多 5 次 vs 4 次）；用 **TLB
    缓存、页结构缓存、大页**缓解，见 [THP 与 HugePages
    调优](0652_Linux_Perf_THP.md)。
  - 虚拟化中嵌套分页（EPT）遍历是 **二维**：5×5 次引用，更重要使用大页，见 [VT-x 与
    EPT](0785_Linux_Virt_EPT.md)。

## 软件视角

``` c
pgd_t *pgd = pgd_offset(mm, addr);
p4d_t *p4d = p4d_offset(pgd, addr);
pud_t *pud = pud_offset(p4d, addr);
pmd_t *pmd = pmd_offset(pud, addr);
pte_t *pte = pte_offset_kernel(pmd, addr);      // 内核遍历页表；5 级上 p4d 是真实一级，4 级上折叠为透明
```

## 用途

  - 128PB 虚拟空间：超大内存数据库、持久内存、CXL 池化内存，见 [CXL
    内存](0739_Linux_Kernel_CXL.md)。
  - 地址空间布局见 [进程的虚拟地址空间](0371_Linux_Kernel_AddressSpace.md)；缺页处理见
    [缺页异常](0382_Linux_Kernel_Memory_PageFault.md)。

## Reference

  - [内核文档 5-level
    paging](https://docs.kernel.org/arch/x86/x86_64/5level-paging.html)
